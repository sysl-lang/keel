# keel — findings against sysl

Places where sysl 0.1.0-alpha.4 (self-hosted) could not express what a kernel needs cleanly,
ranked by how much each blocks a kernel. Findings 1-5 are from milestone 0, 6-11 from milestone 1.

**Findings 1-5 are resolved in sysl 0.1.0-alpha.5.** keel was moved onto the new forms with a
prerelease compiler built from the integration branch `census-34` at `7a59452170`, and boots at the
default level, at -O0 and under TCG. Each finding below keeps its original text and ends with how it
was resolved.

## 1. No entry point that runs before a stack exists (no naked function, no module-level asm)

Milestone 0, `_start`. Written:

    @export("_start")
    @section(".text.boot")
    start() -> never
        asm
            [aarch64]
                "adrp x0, __stack_top"
                "add x0, x0, :lo12:__stack_top"
                "mov sp, x0"
                "b kmain"
            [x86_64, thumb, riscv64, riscv32, craft, wasm32] unavailable "aarch64 only"

No diagnostic, but:
- At -O0 the published `_start` is an entry with a frame (reference/ffi.md § "The published symbol
  is an entry, not a renamed definition"):
      <_start>: f81f0ffe  str x30, [sp, #-0x10]!
                97fffd24  bl  <keel.boot$start>
  It stores through SP before SP is set, and the guest hangs. At the default level it works only
  because the optimizer inlines the definition into the entry.
- @section places the definition (keel.boot$start at the image base), not the published `_start`,
  which landed in plain .text.

Spec: inline-assembly.md has no naked function and no module-level asm; attributes.md
§ "What is deliberately absent" says the attribute set is closed.

Workaround (no .S): an unexported root-module function `_start` with @section(".text.boot"). It is
emitted under its bare name, kept by @section, and an asm-only body gets no frame at -O0/-O1.
Observed, not promised by the spec.

Clean form: `@naked`, or module-level `asm` in a named section. The milestone-1 vector table
(2 KiB aligned, 16 x 128-byte slots) needs it and has no workaround short of a .S file.

**Decided (user, 2026-10-08): module-level `asm` placed in a named section.**

**Resolved in sysl 0.1.0-alpha.5: assembly at the top of a file** (inline-assembly.md § "Assembly at
the top of a file"). `_start` is now an `asm` block outside every function under
`@section(".text.boot")`, with `.globl _start` / `_start:` labels emitted as written. At both -O1 and
-O0 the image's first instructions are `adrp/add` (relaxed by lld to `nop; adr x0, __stack_top`),
`mov sp, x0`, `b kmain`: no frame, at the image base 0x4008_0000, which is also the ELF entry.
`@align(n)` on such a block covers the milestone-1 vector table.

## 2. The generated code uses FP/SIMD and may assume unaligned access; no way to opt out

Probe: `struct Big { words: [64]u64 }`; an @export fn doing `*dst = *src` on `*Big` compiles to 96
q-register accesses for aarch64-freestanding. A kernel wants -mgeneral-regs-only (so exception
entry and context switch don't save 32 x 128-bit registers, and code that runs before FPEN is set
doesn't trap) and +strict-align (with the MMU off all data is Device memory, and an unaligned access
faults). There is no manifest key, flag or attribute for either.

Workaround: _start sets CPACR_EL1.FPEN=0b11; every exception entry will have to save the SIMD
file.

**Decided (user, 2026-10-08): a target/manifest setting for both.**

**Resolved in sysl 0.1.0-alpha.5: `codegen { general_regs_only = true, strict_align = true }`**
(packages.md § "What the generated code may use of the machine"). keel's `package.hocon` sets both;
`_start` no longer writes `CPACR_EL1`, so the FP/SIMD unit stays off. The linked image has no
FP/SIMD register operand at -O1 or -O0 (no `q`/`v`/`d`/`s`/`h`/`b` register in `llvm-objdump -d`).

## 3. `sysl build` cannot link a freestanding ELF

`sysl build --target aarch64-freestanding -o keel.elf kernel`:

    ld: unknown options: -Bstatic -EL --gc-sections --start-group --end-group

With SYSL_EXTRA_CFLAGS="-fuse-ld=lld":

    ld.lld: error: cannot open crt0.o / libclang_rt.builtins.a; unable to find library -lc

It links only with SYSL_EXTRA_CFLAGS="-fuse-ld=lld -nostdlib -Wl,-T,<abs>/link.ld". That variable
goes into every compile and cache key, and the build still emits an unused `main`. The manifest
has no key for linker, linker script or entry.

Workaround: `sysl build-c` + `ld.lld -T kernel/link.ld --gc-sections` by hand.

**Decided (user, 2026-10-08): manifest keys for linker, linker script and entry.**

**Resolved in sysl 0.1.0-alpha.5: `targets { aarch64-freestanding { linker_script, entry } }`**
(packages.md § "Linking a freestanding image"). The whole build is now
`sysl build --target aarch64-freestanding -o scratch/keel.elf kernel`: linked `-nostdlib` through
`ld.lld`, no environment flags, and no `main` is emitted (keel has no top-level statements). The
compiler also defines an absolute `__sysl_entry` at the entry, by design.

## 4. build-c advises `link this against: m` on a freestanding target (cosmetic)

There is no libm and nothing uses one; the link succeeds without it.

**Resolved in sysl 0.1.0-alpha.5**: `sysl build` of the image prints no `link this against` line.

## 5. Every build-c archive carries sysl.unicode.utf8proc.o (minor)

Unreferenced, but `--whole-archive` pulls in ~330 KiB of .rodata. Workaround: no --whole-archive;
ENTRY(_start) + KEEP(*(.text.boot)).

**Resolved in sysl 0.1.0-alpha.5**: `llvm-nm` of the linked image has no utf8proc or unicode symbol;
at -O1 the image is 0x4e4 bytes of .text and 0x14e of .rodata.

## Milestone 1: exceptions and a timer interrupt

Findings 6-11 are against the prerelease alpha.5 (`census-34` at `7a59452170`), found while writing
the vector table, the trap handler, the GICv3 driver and the generic timer. Ranked by how much each
blocks a kernel. None was fixed here; where keel needed a way round, it says which.

## 6. State shared with an interrupt handler: `volatile` is refused on module storage, and `Atomic` faults with the MMU off

Milestone 1, `keel.irq.ticks`: the IRQ handler counts timer ticks, kmain waits for three.

A plain module `var` is correct only by accident. With the loop body empty:

    var ticks: u64 = 0                      // keel.irq; the IRQ handler does ticks += 1
    while irq.ticks < 3 do ()               // kmain

compiles (-O1) to one load and a branch to itself:

    4008014c: ldr  x8, [x19, #0x480]
    40080150: cmp  x8, #0x2
    40080154: b.hi 0x400801a0
    40080158: b    0x40080158               // spins for ever; the handler's writes are never seen

That is right for sysl's model, where nothing else writes the variable. keel's real loop calls
`wait_for_interrupt()`, an `asm "wfi"`, and an asm block is assumed to clobber memory, so the load is
redone each time round. That is the only reason keel works.

Declaring the sharing is refused:

    var ticks: volatile u64 = 0

    error: 'volatile u64' is the type of *storage*, and this is a value — what a read of a volatile
    place hands back is an ordinary 'u64'. The qualifier goes where the storage is named: a struct
    field, an element, or the pointee of a '*T', as '*volatile u64'

But a module `var` is storage, and it is named right there.

The documented answer is `sysl.sync.Atomic` (api/sysl-sync.md: "a freestanding program that shares a
word with an interrupt needs them exactly as much as a hosted one that shares it with a thread").
On AArch64 with the MMU off it **faults**. `var ticks: Atomic[u64] = Atomic(0)`, `ticks.add(1,
Relaxed)` in the handler, and the first tick takes a data abort. keel's own trap handler reported it:

    keel: trap DataAbort esr=0x0000000096000035 elr=0x0000000040081dc8 far=0x0000000040082530

DFSC 0x35 is "unsupported exclusive or atomic access": `add` is an `ldxr`/`stxr` loop (no LSE), and
with the MMU off every access is Device memory, where exclusives are not supported. A uniprocessor
kernel before its MMU is on needs only a compiler barrier for this word, and sysl can say that only
through a struct.

Workaround that works (probed, not used): a field may be volatile, so wrap the word:

    struct Count
        n: volatile u64

    var ticks: Count = Count(0)             // the loop then reloads ticks.n every iteration

keel keeps the plain `var` and relies on the `wfi` block's memory clobber, with a comment saying so.

Milestone 2: with the MMU on and RAM mapped Normal, `Atomic` works, and `keel.irq.ticks` is now an
`Atomic[u64]`. The half about code that runs before the MMU (or with a device's memory) still stands.

Clean form: `volatile` accepted on a module `var` (it is storage), or an ordering-only access in
`sysl.sync` (a load/store that is a compiler barrier and needs no exclusive), or both.

## 7. Assembly at the top of a file cannot name a constant, so a frame layout is written twice

**FIXED in sysl census-35 8619de66 (`asm-const-operand`; prerelease `8619de6609`):** a top-of-file
block writes an integer `const` in as `{NAME}`. keel.trap's vector code takes `{FRAME}` =
`sizeof(Frame)`, `{X30}` and `{SPSR}` from `offsetof` (branch `lsrm`); the `@assert`s now pin only
what the `stp` pairs need (adjacent fields, a 16-byte multiple). The disassembly reads `#0xf0` and
`#0x100` as before. The symbol half (`bl keel_trap` as a name the assembler resolves) is still text.

Milestone 1, the vector table. The entry code reserves a `Frame` and saves registers at its
offsets, so the asm needs `sizeof(Frame)` and `offsetof(Frame, elr)`:

    const FRAME: usize = 272

    asm
        [aarch64]
            "sub sp, sp, #{FRAME}"
        ...

    error: '{FRAME}' names an operand, and an 'asm' block at the top of a file has none. Write '{{'
    and '}}' for a brace the assembler is to see

Spec: inline-assembly.md § "Assembly at the top of a file" refuses every operand, and § "What an
operand may be" allows only a plain variable even inside a function, so there is no constant operand
anywhere.

Workaround (used): the offsets 272, 240, 248 and 256 are literals in the asm, and four `@assert`s in
`keel.trap` pin `sizeof(Frame)` and the field offsets to them. A changed field fails the build, but
the asm still has to be edited by hand to match. The same applies to every symbol the asm names
(`bl keel_trap`): a typo is a link error, not a sysl one.

Clean form: a constant operand (`sizeof`, `offsetof`, a `const`) and a symbol operand for a sysl
function in top-level asm, as Rust's `global_asm!` has `const` and `sym`. A context switch and a
syscall entry will need the same layout twice over.

## 8. A bitfield struct is one integer, but there is no conversion to or from that integer

**FIXED (checked on sysl 0.23.0), and adopted:** `v.bits` is the integer and `T::Bits(n)` the struct
(`reference/attributes.md`). keel.cpu's `to_word`/`from_word`, which went through memory, and
keel.trap's `syndrome` are gone: a descriptor is `leaf.bits`, a register `Sctlr::Bits(cpu.sctlr())`.

Milestone 1, decoding `ESR_EL1`. The register is a `u64` read with `mrs`; `@packed` with `uN` fields
describes it exactly:

    @packed
    struct Esr
        iss: u25
        il: u1
        ec: u6
        iss2: u5
        res0: u27

    decode(raw: u64) -> Esr = Esr(raw)
    error: struct 'Esr' has 5 fields, but 1 value was given

    decode(raw: u64) -> Esr = Esr::Bits(raw)
    error: 'Esr' has no type attributes

    back(e: Esr) -> u64 = u64(e)
    error: cannot convert Esr to ulong

Spec: attributes.md § "Bitfields": "A packed struct whose fields all lower to an integer ... **is**
one unsigned integer". Nothing converts between the two.

Workaround (used, `keel.trap.syndrome`, where the struct is `Syndrome`): store the value and read
it back through a pointer:

    var word = raw
    val s: *Syndrome = ptr_cast(&word)
    *s

Every system register with fields (SPSR, SCTLR, TCR, the GIC's ICC registers, page-table entries)
will go through the same three lines.

Clean form: a conversion each way, such as `Syndrome(raw)`, `Syndrome::Bits(raw)` or `u64(s)`.

## 9. An enum field of a bitfield struct can hold a value no variant has: `Image` names the wrong variant and `match` traps

Milestone 1, the exception class. An ESR EC is six bits, about 25 of the 64 values are defined, and
the hardware may report any of them. The natural form makes the field the enum:

    enum Ec: u6
        Unknown = 0x00
        Brk = 0x3c

    @packed
    struct Esr
        low: u26
        ec: Ec
        high: u32

    var raw: u64 = u64(0x2a) << 26
    val e: *Esr = ptr_cast(&raw)
    print(Ec::Image(e.ec), u8(e.ec))

prints `Brk 42`, a wrong answer with no diagnostic. `e.ec match Unknown -> ... Brk -> ...` traps
(SIGTRAP on the host, exit 133, no message).

Spec: errors.md § "What traps" lists `Color(n)` on an undeclared discriminant as a checked cast that
traps, and attributes.md § "A simple enum" says `Image` does not trap. The bitfield read produces an
enum value without that check, so every later operation on it is wrong.

A fallible conversion does not exist either: `Ec(n)` is the checked cast and traps on 0x2a, so a
kernel cannot write "the class, if it is one I know" without listing every discriminant a second
time.

Workaround (used, `keel.trap.class_of`): the field is a plain `u6`, and the declared variants are
searched by position:

    for i in 0..ExceptionClass::Pos(ExceptionClass::Last)
        val c = ExceptionClass::Val(i)
        if u6(c) == ec then return Some(c)
    None

Clean form: check the discriminant where a bitfield field is read (or refuse an enum field whose
underlying width has values no variant covers), and add a fallible conversion, for example
`T::Try(n) -> Option[T]`.

## 10. System registers have no sysl surface: one asm function per register, eight lines each

**FIXED (`read_sysreg`/`write_sysreg`, since prerelease `1a7aee7358`; adopted on `8619de6609`):**
keel.cpu, keel.timer and keel.gic read and write every system register, DAIF/DAIFSet/DAIFClr
included, through the built-ins (branch `lsrm`); each wrapper is one line. The `asm` left in them is
the instructions finding 14 still lacks, plus `yield` and `wfi`.

Milestone 1 touches 13 system registers (CurrentEL, VBAR_EL1, ESR_EL1, FAR_EL1, DAIF, CNTFRQ_EL0,
CNTV_TVAL_EL0, CNTV_CTL_EL0, ICC_SRE_EL1, ICC_PMR_EL1, ICC_IGRPEN1_EL1, ICC_IAR1_EL1, ICC_EOIR1_EL1).
The register is part of the instruction text, and the text is a string literal, so each access is a
function of its own:

    esr() -> u64
        var v: u64 = 0
        asm
            [aarch64]
                "mrs {v}, esr_el1"
                out v : reg
            [x86_64, thumb, riscv64, riscv32, craft, wasm32] unavailable "keel runs on aarch64 only"
        v

There are 14 such blocks in keel, about 100 lines, of which 16 are instructions. Every block in a
module that only makes sense on AArch64 also repeats the `unavailable` arm (inline-assembly.md
§ "Every architecture needs an answer"), and nothing lets a module say once that it is AArch64's.

Not a blocker, since every register is reachable. Clean form: an `mrs`/`msr` intrinsic taking the
register as a constant (clang has `__builtin_arm_rsr64("esr_el1")` / `__builtin_arm_wsr64`, which are
`llvm.read_register` / `llvm.write_register` with a metadata name), or a constant string operand in
the template.

## 11. No hexadecimal formatting in the standard library (minor)

`print` writes integers in decimal only (`sysl.printu`), and `sysl.encoding.hex` encodes bytes, not
an integer. A register dump is read in hex. Workaround (used): `keel.pl011.put_hex`, twelve lines.

## Milestone 2: the MMU, with the kernel in the high half

Findings 12-17 are against the same prerelease alpha.5 (`census-34` at `7a59452170`), found while
writing the page tables, the boot path that runs before and after the MMU is switched on, and the
high-half kernel. By how much each blocks: 12 (silent, wrong tables), 15 (the build stops), 13, 16,
14, 17. None was fixed here.

## 12. `@align(n)` on a struct does not reach storage: a 4 KiB-aligned table type lands anywhere

**FIXED (checked on sysl 0.23.0), and adopted:** module storage of an `@align(4096)` struct starts on
a page, so keel.mm's `pool` says nothing of its own.

Milestone 2, the translation table pool. A table is one 4 KiB page and the hardware ignores the low
twelve bits of its address, so the type says so:

    @align(4096)
    struct Table
        e: [512]u64

    var tables: [2]Table                // module storage
    var one: Table

    @align(4096)
    var raw: [512]u64                   // the binding form

    main()
        var local: Table
        print(sizeof(Table), alignof(Table))
        print(usize(&tables[0]) % 4096, usize(&tables[1]) % 4096, usize(&one) % 4096,
              usize(&raw) % 4096, usize(&local) % 4096)

prints

    4096 4096
    64 64 64 0 2272

`alignof` answers 4096, and no value of the type is on that boundary: the module globals are emitted
with no `align` at all (`@tables = private global [2 x %struct.Table] zeroinitializer`), and the stack
slot of a local is not aligned either. Only `@align` on the binding works
(`@raw = ... align 4096`).

Spec: attributes.md § "`@align(n)` on a binding": "A boundary put on a type travels with every value
of it ... so reach for the type when more than one thing needs the boundary." It does not travel.
Nothing diagnoses it; a kernel built this way hands the MMU a table address with low bits set, which
the walker silently truncates to the wrong table.

Workaround (used, `keel.mm.table`): `@align(4096)` repeated on `var pool: [16]Table`, with a comment.
`sizeof(Table)` being 4096 keeps every element aligned once the first is.

Clean form: the type's alignment on every global, stack slot and heap allocation of it, as LLVM's
`align` on the `global`/`alloca`.

## 13. A function that runs before the MMU cannot know which of two addresses `&x` gives it

**FIXED (externs are `dso_local`, since prerelease `1a7aee7358`; checked on `8619de6609`):**
`keel_boot` now reaches `__bss_start` with `adr`, the run address, like a module variable. `phys_of`
stays: it is also how code after the switch turns an image address into a physical one (the
secondaries' entry, the table pool), so its mask is the conversion rather than a workaround; only its
comment changed.

Milestone 2, `keel_boot`. The image is linked at 0xFFFF_0000_4008_0000 and runs at 0x4008_0000 until
the MMU is on, so the boot code must take physical addresses of linker symbols and of its own module
storage. `&` gives it two different kinds of address, and the source cannot tell them apart:

    extern __bss_start: u8              // keel.boot
    @align(4096) private var pool: [16]Table    // keel.mm

    usize(&__bss_start)                 // the LINK address: 0xFFFF_0000_4008_5000, from the GOT
    usize(&pool[0])                     // the RUN address: 0x4008_6000 before the MMU, PC-relative

The compiled code, at -O1 and -O0 alike:

    keel.boot$keel_boot:
        adrp x8, 0xffff000040084000     // the GOT's page
        ldr  x8, [x8, #0x6f0]           // __bss_start's link address, read from the GOT
    keel.mm$invalidate_pool:
        adrp x8, 0xffff000040086000     // pool, PC-relative: wherever the code is running
        add  x8, x8, #0x0

An `extern` is emitted as `@__bss_start = external global i8` without `dso_local`, so even in this
static, non-PIC link LLVM reaches it through the GOT; a module variable is `private` and reached
PC-relative. Writing through `&__bss_start` with the MMU off faults; writing through `&pool[0]` works.
lld can also relax an adjacent `adrp`/`ldr` GOT pair into `adrp`/`add`, which would silently turn the
first kind into the second for whichever accesses the optimizer happens to schedule together.

There is nothing to say instead: no attribute marks a function as running at an address other than
its link address (`__attribute__((section(".idmap.text")))` plus `-fPIC` is how C kernels arrange
it), no form asks for a symbol's link address or its run address explicitly, and no diagnostic
notices an absolute address in code that will run before relocation.

Workaround (used, `keel.mm.phys_of`): mask the top sixteen bits. The kernel's VA is its PA plus
0xFFFF_0000_0000_0000, so `addr & 0x0000_FFFF_FFFF_FFFF` is the physical address whichever kind
`addr` is. It works only because keel chose that layout; a kernel at, say, 0xFFFF_FFFF_8000_0000
(Linux's kimage) could not use it.

Clean form: one of `@position_independent` on a function (refuse GOT loads and absolute relocations
inside it, and make `&extern` PC-relative), or `dso_local` on `extern` variables in a freestanding
image, so that `&` always means "where it is now".

## 14. Barriers and maintenance instructions have no spelling (`dsb`, `isb`, `tlbi`, `dc`, `at`)

**FIXED:** `dsb(opt)`, `dmb(opt)` and `isb()` are built-ins (branch `lsrm`, prerelease
`8619de6609`), and since sysl census-35 7e2a32d3 (`cache-tlb-builtins`; prerelease `7e2a32d396`) so
are `tlbi(op)`/`tlbi(op, x)`, `dc(op, addr)`, `ic(op)`/`ic(op, addr)` and `at(op, va)`, the operation
a bare name (`vmalle1`, `vae1is`, `civac`, `ialluis`, `s1e1r`, …). keel.cpu's translate, TLB and cache
functions are now built-in calls with no `asm` (`translate_read` reads PAR_EL1 with `read_sysreg`
after `at` and `isb()`); the image's disassembly has every `tlbi`/`dc`/`ic`/`at` it had before. The
hints are functions too (checked on sysl 0.23.0, and adopted): `wfi()` and `wfe()` with no import, and
`yield` as `sysl.sync.spin_hint()`.

Milestone 2. Turning the MMU on and changing a translation table needs `dsb` (with a domain:
`sy`, `ish`, `nsh`, `ishst`), `isb`, `tlbi vmalle1`, `dc ivac` over the tables written with the MMU
off, and `at s1e1r` to ask the MMU what a mapping is. `sysl.sync.atomic_fence` is the one barrier sysl
has, and it is a `dmb`: it orders accesses against accesses, not against the translation machinery.

So each is a function of its own, as finding 10's registers are:

    flush_tlb()
        asm
            [aarch64]
                "dsb ishst"
                "tlbi vmalle1"
                "dsb nsh"
                "isb"
            [x86_64, thumb, riscv64, riscv32, craft, wasm32] unavailable "keel runs on aarch64 only"

Milestone 2 added fourteen such functions to `keel.cpu` (107 lines of sysl around 21 instructions):
eight system registers (MAIR, TCR read and write, TTBR0, TTBR1, SCTLR read and write, ID_AA64MMFR0,
CTR_EL0, PAR_EL1 via `at`) and five barriers or maintenance operations.

Not a blocker. Clean form: clang's `__builtin_arm_dsb(n)`, `__builtin_arm_isb(n)` are intrinsics with
a domain argument; with finding 10's register intrinsic, a module like `keel.cpu` would be a list of
one-line functions. `tlbi`/`dc`/`at` take an operand and have no intrinsic in clang either, so an asm
template that may name a constant would cover them.

## 15. A module `val` holding any enum variant but the first is emitted as IR clang refuses

**FIXED (checked on prerelease `8619de6609`):** the input below, with a `u2` enum's third variant
beside it, prints `B Bare true`. keel's five protections are module `val`s again (branch `lsrm`); the
image has no `main` (finding 31's trap) and the values fold into the code that maps with them.

Milestone 2, the protection a mapping is made with. Shortest input:

    enum Wide
        A
        B

    struct P2
        w: Wide

    val W: P2 = P2(B)

    main()
        print(Wide::Image(W.w))

    sysl: error: clang failed (exit 1):
    ...ll:475:40: error: constant expression type mismatch
      475 | @W = private constant %struct.P2 { i32 { i32 1, [0 x i8] zeroinitializer } }

The enum's discriminant is written as if it were a data enum's `{ tag, payload }` in a slot whose type
is the bare integer. It is the same with an underlying type (`enum Access: u2`,
`val BARE: Access = Ro` gives `@BARE = private constant i2 { i32 2, [0 x i8] zeroinitializer }`), with
the enum bare or inside a struct, and only for a non-zero discriminant (the first variant is a
`zeroinitializer`, which is why `Normal` alone would have passed).

Spec: a constructor over literals is a module `val` that folds into the image (a freestanding image
depends on it, having no initializer to run); nothing says an enum value is an exception.

Workaround (used, `keel.mm.desc`): `ram_rw()`, `text()`, `device()` and the rest are functions
returning the `Prot` rather than module `val`s.

## 16. A bitfield struct may not contain a bitfield struct, so a descriptor's attribute group is written out in every descriptor

Milestone 2, the descriptors. A block and a page descriptor (and, later, a stage 2 descriptor) share
the same lower-attribute field group, bits [11:2], and the same upper group, [63:50]. The natural form
names the group once:

    @packed
    struct Lower
        attr: u3
        ns: u1
        ap: u2
        sh: u2
        af: u1
        ng: u1

    @packed
    struct Desc
        valid: u1
        page: u1
        lower: Lower
        oa: u36
        rest: u16

    error: 'Desc.lower' is Lower, and 'Desc' is '@packed' with a field narrower than a byte — so it is
    one integer, and every field of it has to be one too. Put the narrow fields in a '@packed' struct
    of their own and hold that here: it lays out identically and leaves Lower what it is

`Lower` is itself one integer (ten bits), which is what the rule asks of a field. The advice
describes what was written.

Spec: attributes.md § "Bitfields": "**Nesting is the composition path** ... a bitfield struct is a
leaf, and an ordinary `@packed` struct lays one out as a field of its size" — whole bytes, so a ten-bit
group at bit 2 has no spelling.

Workaround (used): one `LeafDesc` for both blocks and pages (they share a layout and differ in bit 1),
its seventeen fields written out; a stage 2 descriptor will repeat them again.

Clean form: a bitfield struct allowed as a field of a bitfield struct, occupying its own bit width.
The diagnostic should say that a bitfield struct cannot be nested, rather than advising what was done.

## 17. A distinct address type is spellable, but it is an integer with every integer operation (minor)

Milestone 2, `keel.mm.PhysAddr` and `VirtAddr`. `type PhysAddr = new u64` does what was wanted
first: a `PhysAddr` will not pass where a `VirtAddr` or a `u64` is wanted, and `new u36` works as a
bitfield field (`Frame`, the descriptor's output address). Three rough edges:

- `PhysAddr * PhysAddr`, `PhysAddr + PhysAddr` and the rest are inherited and cannot be taken away
  (errors.md § "A derivation inherits its base's behaviour and may replace none of it").
- An offset is `impl Add[u64] for PhysAddr`, which is allowed, but a literal does not take the
  extension's type: `p + 4096` is refused with `'+' needs matching types, got PhysAddr and int`, so
  every call site writes `p + u64(4096)`.
- A derived type has no inherent methods (`impl PhysAddr` is `'for' expected`), so the conversions
  are free functions, `to_virt(p)` rather than `p.to_virt()`.

A struct with one field would control all three, and would then not be a bitfield field. Not a
blocker. Clean form: a literal infers from the one `Add` argument a derived type has beyond its base,
and an inherent `impl` block for a derived type.

## Milestone 3: physical frames and the kernel heap

Findings 18-20 are against the same prerelease (`census-34` at `7a59452170`), found while writing the
frame allocator, the kernel heap that is sysl's allocating pair, and the C memory functions a
freestanding image owes. By how much each blocks: 18 (silent, a hang), 19 (the build stops), 20.
None was fixed here.

## 18. An exported `memset` written as a loop compiles to a call to itself

**FIXED in sysl census-35 8619de66 (prerelease `8619de6609`):** freestanding code is `no-builtins`.
keel.rt's and the user runtime's `memset`/`memcpy`/`memmove` are plain loops again (branch `lsrm`);
the disassembly of both images shows a byte loop and `ret`, no call to itself.

Milestone 3, `keel.rt`. A freestanding image defines `memset`, `memcpy`, `memmove` and `memcmp`
itself (getting-started/cli.md: "Freestanding does not mean self-contained ... `memcpy` and `memset`
for a structure assignment you never wrote"). LLVM emitted a `memset` call for the frame bitmap's
zeroing loop, so keel wrote one:

    @export("memset")
    mem_set(dst: *u8, c: int, n: usize) -> *u8
        for i in 0..<n
            dst[i] = u8(c)
        dst

At the default level it compiles to

    ffff000040082da0 <memset>:
        cbz  x2, 0xffff000040082da8 <memset+0x8>
        b    0xffff000040082da0 <memset>        // the loop, recognised as a memset, calls memset
        ret

an endless loop for any non-zero length, and nothing says so: the image links, and the first zeroing
loop the optimizer turns into a call hangs the kernel. The `memcpy` loop beside it happened not to be
rewritten into a `memcpy` call this time, which is luck, not a guarantee. C has the same trap and two
spellings for it: `-ffreestanding`/`-fno-builtin` for the file, or
`__attribute__((no_builtin("memset")))` on the function (LLVM's `"no-builtins"` function attribute).
sysl has neither, and does not emit the attribute for a function `@export`ed under a libc name on a
freestanding target.

Workaround (used, `keel.rt`): every store goes through a `*volatile u8`, which LLVM may not merge into
a call. One byte at a time, which costs nothing yet.

Clean form: a freestanding target marks a function exported as `memset`, `memcpy`, `memmove` or
`memcmp` with `"no-builtins"` (it is the implementation, so it must not call itself), or an attribute
such as `@no_builtin` for any function that has to be written without the library it implements.

## 19. Naming a sysl function as the program's allocating pair declares and defines one symbol twice

**FIXED in sysl census-35 8619de66 (prerelease `8619de6609`):** both manifests now name the exported
functions themselves (`keel_alloc`/`keel_free`, `keel_user_alloc`/`keel_user_free`) and the aliases
are gone from `link.ld` and `user/user.ld` (branch `lsrm`).

Milestone 3, `keel.heap`. packages.md § "One heap, and the package that names it" says the project's
own manifest may name the pair ("an application with its own arena"), and a freestanding target has
to. keel's heap is sysl, exported under the names the manifest gives:

    allocator {                             // kernel/package.hocon
      alloc = "keel_alloc"
      free  = "keel_free"
    }

    @export("keel_alloc")                   // keel.heap
    keel_alloc(n: usize) -> *u8
    @export("keel_free")
    keel_free(p: *u8)

The compiler emits a `declare` for the pair into the program's own module unconditionally, then the
`define` of the export, and clang refuses the IR:

    sysl: error: clang failed (exit 1):
    scratch/keel.elf.ll:6133:12: error: invalid redefinition of function 'keel_alloc'
     6133 | define ptr @keel_alloc(i64 %c.0) #99 {

(line 75 is `declare ptr @keel_alloc(i64)`). The pair is evidently meant to come from C beside a
package; an arena written in sysl, which is what a kernel or an application with its own arena
has, cannot be named. `@export("exit")`, which the standard library also declares (`extern exit` in
`platform.sysl`), works, because that declaration lives in the separately compiled standard module.

Workaround (used): the manifest names `keel_heap_alloc` and `keel_heap_free`, and `link.ld` defines
them as aliases, `keel_heap_alloc = keel_alloc;`. Free, but only because keel has a linker script.

Clean form: the pair's `declare` is skipped (or reused) when the compilation defines the symbol, or a
package may name a sysl function as its allocator directly.

## 20. A boxed value gets at most the allocator's 16-byte alignment, whatever its type asks for

**FIXED in sysl census-35 7e2a32d3 (`aligned-alloc`; prerelease `7e2a32d396`):** a box of a type
aligned past the allocating pair's 16 bytes goes through `sysl_alloc_aligned(size, align)` /
`sysl_free_aligned(p)`; on a target with no C library to answer them the program must, and leaving
them out is refused at the box: *"a box of 'LineSized' asks for the 64-byte boundary its type is
aligned on, and the allocating pair ('keel_alloc' and 'keel_free') promises only 16 — … Define
'sysl_alloc_aligned(size: usize, align: usize) -> *u8' and 'sysl_free_aligned(p: *u8)' with
'@export'"*. keel.heap now exports both (over-allocate by `align`, keep the block's address in the
word before the object), and milestone 3 checks the probe below: `keel: aligned boxes ok` for an
`@align(64)` and an `@align(4096)` box, both reclaimed. Control: handing out `block + 16` prints
`aligned boxes wrong: 16 80` and fails the boot.

Milestone 3, probing the kernel heap. keel's `keel_alloc` answers 16-byte aligned blocks, as malloc
does on AArch64. A box puts its three header words (memory.md § "What a heap object costs") in front
of the payload:

    @align(64)
    struct LineSized
        x: u64

    val c: &u128 = 7
    val a: &LineSized = LineSized(1)
    val b: &PageSized = PageSized([0; 512])     // @align(4096), [512]u64
    print(usize(&*c) % 16, usize(&*a) % 64, usize(&*b) % 4096, alignof(PageSized))

prints `0`, `24`, `88`, `4096`. A `u128` is placed on its 16-byte boundary (the header is padded),
so natural alignment up to the allocator's is honoured; an `@align(n)` above that is not. Part of
this is finding 12 (the struct's `@align` not reaching storage, fix in flight), but the heap half
does not follow from that fix: the allocating pair is `alloc(size)` and `free(ptr)` with no alignment,
so a 4 KiB-aligned type cannot be boxed on that boundary unless the compiler over-allocates and
rounds up (and remembers the original pointer for `free`), or the pair has an aligned form. Nothing
diagnoses it.

No workaround needed yet: what a kernel wants page aligned (tables, DMA buffers) it takes from the
frame allocator directly, never from a box.

Clean form: a box of a type whose alignment exceeds the allocator's guarantee is laid out on that
boundary, by over-allocation or by an optional `aligned_alloc` member of the `allocator` block — or
refused, naming the type and the allocator's alignment.

## Milestone 4: kernel threads, a preemptive scheduler, locks

Findings 21-26 are against the same prerelease (`census-34` at `7a59452170`), found while writing
`keel.sched` (threads, the context switch, a round-robin scheduler preempted by the timer, `IrqLock`,
`WaitQueue`, a blocking `Mutex[T]`) and its boot tests. Ranked: 21 and 22 are silent corruption of
reference counts once threads are preemptive; 23 and 24 are silent leaks or a lock that stays held;
25 has a cheap workaround; 26 is cosmetic. None was fixed here.

## 21. The per-thread drain list the runtime asks a scheduler for cannot be supplied from sysl

**FIXED in sysl census-35 8619de66 (prerelease `8619de6609`):** keel.sched's `arc_reaper` is
`@export("__sysl_arc_reaper")` and the `link.ld` assignment is gone (branch `lsrm`). The image holds
one `__sysl_arc_reaper`, keel's body (the TPIDR_EL1 read with IRQs masked), and no weak default.

Milestone 4, `keel.sched`. memory.md § "On a freestanding target the worklist is asked for rather
than assumed" says a release that reaches zero fetches the running task's drain list through a weak
`__sysl_arc_reaper`, and a port that schedules defines it ("Define it in an RTOS port and `&sync T`
means on that target what it means everywhere else"). keel is such a port: a thread preempted half
way through draining would otherwise have its list taken over by the next thread. Written:

    struct Reaper
        head: *u8
        draining: u8

    @export("__sysl_arc_reaper")
    arc_reaper() -> *Reaper = &this_cpu().current.reaper

    sysl: error: clang failed (exit 1):
    p1.elf.ll:6352:12: error: invalid redefinition of function '__sysl_arc_reaper'
     6352 | define ptr @__sysl_arc_reaper() #99 {

The weak default is emitted into the program's own module (`define weak ptr @__sysl_arc_reaper()`
returning `@arc.reaper.self`), so a sysl definition is a second `define` of the same name in the same
IR — finding 19's shape, for a hook whose only documented implementation is C. Every release path
calls it (`arc.reap`), plain `&T` as well as `&sync T`.

Without a definition nothing fails: one global list serves every thread, and a preemption inside a
drain corrupts it later.

Workaround (used): keel.sched exports `keel_arc_reaper` and `link.ld` assigns
`__sysl_arc_reaper = keel_arc_reaper;`, which wins over the weak definition (the two `bl`s in the
image go to keel's). Free, but only because keel has a linker script.

Clean form: the weak default goes into a separately compiled object (as `extern exit` does, finding
19), or is not emitted when the program defines the symbol; or the hook is named in the manifest
(`runtime { reaper = "..." }`), like the allocating pair.

## 22. The `&sync` capture check stops at module storage: a `&T` in a module `var` reaches every thread

**FIXED in sysl census-35 7e2a32d3 (`sync-module-storage`; prerelease `7e2a32d396`):** the probe below
(with `run` a `@crossing(job)` wrapper in place of keel's spawn) is now refused at the closure: *"…
the module storage 'lib.shared' it reaches, which 'lib.touch_shared' reads, holds a '&lib.Cell' in
its 'Some(value)', whose count is not. Hold it as a '&sync lib.Cell'"*. keel had no workaround, and
builds unchanged under the check — its module storage holding raw pointers, scalars and `sysl.sync`
types is now checked rather than kept by care.

Milestone 4, probing what a spawned closure may touch. The check on a `&sync Fn` is good (see "What
worked"): capturing a `&Cell` is refused at the closure. But the same `&Cell` held in module storage
is reached from two threads with no complaint:

    private struct Cell
        n: u64

    private var shared: Option[&Cell] = None

    module_probe()
        shared = Some(Cell(2))
        join(spawn(() -> touch_shared()))
        join(spawn(() -> touch_shared()))

    private touch_shared()
        shared match
            Some(c) -> c.n += 1               // a non-atomic retain and release, from either thread
            None -> ()

builds for aarch64-freestanding with no diagnostic. The `match` takes a share of the non-atomic count
on each thread, which is exactly the race memory.md § "Crossing a concurrency domain" says `&T` may
not have ("a `&T` may not leave its domain"). declarations.md says a module `var` "is one object the
whole program shares, which is what makes it the thing two threads can disagree about", and stops
there; `@thread_local` is the only module-storage rule.

A kernel's shared state is module storage (keel's run queue, per-core records, allocator state), so
this is the case that matters most there. keel's own globals hold only raw pointers, scalars and
`sysl.sync` types, by care rather than by check.

Clean form: a module `var` whose type reaches a non-atomic count is refused (or warned) when a body
reachable from a `&sync Fn` or a `@crossing` parameter names it — or, more simply, a module `var` in
a program that ever crosses a domain must hold only crossable types, `@thread_local` excepted.

## 23. A frame abandoned by a context switch keeps every count it holds, silently

Milestone 4, the thread entry. A thread ends by calling `exit() -> never`, which switches away and is
never switched back to; its stack is freed. Written the natural way:

    thread_entry(t: *Thread) -> never
        ...
        t.entry match
            Some(f) ->
                f()
                exit()                       // the share of `f` the match took is never released
            None -> exit()

the boot test reports `keel: threads leaked: ... blocks live 16 of 3`: thirteen heap blocks (the
closures and what they captured) for the nine test threads. No diagnostic: calling a `-> never` function is
treated like a trap, which statements.md § `defer` says "runs nothing". That is right for `panic`; a
kernel's `exit` is the ordinary end of a thread's life, and the frame is gone for good.

The same rule shapes the scheduler: every local holding a count across `keel_switch` is held for as
long as that thread is switched out, and for ever by a thread that exits. So the run queue and the
wait queues are intrusive lists of raw `*Thread` linked through a `next` field, and a thread keeps its
own `&sync Thread` box alive through a `me` self-reference that `join` drops — the counted
alternative (`next: Option[&sync Thread]`) would put retains and releases on the switch path, where
this finding makes them leak.

Workaround (used): the closure is called from a helper, `run(t)`, that returns before `exit()` is
called, so the frame that calls `exit` holds nothing counted; the scheduler's queues hold raw pointers.

Clean form: a way to say a call abandons the frame (an attribute on `exit`, or a `become`-like form)
so the frame's counts are released and its `defer`s run before it; or at least a warning when a frame
holding counts calls a `-> never` function that is not a trap.

## 24. A lock guard's `Drop` never runs, and the warning the reference promises for it is not emitted

Milestone 4, `Mutex[T]`. The natural guard is a value whose destructor unlocks:

    struct MGuard
        m: *Mutex[u64]

    impl Drop for MGuard
        drop(self)
            print("probe: guard dropped")
            self.m.unlock()

    guard_of(m: *Mutex[u64]) -> MGuard
        val _ = m.lock()
        MGuard(m)

    guard_probe()
        var m = mutex(u64(0))
        if true
            val g = guard_of(&m)
            print("probe: guard held", usize(g.m) != 0)
        print("probe: scope left")

prints `probe: guard held true`, `probe: scope left`, and never `guard dropped`: the mutex stays
locked. That much is the documented model (memory.md: a destructor runs when a *box's* count reaches
zero), and boxing a guard costs an allocation per lock, which `@no_alloc` code such as the IRQ path
cannot make. But memory.md also says "The compiler says so now": `warning: 'open_bad' hands back
'Encoder' by value, and 'Encoder' has a 'Drop' ...`. The self-hosted prerelease emits no such
warning for `guard_of`, nor for memory.md's own `open_bad() -> Encoder` built for the host — a
documented check that is absent (a bug, not a gap).

So keel's `Mutex[T]` is `lock(*self) -> *T` plus `defer m.unlock()`, as `sysl.posix.threads.Mutex`
is. It works, and nothing ties the `*T` to the hold: `val p = m.lock(); m.unlock(); *p += 1`
compiles.

Workaround (used): `defer m.unlock()` beside every `lock`; `IrqLock.lock()` answers the saved
interrupt mask, which the caller passes back to `unlock`.

Clean form: the warning restored; and a scoped form for a guard — a value whose `Drop` runs at the
end of its block when it was never boxed or moved, or a `with`-style borrow that hands the body a
reference which cannot outlive it.

## 25. `@thread_local` is refused on a freestanding target even where the program owns the thread pointer

Milestone 4, per-thread data. keel writes TPIDR_EL1 itself (each core's record) and could lay down a
TLS block per thread and point a thread register at it on every switch. sysl does not let it say so:

    @thread_local var per_thread: u64 = 0

    error: 'keel.probe.per_thread' cannot be '@thread_local' on 'aarch64-freestanding': there is no
    loader and no libc on this target, so nothing lays a thread's storage down and nothing writes the
    thread pointer the offset would be read from. Declare it as a plain module 'var' and let the port's
    scheduler answer for which task is running, which is what the ownership runtime's reaper slot does

The message's advice is what keel does, and it works: per-thread data are fields of `Thread`, reached
through `sched.current()` (one `mrs tpidr_el1` and two loads). But a kernel *is* the thing that
writes the thread pointer, and has no way to tell the compiler which register (LLVM's
`-mtp=el1`/`tpidr_el1`) or how big a thread's block is (the `.tdata`/`.tbss` image size), so every
per-thread variable is a field added to one struct in the scheduler.

Clean form: a target or manifest key that says the program supplies the thread pointer (register,
and the symbols bounding the TLS image), after which `@thread_local` compiles to TPIDR-relative
accesses and the scheduler copies the image per thread.

## 26. An exported function may not be `private`, though its only caller is assembly in the same module (minor)

    @export("keel_thread_entry")
    private thread_entry(t: *Thread) -> never

    error: 'keel.sched.thread_entry' is private, which promises every caller is inside its own module —
    and an export promises the opposite. A definition cannot make both claims

Its only caller is `keel_thread_start`, top-of-file asm in `keel.sched` itself, which reaches sysl only
through a symbol. The same holds for `keel_trap` and `keel_arc_reaper`. Workaround: not `private`, so
the module's public surface carries three functions nothing in sysl may call.

Clean form: an `@export` may stay `private` (the symbol is for the linker, not for sysl), or the
module's own asm may name a private function's symbol.

## Milestone 5: multi-core

Findings 27-30 are against the same prerelease (`census-34` at `7a59452170`), found while starting
QEMU `virt`'s three secondary cores with PSCI `CPU_ON` (`keel.smp`), giving each its redistributor,
timer and `Cpu` record, sending reschedule IPIs, and auditing the milestone-4 locks for four cores.
Ranked: 29 is a miscompile (sizes and offsets the generated code does not use); 27 is a class of
silent per-core bug the language cannot mark, one of which milestone 4's code had; 28 is what the
`Atomic` orderings cannot say on aarch64, most of it addressed by the system-register and barrier
built-ins in flight; 30 is a missing spelling with a hand-padding workaround. None was fixed here.

## 27. Per-core data has no storage class, and nothing marks the window in which reading it is right

**FIXED in sysl, not adopted:** `@per_cpu` is the storage class, over a register the manifest names, and
`@pinned`/`@pins` mark where reading it is right (`reference/attributes.md`). keel.sched still keeps its
own record behind TPIDR_EL1.

Milestone 5, `keel.sched`. A core's record is reached through TPIDR_EL1, which the kernel writes, so
"this core's data" is a pointer the program keeps rather than storage the compiler knows anything
about (`@thread_local` is refused on the target, finding 25, and would be per *thread* anyway). That
is workable, but the read has a property sysl has no way to state: it is right only while the thread
cannot move to another core. Milestone 4's ownership-runtime hook was written the natural way:

    @export("keel_arc_reaper")
    arc_reaper() -> *Reaper
        val c = cpu.tpidr()                         // core A's record
        ...
        &p.current.reaper                           // preempted in between: resumed on core B,
                                                    // this is now core A's *next* thread's list

It is called on every release that reaches zero, from any thread, with IRQs on. With one core it was
correct; with four, a preemption between the `mrs` and the load hands a thread another thread's drain
list — the corruption finding 21 exists to prevent, reintroduced by migration, with no diagnostic and
no failing test (the window is two instructions). `sched.current()` and `trap.probe` had the same
shape. Every function reaching per-core data is suspect in the same way, and nothing distinguishes
`this_cpu().slice` (right: only called in IRQ context) from `this_cpu().current` read in a thread.

The `&sync` check (finding 22) cannot help either: the record is reached from a register, through a
raw pointer, so it is outside every check by construction.

Workaround (used): every read of TPIDR_EL1 outside IRQ context is bracketed by `irq_save` /
`irq_restore` (`arc_reaper`, `current`, `trap.probe`), with a comment on `this_cpu` saying so; the
`Cpu` records are written only by their own core or under the scheduler's lock. Linux's answer is the
same discipline plus `this_cpu_*` accessors that are one instruction; keel's costs two `msr`s per
release-to-zero.

Clean form: a per-core storage class (`@per_core var`, the program naming the register and where each
core's block is, as finding 25 asks for threads), whose accesses the compiler either makes single
instructions or refuses outside a scope that has disabled preemption (`with no_preempt` or a function
attribute the IRQ path and the scheduler carry) — the same shape as `@no_alloc`: a property of a call
tree, checked.

## 28. The `Atomic` orderings are C11's, and three things an aarch64 kernel needs are outside them

Milestone 5, the memory-ordering audit. What the orderings say, read off the image (`-O1`, no LSE):

| sysl | aarch64 |
|---|---|
| `SpinLock.lock` (`swap`, `Acquire`) | `ldaxr` / `stxr` loop, then a relaxed `ldr` spin |
| `SpinLock.unlock` (`store`, `Release`) | `stlr` |
| `load(Acquire)` / `load(SeqCst)` | `ldar` |
| `add(Relaxed)` | `ldxr` / `stxr` |
| ARC release-to-zero (acquire fence) | `dmb ishld` |

All of that is right, and it was enough for every lock in keel: `IrqLock`, `Mutex` (its value is
reached between two guard acquisitions, so the guard's release/acquire pair orders it), `WaitQueue`,
the run queue's handover (the switched-from thread's saved context is published by the next thread's
`stlr` on the lock), the frame allocator and the heap. What they cannot say:

1. **Memory against a system register write.** A reschedule IPI is `msr icc_sgi1r_el1`, which is not
   a memory access; no C11 ordering, fence included, orders the run-queue store before it. It takes a
   `dsb ishst` (Linux's `gic_ipi_send_mask` has the same one). keel happens not to need it — the woken
   core takes the run-queue lock, whose acquire pairs with the sender's release — but the language gave
   no way to say it, so it is in the asm block beside the `msr`. Translation-table writes before a walk
   (`dsb ishst; isb`) and TLB maintenance (`tlbi …is; dsb ish`) are the same: memory ordered against
   the MMU, not against another load.
2. **The shareability domain.** `atomic_fence` is always `dmb ish`/`ishld`. Ordering a store to Normal
   memory against a device write wants `dmb osh` (or `dsb`), which no ordering expresses.
3. **Which instructions.** No `codegen` key selects LSE (`'codegen.lse' is not a code generation
   setting — the settings are 'general_regs_only' and 'strict_align'`), so every RMW is an LL/SC loop
   even on a host core that has `swpa`/`ldadd`; and `SpinLock`'s spin is a bare `ldr; cbnz` — no
   `wfe`/`sevl` (the aarch64 idiom, woken by the holder's `stlr` clearing the monitor) and no `yield`.
   `sysl.sync` has no spin-wait hint for a library lock to use.

Items 1 and 2 are finding 14's (barriers have no spelling), and the prerelease in flight adds
`dsb(opt)`, `dmb(opt)` and `isb()` built-ins; this records *why* the orderings alone are not enough,
so that the built-ins are documented as the answer rather than as a lower tier.

Workaround (used): `gic.send_sgi` is one asm block, `dsb ishst; msr icc_sgi1r_el1; isb`; the TLB and
table barriers stay keel's asm wrappers.

Clean form: the barrier built-ins (in flight), with `sysl.sync`'s page saying which orderings C11
leaves to them; a `codegen` key for the target's atomic instructions; a spin-wait hint in `sysl.sync`
that `SpinLock` uses.

## 29. `@align(n)` on a struct changes `sizeof` and `offsetof` but not the generated layout

**FIXED in sysl census-35 8619de66 (prerelease `8619de6609`):** the probe below now prints stride 64
everywhere (module, local, `Pair`). keel's `Cpu` carries `@align(64)` itself (branch `lsrm`); the
binding keeps its own `@align(64)` and the `@assert` stays.

Milestone 5, the per-core records. Each core's `Cpu` should own a cache line, so the type says so:

    @align(64)
    struct Cpu
        id: u64
        slice: u64

    struct Pair
        a: Cpu
        b: Cpu

    @align(64)
    var cpus: [4]Cpu

    probe()
        var local: [4]Cpu
        print("sizeof", sizeof(Cpu), "alignof", alignof(Cpu), "sizeof [4]Cpu", sizeof([4]Cpu))
        print("module stride", usize(&cpus[1]) - usize(&cpus[0]), "base mod 64", usize(&cpus[0]) % 64)
        print("local stride", usize(&local[1]) - usize(&local[0]))
        print("Pair: sizeof", sizeof(Pair), "offsetof b", offsetof(Pair, b))
        var p = Pair(Cpu(1, 2), Cpu(3, 4))
        print("Pair field distance", usize(&p.b) - usize(&p.a))

prints (host, `sysl run`):

    sizeof 64 alignof 64 sizeof [4]Cpu 256
    module stride 16 base mod 64 0
    local stride 16
    Pair: sizeof 128 offsetof b 64
    Pair field distance 16

The compile-time layout pads `Cpu` to 64 bytes; the emitted code lays it out at 16. `sizeof`,
`offsetof` and `@assert`s about them describe a struct the program does not have — a `memcpy` of
`sizeof(Cpu)` bytes copies four elements, an asm offset taken from `offsetof` (finding 7's pattern)
reads the wrong field, and every element after the first shares a line with its neighbours, which is
what the annotation was written to prevent. Nothing diagnoses it. This is not finding 12 (the
alignment of storage): there the size already equalled the alignment, so only the base address was
wrong; here the size itself disagrees between the analysis and the code.

Workaround (used): no `@align` on `Cpu`. Its fields happen to add up to 64 bytes, an
`@assert(sizeof(Cpu) == 64, …)` holds them to it, and the `cpus` binding carries `@align(64)` (which
works, finding 12). A field added later needs hand padding.

Clean form: a struct's alignment padded into its LLVM type (a trailing `[N x i8]`), so the IR's
size and stride are the ones `sizeof` reports.

## 30. A field cannot ask for alignment, so a lock word cannot be given a cache line of its own (minor)

Milestone 5, false sharing. `Mutex[T]`'s guard word sits beside the value it protects and the fields
of whatever struct holds the mutex; on four cores, the spinning waiters' loads share the line with
the holder's writes. The C answer is an aligned member:

    struct Guarded
        lock: u32
        @align(64)
        value: u64

    error: the only annotations a member may carry are the ones about a parameter — '@crossing',
    '@borrows', '@reads' and '@writes' — and the three about the function it lowers to, '@noinline',
    '@inline' and '@cold'. ... A member is neither, so it goes above a free function instead ('06')

(The field is read as a member and refused with a member's rule — the message is about functions.)
With finding 29, the only way left is a `pad: [60]u8` field sized by hand, which a change of a field's
width silently breaks.

Workaround: none needed yet — the scheduler's lock and the run queue share a line on purpose (both
are taken together), and keel's `Mutex` is not hot. Recorded for when it is.

Clean form: `@align(n)` on a field (C's `_Alignas` on a member), and finding 29 fixed so the struct's
size follows.

## Milestone 6: user mode

Findings 31-35 are against the newer prerelease `1a7aee7358` (module-level `volatile`, the
`read_sysreg`/`dsb`/`isb` built-ins, dso_local externs on freestanding), which keel moved to at the
start of the milestone after the milestone-5 boot test passed with it unchanged. Found while giving
keel processes (`keel.proc`: a TTBR0 table and an ASID each, an ELF loader, `eret` to EL0 and back,
four system calls) and writing five user programs in sysl (`user/`, a workspace beside the kernel).
Ranked: 31 is silent — module storage the image never fills, read as zeros, found as a jump to
address 0; 32 is the type a kernel most wants at its system-call boundary; 33 is how a kernel carries
its first programs; 34 extends finding 23 to the one place a kernel abandons frames by design; 35 is
minor. None was fixed here.

## 31. Module storage whose initializer does not fold is filled by a `main` nothing calls, silently

**FIXED (checked on sysl 0.23.0):** an array of functions' addresses (`[&one, &two]`) and one of
strings are constant data, laid into `.rodata`, and an initializer that still does not fold is refused
where an image that never calls `main` reaches it, naming the value. `uname`'s six strings are a module
`val`. The dispatch stays a `match`, now because Linux's call numbers are sparse.

Milestone 6, the system-call table. The natural dispatch is a table of the handlers' addresses:

    private type Call = *extern(*Process, *u64) -> i64
    private val calls: [5]Call = [&sys_unknown, &sys_exit, &sys_write, &sys_getpid, &sys_brk]

    system_call(regs: *u64)
        val f = if regs[8] < 5 then calls[usize(regs[8])] else calls[0]
        regs[0] = u64(f(current_process(), regs))

It builds with no diagnostic, and the first `svc` from EL0 jumps to address zero:

    keel: trap InstructionAbort esr=0x0000000086000006 elr=0x0000000000000000 far=0x0000000000000000

The table is not static data. `sysl emit-llvm` shows `@keel.proc$calls = private global [5 x ptr]
zeroinitializer`, and a `define dso_local i32 @main` storing the five addresses into it — a `main`
the image never runs, because its entry is `_start` (packages.md § "When the image has a `main`": "calling
it is the entry's job"). The same `main` already held two stores keel never noticed, because both
happen to write zeros: `boot_maps = BootMaps(PhysAddr(0), PhysAddr(0))` (milestone 2) and
`empty_root = PhysAddr(0)` (this milestone) — a constructor of a `new` type does not fold either.

And keel has no point at which calling that `main` would be right. Before the MMU is on (in `_start`),
`&sys_write` computes PC-relative to the *physical* address, which faults once the identity map is
dropped (finding 13's rule, now for function addresses). After it (in kmain), `main` would overwrite
`boot_maps`, which `keel_boot` filled with the MMU off and the secondaries read.

C puts a function's address in `.data` with a relocation, and a constant struct in `.rodata`; the
linker resolves both. Spec: packages.md says `main` is emitted "where there is something to do" and
that an image with no top-level statements, no declared `main` and "no module `val` computed at run
time" gets none — it does not say which initializers are computed at run time, and nothing reports
that one is in an image that will never run it.

Workaround (used): the dispatch is a `match` on the number, with no table.

Clean form: an address of a function, and a constructor of a `new` type or a struct over constants,
fold into the image like any other constant; and an image whose `entry` is not `main` but whose
`main` has work in it is refused (or warned), naming the storage — the `build-c` refusal quoted in the
org notes ("module storage an initializer fills before the program's own statements run. This artifact
has no entry point to fill it in") applied to a linked freestanding image.

## 32. No user-pointer type: a distinct type cannot take a parameter, and nothing marks a pointer's address space

**FIXED, the first half (checked on sysl 0.23.0):** `type UserPtr[T] = new u64` is a type per `T`. keel
has not taken it up: `UserAddr` is still the plain `new u64`.

Milestone 6, `write(fd, buf, len)`. A system call's pointer argument is an address in *another*
address space (the process's), which the kernel must check before it reads a byte. What sysl offers is
a distinct integer, and it does the important half:

    type UserAddr = new u64

    val b = *a           error: '*' needs a pointer or a reference, not UserAddr
    val q: *u8 = ptr_cast(a)
                         error: 'ptr_cast' reads an address, and ulong is not address-width —
                         convert it first, as 'ptr_cast(usize(n))'

so a `UserAddr` cannot be read through by mistake. (The second message names the base, `ulong`, not
`UserAddr`.) What it lacks:

- **A typed one.** `UserPtr[T]`, so `copy_from_user[T]` knows the size and a `*Stat` argument stays
  distinct from a `*u8` one, is refused:

      type UserPtr[T] = new u64
      error: 'UserPtr' takes type parameters, and only a transparent alias may — a 'new', 'within',
      'where', 'wrapping' or '@export' type is one type of its own, with one range, one check and
      one name in a header, so there is nothing for an argument to fill

  A generic `struct UserPtr[T]` with one `u64` field is the fallback; it gives up the one-word
  `new`'s arithmetic and conversions.
- **Anything that knows the address belongs to another space.** `ptr_cast(usize(u64(a)))` launders
  it in one line, and the control below is exactly that line. An ordinary `*T` built from a
  register value is indistinguishable from one into kernel memory; Linux's `__user` is a checker
  annotation (sparse) for the same reason.
- **A fault-tolerant copy.** The check keel uses walks the process's own tables (`mm.user_translate`)
  for every page of the buffer, then reads each through the kernel's linear map. The other design, a
  copy that may fault and whose fault resumes at a fixup (Linux's exception table), needs a way to
  name the faulting instruction's address from sysl and attach a recovery to it; `trap.probe` fakes
  one load of it with a volatile load the handler steps over.

Control: with `VALIDATE_USER_POINTERS = false` the write reads `buf` directly, and the bad-pointer
program's first call brings the kernel down — `keel: trap translation fault level 2 ...
far=0x0000000000001000`, power off, no `keel: bad pointer rejected`.

Workaround (used): `UserAddr = new u64` for the argument, a page-table walk before any byte is read,
and the bytes read through `to_virt` of the physical address the walk found — so the kernel never
dereferences a user address at all.

Clean form: a distinct type may take type parameters (`type UserPtr[T] = new u64`); and, further, a
pointer qualifier for another address space that `ptr_cast` refuses to drop without a named
conversion.

## 33. A file's bytes cannot be named; `.incbin` works, against the directory the build was started in

**FIXED:** `embed("path", align = n)` and `embed_dir`, and since sysl 0.22 a named root (`embed_roots`
in the manifest, or `--embed-root`) for a file another build made (`reference/arrays.md`). keel embeds
nothing since milestone 10, so there is nothing to adopt.

Milestone 6, carrying the user programs. The kernel has no file system yet, so the programs' ELF
images go in its read-only data. sysl has no `include_bytes`. Assembly at the top of a file has the
assembler's `.incbin`:

    @section(".rodata.programs")
    asm
        [aarch64]
            ".balign 8"
            ".globl keel_prog_hello, keel_prog_hello_end"
            "keel_prog_hello:"
            ".incbin \"scratch/user/hello.elf\""
            "keel_prog_hello_end:"
        ...

    extern keel_prog_hello: u8
    extern keel_prog_hello_end: u8

    hello() -> []const u8 = image(&keel_prog_hello, &keel_prog_hello_end)

That works, with three costs. The path is resolved against the working directory of `sysl build`, not
the source file: the same build started from `/tmp` fails

    <inline asm>:19:9: error: Could not find incbin file 'scratch/user/hello.elf'
    error: cannot compile inline asm

and `--include-path <dir>` does not reach the assembler (same error), so `scripts/boot-test.sh` `cd`s to
the repository's root first. The bytes are reached as two `extern`s and a subtraction, per image. And
the build does not know the kernel depends on the file — it happens to recompile every time (a changed
`hello.elf` did reach the next kernel build's `.rodata`), so nothing goes stale today, but nothing
says it will not.

Workaround (used until milestone 10): the `.incbin` block above, one pair of labels per program,
built from the root. Since milestone 10 keel reads every program from its filesystem's `/bin`, so
the block is gone and the kernel builds from any directory; the gap itself is still open for a
kernel that has to carry a first program (an initramfs) or any other blob.

Clean form: `embed("path") -> []const u8` (Rust's `include_bytes!`, C23's `#embed`), a constant
resolved against the file it is written in, with alignment, which the build tracks as an input.

## 34. Leaving user mode abandons every frame between the exception and the entry, and nothing says so

Milestone 6, `keel.proc`. A process's thread enters EL0 from `run` and comes back only when the
process ends — by `exit`, a fault, or `kill` — from inside an exception handler three or four frames
deeper on the same kernel stack (the vector code, `keel_trap`, `user_sync`, the system call). The
return is a `longjmp`: `keel_leave_user` (module-level asm) restores the callee-saved registers and SP
that `keel_enter_user` saved, and `enter_user` "returns" a second time with the status.

    extern "keel_enter_user" enter_user(kernel: *sched.Context, entry: u64, sp: u64, arg: u64) -> u64
    extern "keel_leave_user" leave_user(kernel: *sched.Context, status: u64) -> never

Everything those frames hold is abandoned. Today they hold nothing counted, because `keel.trap` is
`@no_alloc` and everything it reaches is checked through every call — but `@no_alloc` forbids
*allocation*, not *holding a share*: a syscall handler that matched an `Option[&T]` field would take a
count and leak it at every `exit`, silently (finding 23's mechanism). The asm `extern` declarations are
the only statement of the contract, and neither says "returns twice" or "abandons its callers".

Workaround (used): the abandoned path holds only raw pointers and scalars, by care; `run` (which does
hold the process) is above the saved SP and returns normally.

Clean form: finding 23's — a way to say a call abandons frames, so the frames it abandons are checked
to hold no counts (or have them released); here, as an attribute on the `extern` that `leave_user`
is, propagated to every function that can reach it, the shape `@no_alloc` already has.

## 35. A runtime cannot call `main`, though on a freestanding image calling it is the entry's job (minor)

**FIXED in sysl census-35 7e2a32d3 (`entry-main-extern`; prerelease `7e2a32d396`):** where the
manifest's `entry` is not `main`, `extern "main" program_main(argc: int, argv: **u8) -> int` is
accepted. `user/rt`'s `_start` is now three instructions that hand argc/argv to the sysl
`keel_user_start`, which calls `main` and exits with its answer; `keel_user_finish` is gone.

Milestone 6, `user/rt`. A user program's statements are compiled into `main`, and its entry `_start`
is the runtime's. The runtime's sysl half wanted to call `main` and pass its answer to `exit`:

    extern "main" program_main() -> int
    error: 'main' is where the platform starts this program, so an 'extern' may not name that symbol

On a target whose `entry` is `_start` the platform starts at `_start`, and packages.md says calling
`main` is the entry's job. Workaround (used): `_start` is `bl main; bl keel_user_finish` in assembly,
and `keel_user_finish(code) -> never` is the sysl half. Clean form: allow it when the manifest's
`entry` is not `main`.

## Milestone 7: virtio-blk

Findings 36-38 are against the same prerelease `1a7aee7358`. Found while writing `keel.virtio`, a
modern virtio-mmio block driver (a split virtqueue in two frames, eight requests in flight, completion
by an SPI that wakes the sleeping thread), and while making a kernel bounds failure fatal (keel now
exports `sysl_bounds_fail`). Ranked: 36 is what every DMA driver needs and is where a wrong answer is a
device writing to the wrong memory; 37 is silent and hangs the machine; 38 answers milestone 4's
question about `async` in drivers. None was fixed here.

## 36. A slice does not say where its storage is, so a driver cannot hand a caller's buffer to a device

Milestone 7, `read_sector(n, buf: []u8)`. A device reads and writes memory by *physical* address, in
runs that must be physically contiguous. The natural driver puts the caller's buffer straight into the
data descriptor:

    sh.desc[d + 1].addr = u64(mm.to_phys(mm.VirtAddr(u64(usize(as_mut_ptr(buf))))))

It compiles for every buffer, and it is right for only some of them. keel's memory has three kinds of
kernel address: the linear map (frames, heap blocks, module storage), where physical = virtual minus
`KERNEL_BASE`; the thread-stack window at `KERNEL_BASE + 0x40_0000_0000` (the stack-guard test faults
at `far=0xffff00400000bff8`), mapped page by page from whatever frames were free, so subtracting gives
an address past the end of RAM; and a heap block of 2 KiB or more, which is a run of frames — contiguous
— but a 512-byte block in a slab is contiguous only because a slab is one frame. The boot test's own
callers pass `b[..]` of a local `[512]u8`, which is on a thread stack: the device would have been
handed physical address `0x40_0000_xxxx`, which is not memory at all, and on real hardware would have
written there.

Nothing in the type of `buf` can say which kind it is, and nothing in sysl lets a function ask for
"memory a device can reach": no qualifier on a slice or pointer for its provenance, no way to state
"physically contiguous for `n` bytes", and no physical-address operation that could refuse where it does
not know. The DMA region itself has the same problem one level down: `mm.alloc_frames(2)` answers a
`Frame`, and turning it into a `*Shared` is `ptr_cast(usize(u64(mm.to_virt(pa))))` — nothing ties the
struct's size to the frame count but an `@assert(sizeof(Shared) == 0x2000)` written by hand, and
`phys(usize(&sh.headers[s]))` is correct only because `sh` came from the linear map, which no type
records.

Linux has the same split (`dma_map_single` refuses a vmalloc or stack address at run time, with
`CONFIG_DMA_API_DEBUG`); Rust's embedded HALs mark DMA buffers with a `'static` + `StableDeref` bound so
the buffer cannot move or die while the device holds it.

Workaround (used): the caller's bytes never reach the device. Each request slot owns a 512-byte bounce
buffer inside the queue's own frames, and `read_sector`/`write_sector` copy through it — one extra copy
per sector, and the physical address is only ever taken of memory the driver allocated from the frame
allocator.

Clean form: a pointer or slice qualifier for memory a device may reach (`*dma T`, `[]dma u8`), which
only an allocator of such memory produces and which carries, or can answer, its physical address;
an ordinary `[]u8` refusing to convert to it without a named, checked operation. Short of that, a
standard way for a kernel to state its own address-space regions so a physical-address function can
refuse an address outside the linear map.

## 37. Nothing marks a function that may sleep, so an interrupt handler that blocks compiles and hangs

**FIXED in sysl, not adopted:** `@blocks` marks what may wait and `@no_block` refuses a path to it
(`reference/attributes.md`). keel's `sleep`s and its interrupt path carry neither yet.

Milestone 7, the disk's interrupt. `virtio.interrupt()` runs in IRQ context (from `keel_trap`, slot 5,
on the interrupted thread's stack). It must take completions and wake threads, and must never sleep:
sleeping there switches away from an exception frame, with the GIC still waiting for its EOI. Nothing
says so. With one line added to `irq.dispatch`:

    else if id == virtio.irq()
        virtio.interrupt()
        var probe: [512]u8 = [0; 512]
        val _ = virtio.read_sector(1, probe[..])      // blocks on a WaitQueue

the kernel builds with no diagnostic — `keel.trap`'s `@no_alloc` is checked through every call and is
satisfied, since a blocking read allocates nothing — and the boot test prints `keel: disk read ok` and
then nothing: `FAIL: QEMU did not exit within 8s`.

`@no_alloc` is the right shape (an attribute checked through every call) for the wrong property.
Linux's answer is `might_sleep()`, a run-time check; Zephyr asserts `!k_is_in_isr()` in every blocking
call. Both are conventions a reviewer has to know about.

Workaround (used): care, and a comment on `interrupt()` saying it runs in IRQ context.

Clean form: a function attribute in the `@no_alloc` family — `@no_block` on a module or function,
checked through every call, with the blocking primitives (`WaitQueue.sleep`, `Mutex.lock`, `block_on`)
marked as blocking at their declaration (`@blocks`), so an IRQ path that reaches one is refused naming
the chain.

## 38. `async` would not have improved this driver: the waker may not be called from the interrupt, and the reference's answer is the mechanism keel already has

Milestone 7, the question milestone 4 left open: driver completions as tasks inside a kernel thread.
Not built; what writing the driver showed, checked against `reference/async.md`:

- **The completion arrives in an interrupt, and a waker may not be called there.** The reference is
  explicit: a waker is a `&Fn() -> unit` belonging to the executor's domain, and the advice in its own
  refusal is *"let the other domain — an interrupt, another thread — signal the executor, and have the
  executor call the waker"*. Signalling the executor from the interrupt is exactly what
  `virtio.interrupt()` already does for a thread: set `done` under the IrqLock and `wake_one` the
  sleeper. A task-based driver keeps that handoff and adds a layer above it: the executor (a kernel
  thread) wakes, steps the task, the task reads the status.
- **The rule is not enforced where a kernel would break it.** The `&sync` capture check stops at module
  storage (finding 22), so a waker parked in a module `var` and called from an exported interrupt
  handler builds for `aarch64-freestanding` with no diagnostic:

      var on_complete: Option[&Fn() -> unit] = None
      arm(wake: &Fn() -> unit)
          on_complete = Some(wake)
      @export("disk_irq")
      disk_irq()
          on_complete match
              Some(wake) -> wake()
              None -> ()
      async read_sector(n: u64) -> u64
          await park(arm)
          n * 2

  (`sysl build-c --target aarch64-freestanding`: `wrote asyncprobe.a`.) That is the shape a kernel would
  write first, and it touches non-atomic counts from interrupt context.
- **Each `park` allocates** (its waker, and every task frame, through `sysl_task_alloc`), which the
  interrupt path could not do under `@no_alloc` even if it were allowed to call the waker.
- **What the blocking design costs is small.** Per request: a `done` flag, a `WaitQueue`, and a
  three-line loop (`while !done: waiters.sleep(&lock)`). The API is callable from any thread on any
  core, which is what a filesystem above it wants.

Where async *would* help is one kernel thread with many requests outstanding (readahead, a filesystem
that issues a run of sector reads and waits for all of them) — today that needs a thread per request or
a hand-written completion counter. For that, sysl would need an interrupt-safe waker: a waker that is a
`&sync` value (or a plain index into an executor's table, no count at all) whose `wake()` is
`@no_alloc` and may be called from another domain, so an interrupt handler can call it directly; and an
executor contract whose idle step can block the kernel thread (`WaitQueue.sleep`) rather than spin.

Workaround (used): none needed — the driver is kernel threads and wait queues, as decided.

Clean form: an interrupt-safe waker kind in the executor contract, as above; and finding 22's check
extended to module storage, so the probe above is refused.

## Milestone 8: a filesystem

Findings 39-42 are against the same prerelease `1a7aee7358`. Found while writing `keel.fs` (a buffer
cache, inodes, directories, twelve system calls), `keel.ondisk` (the on-disk structs, compiled into
both the kernel and a hosted tool), `tools/mkfs` (build, check and read an image on the host) and two
user programs over the new calls. Ranked: 39 is silent — bytes read off a disk become typed values
nothing checked, and the one helper every filesystem writes is a raw cast; 40 is milestone 9's whole
question, what `sysl.fs` needs from a target; 41 is a trap waiting at the system-call boundary; 42 is
minor. None was fixed here.

## 39. Bytes cannot be viewed as a struct, or a struct as bytes, except by a raw cast that checks nothing

**FIXED (checked on sysl 0.23.0), and adopted:** `bytes.view_as[T]()` views bytes as plain data and
checks the length and the boundary, and the `AnyBits` bound admits only a `T` every bit pattern of
which is a value. `keel.ondisk.at` and keel.net's `at` are written over it, with no `ptr_cast`. The
other direction, a struct copied out to a program, still casts.

Milestone 8, `keel.ondisk`. An on-disk format is structs laid in blocks: a superblock, 64-byte inodes,
32-byte directory entries. Both sides read and write them in place, through one helper both compile:

    at[T](bytes: []u8, offset: usize) -> *T
        if offset + sizeof(T) > bytes.len then panic("a struct past the end of its block")
        ptr_cast(usize(as_mut_ptr(bytes)) + offset)

and the other direction, for `fstat` and `getdents` copying a `Stat` or a `Dirent` out to a program, is
`val b: *u8 = ptr_cast(v); b[0..<sizeof(T)]`. Both are `ptr_cast`, the raw tier, and that is the only
way there is. The bounds check above is the helper's own; nothing else is checked, and the probe shows
what that leaves (hosted, `sysl run`):

    enum Kind: u16
        File = 1
        Dir = 2
    struct Node
        kind: Kind
        open: bool
        next: &Node
    var disk: [64]u8 = [0xff; 64]
    val n: *Node = at(disk[..], 1)
    print(n.open)                          // true — a bool whose byte is 0xff
    print(n.kind match                     // dir — 0xffff is neither variant, and the match took the
        File -> "file"                     //   last arm rather than trapping (finding 9's mechanism)
        Dir -> "dir")

It compiles with no diagnostic: a struct holding an enum, a `bool` and a counted reference — none of
which may hold arbitrary bytes — is "viewed" over a disk block, at offset 1, misaligned for every field.
A filesystem reading a corrupt disk has exactly these bytes. keel avoids it by care: `keel.ondisk`'s
structs are integers and integer arrays only, `Inode.kind` is a `u16` with constants rather than an
enum, and every offset is a multiple of the struct's size. Nothing in the types says any of that, and
nothing says the struct's byte order is the format's (both readers are little-endian; a struct cannot
state it — the milestone-7 note on wire structs).

Rust has the same shape as a library contract (`zerocopy`'s `FromBytes`/`AsBytes`, derived only for a
struct whose fields all accept any bit pattern and which has no padding); C has none and relies on care.

Workaround (used): integer-only structs, `@assert`ed sizes and offsets, the raw-cast helper above.

Clean form: a marker (a trait the compiler derives, or an attribute) for a plain-data struct — every
field an integer, an array of them or another such struct, no padding — and two checked library
operations over it: a view of `[]u8` as `*T` (or a copy into a `T`) that checks length and alignment,
and a `[]const u8` of a `*T`. Optionally a byte order on the struct or the field
(`@byte_order(little)`), honoured by those operations.

## 40. `sysl.fs` is bound to C's stdio and libc; a target with system calls and no libc has nothing to supply, and nothing says so until the link

**ANSWERED (2026-10-09, prerelease `ab820b7bf1`), in the clean form proposed below.** `sysl.fs` now
runs over `sysl.fs.sys`, twenty-five descriptor-level hooks (`sysl_fs_open` … `sysl_fs_realpath`, a
path as a pointer and a length, an `int` status that is an `IoError` code or `-1` for unsupported);
the hosted library supplies them over libc, and a freestanding program that reaches one without
supplying it is refused at compile time, naming exactly the hooks it reached. keel's `user/fsys`
supplies all twenty-five over its system calls (milestone 9). What is left of this finding is 43 (one
libc call left on the no-libc path) and 44 (what is still gated on `posix`).

Milestone 8, looking ahead to milestone 9 (a `cp` written with `sysl.fs`, running on keel). What the
module calls, from `library/sysl/fs/` (sysl-keel-pre2):

- **buffered stdio**: `fopen` (with C mode strings — the file's header explains the choice: `O_CREAT`
  and friends differ between platforms, mode strings do not), `fread`, `fwrite`, `fflush`, `fseek`,
  `ftell`, `ferror`, `feof`, `fclose`;
- **POSIX by path**: `access`, `unlink`, `rmdir`, `rename`, `mkdir`, `chmod`, `truncate`, `getcwd`,
  `chdir`, `symlink`, `link`, `readlink`; `opendir`/`closedir`;
- **C shims in `__posix__/`** (`stat.c`, `dirent.c`, `dirs.c`, `meta.c`, `errtext.c`): `fstat` +
  `fileno` for a file's size, `ftruncate`, a `stat` that copies a few fields out of `struct stat`, a
  `readdir` that hands back the name, `realpath`, a temporary directory;
- **errno** through `__error` (BSD) or else `__errno_location` (glibc), and `arc4random_buf`/
  `getentropy` for `publish`'s temporary names.

So a port has two shapes: give keel a small libc (stdio over `read`/`write`/`lseek`, a `struct stat`,
`opendir`/`readdir` over `getdents`, an errno) for `sysl.fs` to bind unchanged, or give `sysl.fs` a
platform layer below the stdio choice that a target can supply in sysl. Neither exists, and the module
does not say which is meant. A user program importing it, built for keel's target:

    import sysl.fs
    val text = fs.read_text("/hello.txt") match ...

    $ sysl build --target aarch64-freestanding -o probe.elf user/probe
    ld.lld: error: undefined symbol: __errno_location   >>> referenced by sysl.fs$why
    ld.lld: error: undefined symbol: fopen              >>> referenced by sysl.fs$opened
    ld.lld: error: undefined symbol: fclose ...

The module's header is `@requires(os)`, and the freestanding target is not refused at compile time —
the program compiles and fails at the link, naming glibc's errno accessor on a target that is not
Linux. (`reference/packages.md`: a capability the manifest does not mention is provided; keel's
programs mention none, so `os` counts as provided. That is the documented rule, and it is what lets a
freestanding image link `sysl.fs` far enough to fail there.)

What keel's calls give a port, as designed here: a path is a pointer and a length (a sysl `string`
crosses as it is, no NUL needed); `open` takes Linux's `O_*` values and errors are Linux's numbers, so
a libc's tables read them unchanged; `fstat`/`stat` fill a fixed 24-byte `Stat` (ino, kind, mode,
links, size — no times yet); `getdents` returns fixed 32-byte records. Missing for `sysl.fs` as it
stands: `access` (stat answers it), `chmod`, `truncate`/`ftruncate`, a current directory
(`getcwd`/`chdir`), links, timestamps (`Meta.modified`), and a source of randomness.

Workaround: none needed in this milestone; this is milestone 9's design input.

Clean form: a seam in `sysl.fs` at the level of a file descriptor (open/read/write/seek/close/stat/
directory listing/errno), written once over libc for hosted targets and suppliable by a target that
has system calls and no libc — a per-target directory like `__posix__`, or a trait the target's
runtime implements; and `@requires(os)` taken to mean "needs that seam", refused at compile time on a
target that does not declare it.

## 41. An integer that is not one of an enum's values traps on conversion, and there is no conversion that answers instead

**WITHDRAWN (2026-10-08): the premise is wrong.** sysl has the fallible conversion: `E.try(n)`
(`reference/errors.md`, lowered by `emit_enum.sysl`'s `gen_enum_try`) answers instead of trapping. The
user runtime should use `Errno.try(n)`; what follows is kept as the record of the probe.

Milestone 8, the system-call boundary. The kernel's errors are `abi.Errno`, an `enum Errno: i64` with
Linux's numbers (`ENOENT = 2`, …); the kernel answers `-i64(e)` and that direction is clean. The user
runtime turns the answer back:

    private answer(r: i64) -> Result[u64, Errno] = if r < 0 then Err(Errno(-r)) else Ok(u64(r))

`Errno(n)` is the checked conversion (`reference/types.md`: an integer that is not a value of the enum
traps). A kernel newer than the program — one more error number — makes every call that returns it a
crash in the program rather than an error it can report:

    enum Errno: i64
        ENOENT = 2
        EIO = 5
    val n: i64 = 99
    print(i64(Errno(n)))                   // exit 133, nothing printed

Nothing answers "is this a value of the enum?": no `Errno.from(n) -> Option[Errno]`, no
`TryFrom`. A program can only write the reverse table by hand (`n match 2 -> Some(ENOENT) ...`), which
is the enum written twice. The same holds for any enum read from outside the program: a device
register, a disk (finding 39), a network packet.

Workaround (used): none — keel's kernel and runtime are built together, so every number the kernel
answers is a variant. A program built against an older `abi` would trap.

Clean form: a total conversion beside the checked one, compiler-supplied for every simple enum
(`Errno.of(n) -> Option[Errno]`, or `n as? Errno`), and optionally a way to declare an enum open
(`@open enum Errno: i64` keeping an `Other(i64)`-like reading for unknown values).

## 42. A function in a program's entry file may not be generic once anything around it captures (minor)

**FIXED in sysl census-35 7e2a32d3 (`generic-nested-fns`; prerelease `7e2a32d396`):** a nested
function may be generic and capture, instantiated at the calls in its body. `files`' and `fscheck`'s
`refused[T]` take the call's `Result` again, and the `.err()` at every call is gone. Control: a wrong
`want` in `fscheck` prints `FAILED: set_current_dir(/hello.txt) answered 'not a directory', …`.

Milestone 8, `user/files`. A program's entry file is a body (`reference/modules.md § The entry file
is a body`), so its functions are nested functions of it. A helper that checks any call's error:

    var failures = 0

    failed[T](r: Result[T, int])
        if !r.is_ok() then failures += 1

    val r: Result[string, int] = Err(1)
    failed(r)

    error: 'failed' is declared inside a function body and cannot be generic — the type arguments
    would have nowhere to come from, since nothing outside the body calls it
    error: undefined name 'failures'

The reason given is not so: the body calls it, with a concrete type. The same function without the
capture (no `failures`) compiles and runs generic. The second diagnostic is a cascade (`failures` is
declared, above). Workaround (used): the helper takes `r.err()`, an `Option[Errno]`, instead of the
`Result`. Clean form: a nested function may be generic, instantiated at the calls in its body; or the
message names the capture as the reason.

## Milestone 9: sysl targets keel

Findings 43-46 are against the prerelease `ab820b7bf1`, the first with `sysl.fs.sys`. Found while
writing `user/fsys` (the twenty-five hooks over keel's system calls), five programs written with
`sysl.fs` (`cp`, `cmp`, `cat`, `ls`, `fscheck`), argv on the user stack and the calls `sysl.fs` needed
that keel lacked (`getcwd`/`chdir`, `truncate`/`ftruncate`, `access`). Ranked: 43 is a defect that
stops every `sysl.fs` program from linking on keel — the milestone's yardstick waits on it; 44 is what
`sysl.fs` still withholds from a target that can answer it; 45 and 46 are minor. None was fixed here,
and nothing in keel works around 43: the boot test is red against `ab820b7bf1` and green against a
scratch copy of its library with the one change below.

## 43. `sysl.fs`'s path for a target with no C library calls C's `snprintf`, and nothing says so until the link

**FIXED (sysl branch `fs-no-snprintf`, census-35 87ec6b74; prerelease `87ec6b7437`):** integer format
specs are rendered by sysl (`sysl.fmt.format_int`) on every target, and a reached float spec or `%s`
on a target with no C library is refused at compile time. Milestone 9's boot test passes unpatched.

**A defect, not a gap.** `sysl.fs.sys` is built so a target with system calls and no libc gets all of
`sysl.fs` by answering its hooks, and the compiler checks exactly that — a program missing a hook is
refused, naming it. `cp` supplies all of them and still does not link:

    $ sysl build --target aarch64-freestanding -o scratch/user/cp.elf user/cp
    sysl: error: clang failed (exit 1):
    ld.lld: error: undefined symbol: snprintf
    >>> referenced by sysl.code.o.ll
    >>>               sysl.code.o:(sysl.fs$IoError.message) in archive …/std.syslib

`IoError.message` (`library/sysl/fs/error.sysl`) formats with a counted spec in the two arms a no-libc
target reaches — `InvalidUtf8(at) -> f"not UTF-8 at byte $at%d"` and the non-`posix`
`system_text`, whose whole purpose is that target: `f"error $code%d"`. **A counted spec lowers to
`sysl.str.fmt_i`, which calls `snprintf`, on every target**; a plain hole does not. The shortest input
(`sysl build-c --target aarch64-freestanding`, then `llvm-nm -u` on the archive):

    @export("probe_counted")
    counted(c: int) -> usize = f"error $c%d".bytes.len     // U snprintf  (sysl.str.fmt_i)

    @export("probe_plain")
    plain(c: int) -> usize = f"error $c".bytes.len         // sysl.str.int — no C at all

Any program that prints an `IoError` — every `cp` that reports why it failed — reaches it.

Workaround: none taken. Defining `snprintf` in keel's runtime would be writing C's formatter in sysl
to cover a library bug. The fix is in `error.sysl`: `$code` and `$at` with no `%d` (the two values are
integers, so the spec adds nothing); with that change in a scratch copy of the library (`SYSL_LIB`),
the whole milestone passes. The second half is the gap under it: a counted spec needing libc is
invisible on a hosted target and is only found at a freestanding link, so either `fmt_i` stops
needing `snprintf` for the integer specs, or a freestanding build refuses a counted spec where it is
written, the way it refuses an unanswered hook.

## 44. `metadata`, the walk, `remove_dir_all`, `copy_dir_all`, `make_temp_dir`, `canonicalize` and `publish_dir` are `#if posix` though they are written over the hooks

**FIXED in sysl census-35 8619de66 (`fs-hooks-public`; prerelease `8619de6609`). Gap closed.** Every one
of them is now declared wherever `sysl.fs.sys` is, and a hook answering `-1` surfaces as `IoError`
"not supported on this target". keel uses them unchanged: `ls -l` is `sysl.fs.metadata` per entry
(kind and size; keel keeps no times), `rm -r` is `remove_dir_all`, `cp -r` is `copy_dir_all` — the
last needing keel's `chmod` hook to accept the bits an entry already has (finding 50). The boot test's
first session drives all three.

A keel program that asks for a file's metadata gets an undefined name:

    import sysl.fs
    fs.set_permissions("/hello.txt", 0o600)      // or fs.metadata(p), fs.walk(root), fs.remove_dir_all(d)

    error: undefined function 'sysl.fs.set_permissions'

Each is written over `sysl.fs.sys` alone — `metadata`/`link_metadata` are one `fsys.stat` into
`Meta`, `set_permissions` one `fsys.chmod`, `make_temp_dir` one `fsys.temp_dir`, the walk and
`remove_dir_all` `entries` plus `link_metadata` — and keel answers every hook they reach: its `stat`
fills `mode` with POSIX's type bits, so `Meta.is_dir()` would read right. The gate's stated reason
(`meta.sysl`: "a Windows reading of a filesystem entry is a different struct") is about a C library's
`struct stat`, which the hook layer exists to hide: `sysl.fs.Stat` *is* the POSIX shape whoever
supplies it. So the gate is keyed on the wrong fact — whether the target has a POSIX C library —
rather than on whether something answers `sysl_fs_stat`. Milestone 10's `ls -l` and `rm -r` are
these calls.

Workaround: none needed in this milestone (`cp`, `ls`, `cat` use none of them). keel supplies
`chmod` and `temp_dir` anyway (answering `-1`), though nothing a keel program can call reaches them.

Clean form: the reading surface declared wherever `sysl.fs.sys` is (a non-POSIX supplier fills the
same thirteen numbers, or leaves them zero, as the struct's comment already allows), with the
Windows case answered by that platform's supplier rather than by a `#if` in the portable layer.

## 45. A runtime's exports vanish unless a file imports its module, while the module's top-of-file `asm` stays (minor)

keel's user runtime is a workspace member (`rt`) that carries `_start` (top-of-file `asm`: `bl main`,
`bl keel_user_finish`), the exported `putchar`/`exit`, and the allocating pair named by the program's
`allocator` block. `cp` names nothing from it — `print` and `exit` reach it by symbol — so its first
draft did not import it:

    // user/cp/main.sysl, with rt in the manifest's dependencies
    import sysl.fs
    main(args: []string) …

    ld.lld: error: …/user.ld:11: symbol not found: keel_user_alloc
    ld.lld: error: undefined symbol: keel_user_finish

The `asm` was laid down (it is never pruned) and calls `keel_user_finish`, but the module was not
reached, so its `@export`s were not roots and were dropped — the one half of the module needing the
other. The hooks module (`fsys`) is not imported by `cp` either and its exports *are* kept, because
they define `sysl.fs.sys`'s externs, which `sysl.fs` reaches. Workaround (used): every program writes
`import rt.keel.user`, unused. Clean form: a module's `@export`s are roots whenever its top-of-file
`asm` is laid down (or a manifest dependency that supplies the entry or the allocating pair counts
as reached).

## 46. On a target with no C library, an error `IoError` has no name for says only "error N", and the supplier cannot give it words (minor)

keel's errors that `IoError` does not name arrive as `Other(n)`, and its `message` on a non-`posix`
target is `f"error $code"` — so removing a file another process has open (keel answers `EBUSY`) says
`error 16`. On a hosted target the words come from the platform (`sysl_fs_strerror` over
`strerror_r`); that shim is the one call not in `sysl.fs.sys`, so a supplier that answers every
filesystem call cannot say what its own error numbers mean. Workaround: none needed (keel's `cp` never
meets one in the tests). Clean form: `sysl_fs_strerror` becomes the twenty-sixth hook, optional —
answered `-1` where the supplier has no words, which is today's behaviour.

## Milestone 10: processes and a shell

Findings 47-49 are against the prerelease `87ec6b7437`. Found while moving the user programs out of
the kernel's image onto the disk, giving keel a process model (`spawn`, `wait`, `getppid`, a process
table, orphans handed to init), an interrupt-driven console with a line discipline, and writing `init`,
`sh` and five more utilities in sysl. Ranked: 47 is a check that cannot be stated at the grain a
kernel needs, so the only way to keep it is to hide an edge from it; 48 is the standard library
reaching C's names for reading standard input, found only at the link; 49 is why the shell does not
use `sysl.process`. None was fixed here.

## 47. `@no_alloc` is a property of a whole module, so an exception entry whose interrupt path must not allocate and whose system-call path must cannot say so

**FIXED in sysl 0.1.0-alpha.6:** `@no_alloc` may be written on a function, checked through every call
from it (`error: this reaches 'grow', which makes a slice with storage of its own, by the call path
'on_irq' → 'grow' → … and 'on_irq' declared '@no_alloc'`). `keel.trap` is no longer `@no_alloc` as a
module: `keel_trap` calls `proc.user_sync` and `proc.returning_to_user` by name, and everything else —
`kernel_side` (both IRQ slots and EL1's synchronous one), `probe`, `sysl_bounds_fail` — is `@no_alloc`
itself. The `keel_user_sync`/`keel_returning_to_user` symbols are gone. `keel_console_interrupt` stays an
`extern` (keel.proc imports keel.console), but it is now `@no_alloc` at its definition, so the edge the
`extern` hides is checked from the other side.

`keel.trap` is `@no_alloc`: its IRQ path (`dispatch`, the timer, the scheduler's preemption, the
drivers' interrupt handlers) runs on whatever stack the interrupt landed on, and the check through
every call is what keeps it allocator-free. The same module's `keel_trap` also takes the synchronous
exception from EL0 — a system call — and hands it to `keel.proc.user_sync`. Milestone 10's `spawn`
has to allocate: the executable read into a buffer, the argument strings, the `Process` box, the
thread's closure. The build stops at the call in the trap module:

    error: this reaches 'keel.proc.lay_out_args', which makes heap storage, and this module declared
    '@no_alloc' — an allocator-free module may only call what is allocator-free itself
       --> kernel/keel/trap/trap.sysl:187:14
        |
    187 |         proc.user_sync(&frame.x[0], u64(syndrome(raw).ec), u64(syndrome(raw).iss))
        |              ^^^^^^^^^

The check is right that the call allocates, and wrong about whose promise it breaks: the system call
runs on the process's own kernel stack with interrupts enabled, where a kernel allocates as a matter
of course. The property belongs to the *IRQ entry*, and there is no way to put it there:

    @no_alloc
    @export("on_irq")
    on_irq(n: u64) -> u64 = n + 1

    error: this attribute belongs in the file's header, on the lines directly after 'module' and
    before everything else — it is a property of the whole module, not of the statements below it

The reference says the same (`modules.md`: "no execution that begins in this module's own code makes
heap storage"). The other arrangements both lose something: taking `@no_alloc` off `keel.trap` stops
checking the fault paths and the vector code's own calls; moving the dispatch of EL0's synchronous
exceptions out of the module needs a second vector entry in assembly, since every slot shares one
tail that calls `keel_trap`.

(While finding this, `echo([LF])` — a one-element array literal passed where a `[]const u8` is
wanted, in the console's line discipline — was reported as making heap storage too. It is the same
check working, but a constant one-byte argument is not where a kernel author expects an allocation.)

Workaround (used): `keel.trap` declares `extern "keel_user_sync" user_sync(...)` and `keel.proc`
`@export`s the function under that symbol. The check stops at an `extern`, so the one edge it should
not follow is hidden from it — and so would be any edge written that way, which is the cost: nothing
distinguishes "this edge allocates on purpose" from "this edge was hidden".

Clean form: `@no_alloc` on a function (an entry point), checked through every call from it, beside
the module form; or an annotation on a call or an `extern` saying the callee is outside the promise
(`@allocates`), so the exception is written where it is made and is visible to a reader.

## 48. `sysl.io`'s standard input and `sysl.flush` reach C's `read`, `memchr` and `fflush` by name, and a target with no C library learns so at the link

**FIXED in sysl census-35 8619de66 (`stdin-hooks`; prerelease `8619de6609`):** `sysl.io.sys` declares
three hooks, `sysl_io_read`/`sysl_io_write`/`sysl_io_flush` (a count, or an `IoError` code negated,
`-1` for unsupported), and a freestanding program that reaches one unanswered is refused at compile
time naming it — which is how the unchanged keel met this prerelease (`define 'sysl_io_read' with
'@export'`). `memchr` is no longer reached. keel's `user/fsys` now answers the three hooks with
`status`'s mapping, and the runtime's C-named `read`, `fflush` and `memchr` are gone; `llvm-nm` of every
user ELF names none of them.

The shell reads its commands with `sysl.io.lines(&stdin())`. On `aarch64-freestanding` the program
builds and the link fails:

    ld.lld: error: undefined symbol: memchr
    >>> referenced by sysl.code.o.ll
    >>>               sysl.code.o:(sysl.io$Lines.line_end) in archive …/std.syslib

The shortest input (`sysl build-c --target aarch64-freestanding`, no diagnostic, then `llvm-nm -u`):

    import sysl.io.{lines, stdin}

    @export("probe")
    probe() -> usize
        var input = stdin()
        var n: usize = 0
        for line in lines(&input)
            n += line.bytes.len
        flush()
        n

    U exit  U fflush  U free  U malloc  U memchr  U putchar  U read

`malloc`/`free` are the manifest's allocating pair and `putchar`/`exit` are what `print` and `panic`
are documented to need from a freestanding program. The other three are not documented anywhere a
freestanding author would look: `FdReader.read` calls `sysl.sys.sysl_read` = C's `read`,
`Lines.line_end` calls `sysl_memchr` = C's `memchr`, and `flush()` is `fflush(NULL)`. `sysl.fs` was
given exactly the seam this lacks (finding 40): a freestanding program that reaches a filesystem
hook without supplying it is refused at compile time, naming the hook. Reading a descriptor is the
same operation as `sysl.fs.sys`'s `sysl_fs_read`, which keel already answers.

Workaround (used): keel's user runtime defines `read` (over the `read` system call; for descriptor
0 it first pushes out what `print` has collected, so a prompt appears before the shell waits),
`fflush` (pushes the same line out) and `memchr` (a loop) under C's names — as it already defines
`putchar`, `memcpy` and the rest.

Clean form: on a target with no C library, `sysl.io`'s descriptor reads go through a hook (or
`sysl_fs_read` itself) and `flush` through another, both covered by the compile-time check that
names what is missing; and `memchr` written in sysl there, as `putbytes` already is (`#if hosted`).

## 49. `sysl.process` is fork/exec over C shims, so a target with its own process calls has nothing to supply, and nothing in it can give a child a file as its output

**FIXED in sysl census-35 7e2a32d3 (`process-hooks`; prerelease `7e2a32d396`):** `sysl.process.sys`
is a hook layer — `sysl_proc_spawn` (path, argv as `Text`s, env, dir, three descriptors),
`sysl_proc_wait` (how it ended: exited, signalled, timed out), `sysl_proc_kill`,
`sysl_proc_temp_path` — answered like the fs and io hooks; `run`/`start` take a `Stdio` per stream
(`Inherit`, `ToFile`, `ToPath`); a child the kernel ended for a fault is reported as the POSIX signal
for it. keel.fsys exports all four: spawn over call 22 (an environment, a directory, or a standard
input or error of the child's own answer `UNSUPPORTED`), wait over 23 (a fault becomes `Signalled`:
aborts 11, alignment 7, `brk` 5, a kill 9, else 4), and kill, a bounded wait and `temp_path` answer
`UNSUPPORTED`. `sh` runs every command with `process.run(path, args, stdout = ToFile(f))` and no
longer imports keel's `spawn`/`wait`. Control: the wait hook answering code 0 fails the transcript at
`sh: false: exit status 1`.

The shell is the program `sysl.process` is for — start a program with a list of arguments, wait,
read how it ended — and it cannot use it on keel:

    import rt.keel.user
    import sysl.process

    process.run("/bin/ls", ["/"]) match
        Ok(_) -> exit(0)
        Err(_) -> exit(1)

    $ sysl build --target aarch64-freestanding … user/procprobe
    ld.lld: error: undefined symbol: sysl_proc_start
    ld.lld: error: undefined symbol: sysl_proc_wait

The module is `@requires(posix)`, and a manifest that mentions no capabilities provides them all
(`packages.md`), so a freestanding program reaches it and fails at the link, naming C shims in
`__posix__/spawn.c` (`fork`, `execvp`, `waitpid`) — the shape `sysl.fs` had before finding 40 was
answered. There is no hook layer to supply, though keel's `spawn`/`wait` are each one call. And the
surface would not carry a shell even with one: a child's output can be inherited or captured into a
buffer (`capture`, `start(…, stderr)`), but not sent to a file or a descriptor the caller opened, so
`>` has no spelling; and `Status` (exit code, signal, timed out) has no case for a child the kernel
ended for a fault, which is how keel reports one.

Workaround (used): the shell uses keel's runtime directly — `user.spawn(path, args, out_fd)`,
`user.wait(pid) -> (pid, ExitStatus)` — and `user.open` for the `>` file. Everything else it does
(the current directory, `cd`, `pwd`) is `sysl.fs`.

Clean form: a `sysl.process.sys` seam like `sysl.fs.sys` — start (program, argv, directory, and a
descriptor or "inherit" for each standard stream) and wait (pid → how it ended) — answered by
`__posix__` on a hosted target and by the program on one without a C library, under the same
compile-time check; a `Stdio`-like choice per stream (inherit, a file, a pipe, captured) in `run` and
`start`; and a `Status` case for "ended by the system" that is not a signal number.

## After milestone 10: `ls -l`, `rm -r`, `cp -r` (branch `lsrm`)

With 44 fixed, the three are each one `sysl.fs` call. One minor gap.

## 50. `copy_dir_all` sets every entry's permissions unconditionally, so a target that cannot set them cannot copy a tree (minor)

**FIXED in sysl census-35 7e2a32d3 (`copy-without-perms`; prerelease `7e2a32d396`):** `copy_dir_all`
treats a `set_permissions` that answers `UNSUPPORTED` as nothing to carry, and any other error as a
failure. keel's `chmod` hook is back to answering `sysl.sys.UNSUPPORTED` outright, and `cp -r` passes
with it — the control below, which used to fail, is now the shipped hook.

`cp -r` is `fs.copy_dir_all(from, to)`. keel's `chmod` hook answered `-1` (finding 44's supplier
table had it so for every target without permissions), and `copy_dir_all` ends each entry with
`set_permissions(dst, e.meta.permissions())?` (`dirs.sysl`). So on such a target every tree copy is
refused, `cp: /t: not supported on this target`, even when the copy already has exactly those bits.
Its doc comment carries permissions because an executable copied with `copy_file` stops being
executable; a target with no permission bits has nothing to carry, and the hook contract has no way
to say "this target has no permissions", only "this call cannot be done".

Workaround (used): keel's `chmod` hook stats the path and answers 0 when the bits asked for are the
bits it already has, `-1` otherwise. That holds on keel, which gives every new entry one default, so
a copy always matches; a target whose defaults differ would still fail. Control: the hook put back
to `-1` fails the boot test at `cp -r` with exactly the line above.

Clean form: `copy_dir_all` skipping `set_permissions` (or accepting an unsupported answer) where the
target has no permission bits, or `Meta` saying whether `mode`'s permission bits mean anything there.

## Milestone 11: networking

Findings 51-54 are against the prerelease `8619de6609`. Found while writing `keel.net` — a virtio-net
driver over the virtio-mmio transport the disk uses (now shared, `keel.virtio`'s `queue.sysl`), an
ARP/IPv4/ICMP/UDP stack in the kernel, a UDP echo service on port 7, five socket system calls and
`/bin/udpecho`, a sysl program serving the same echo from EL0. Ranked: 51 is what every protocol
header costs, a wrapper type per field width for want of a byte order; 52 is a distinct type that
cannot be a constant or live in zeroed storage, which is exactly what an address type is for; 53 is a
small inconsistency (reported as a bug) about writing through a `val` pointer; 54 is milestone 9 and
10's question again for sockets. Findings 36 (the card's buffers are bounce-copied, as the disk's are)
and 37 (the card's interrupt must not sleep, and nothing checks it) apply unchanged. None was fixed
here.

## 51. A wire field cannot be declared big-endian, and the library leaves byte order to slice readers that answer `Option`

**FIXED (checked on sysl 0.23.0), and adopted:** `@byte_order(big)` above a struct. `wire.sysl`'s
headers are `@packed` big-endian structs of `u16`, `u32` and `Ip`, and `Be16`/`Be32` are gone. The
ABI's `sockaddr_in` keeps `swap16`/`swap32` until finding 84 is fixed.

Milestone 11, every header in `keel.net`'s `wire.sysl`. A protocol header is a struct laid over the
frame's bytes: Ethernet's EtherType, IPv4's length, identification, checksum and addresses, UDP's
ports — all big-endian, on a little-endian machine. `@packed` lays the struct out exactly, and that is
the problem: an integer field is read in the machine's order (`hosted`, `sysl run`):

    @packed
    struct Ipv4
        ver_ihl: u8
        tos: u8
        total: u16
        ...
    var frame: [40]u8 = [0; 40]
    frame[2] = 0x00
    frame[3] = 0x54                     // 84, as the wire spells it
    val h: *Ipv4 = ptr_cast(&frame[0])
    print(h.total)                      // 21504

The reference says so on purpose (`attributes.md § @packed`: "a claim about endianness, which nothing
in sysl is allowed to make … A wire format's byte order belongs to the protocol rather than to the CPU,
and stays with `sysl.encoding.binary`'s `get_u16_le` and the rest"), and `sysl.encoding`'s own header
says the library deliberately has no `swap_bytes`. What `sysl.encoding` offers is
`get_u16_be(b: []const u8) -> Option[u16]` and `put_u16_be(b: []u8, v: u16) -> bool`: a reader over a
slice that answers `None` when the slice is short. A stack that has checked the frame's length once
then writes, for every field of every header, a sub-slice by hand-computed offset and an unwrap of an
`Option` that cannot be `None` — the struct, its `@assert`ed offsets and its field names are all lost,
and the offsets live in the code instead of in a declaration.

Rust has the same split and answers it in libraries (`zerocopy`'s `U16<BigEndian>`, `network-types`);
C has `ntohs` and a struct of `uint16_t` the reader must remember to convert, which is the bug the
byte-order wrapper exists to prevent.

Workaround (used): `struct Be16 { hi: u8, lo: u8 }` and `struct Be32 { b: [4]u8 }` with `get()` and
constructors `be16(v)`/`be32(v)`, every multi-byte header field one of them. Every field being bytes,
every header has alignment 1 and needs no `@packed`; `h.total.get()` reads, `h.total = be16(n)`
writes. It works (the boot test's checksums are verified by slirp and by the host), and it is a type
per width that every protocol package will write again.

Clean form: a byte order on an integer field or a whole struct (`@byte_order(big)`, or big-endian
integer types `u16be`/`u32be` that convert to and from `u16`/`u32` with the swap in the conversion),
honoured by loads and stores — finding 39's clean form already asks for the attribute; this is the
case that needs it.

## 52. A `new` type has no zero and cannot be a constant, so an address type can be neither a well-known value nor a field of zero-filled storage

**FIXED (checked on sysl 0.23.0), and adopted:** a `new` type that checks nothing has its base's zero
and may be a `const`. The ARP table, the queued datagrams and the TCP table hold an `Ip`, and `OUR_IP`,
`GATEWAY` and `ANY_IP` are constants.

Milestone 11, `type Ip = new u32` — the type finding 17 says is spellable, used for an IPv4 address so
that one is not passed where a port, a length or a sequence number is wanted. The first two things an
IP stack writes with it are refused:

    const OUR_IP: Ip = Ip(0x0a00_020f)

    error: 'OUR_IP' is declared Ip, which is a 'new' type — reaching one from its base is a written
    conversion, and a constant is the value it is written as, so there is nowhere here to write it

    private struct ArpEntry
        valid: bool
        ip: Ip
        mac: Mac
    private var stack: Stack            // holds [8]ArpEntry

    error: 'keel.net.stack' needs a value: storage with no initializer starts at its type's zero, and
    keel.net.Stack has none

(the shortest form: `type Ip = new u32; struct Entry { ip: Ip }; var e: Entry` — *"Entry has no zero
value, so 'e' needs an initial value"*.) The reference states the second rule for a *constrained*
type (`errors.md § A constrained type has no zero value`: "whether or not the range contains zero");
a `new u32` has no range and no predicate, so every `u32` is an `Ip`, zero included, and the rule
protects nothing here. And an initializer is no way round it in a kernel: `var stack: Stack =
Stack(...)` with an `Ip(...)` inside does not fold, so it would be filled by a `main` that `_start`
never calls — now refused at compile time, which is finding 31's fix working.

So the type that exists to keep addresses apart cannot be the type of an address in kernel storage
(the ARP table, a queued datagram's sender), and a well-known address cannot be a constant.

Workaround (used): storage holds the address as `u32` (`ArpEntry.ip`, `Datagram.from`), converted at
every read and write, and the well-known addresses are functions, `our_ip() -> Ip` and `gateway() ->
Ip`. `Ip` survives only in signatures.

Clean form: a `new` type with no range and no predicate has its base's zero, and a `const` of one is
the base value written through the conversion (`const OUR_IP: Ip = Ip(0x0a00_020f)` folds exactly as
`u32` would); the no-zero rule kept for types that check something.

## 53. A `val` raw pointer writes through `p[i] = v`, but `p[a..<b]` of it is a `[]const T` (bug, minor)

**FIXED in sysl census-35 7e2a32d3 (`val-ptr-slice`; prerelease `7e2a32d396`):** a view of a `*T` is
`[]T` whatever binds the pointer. `sys_sendto`'s and `files`' byte views are `val` again.

Milestone 11, `sys_sendto` copying a `SockAddr` in from the program through a byte view of a local:

    fill(b: []u8)
        b[0] = 7

    var x: u64 = 0
    val p: *u8 = ptr_cast(&x)
    p[0] = 9                    // accepted: writes x
    fill(p[0..<8])              // refused

    error: a '[]const byte' views elements it may not write, and a '[]byte' is a licence to write
    them — so the one does not become the other

A `val` promises its *name* is written once; a `*T` does not hold the bytes it points at (the
compiler's own rule for places: an index into a slice or through a pointer leaves the binding's
storage, which is why `p[0] = 9` is accepted). `arrays.md` makes slicing a `val` `[]const T` for a
`val` *array*, the binding's own bytes; a raw pointer's view (`arrays.md § A raw pointer is indexed
anyway`) "owns nothing", and inheriting the binding's `val` there disagrees with the subscript beside
it. The diagnostic names neither the binding nor the pointer.

Workaround (used): `var raw: *u8 = ptr_cast(&to)` — the same pointer, never reassigned.

Clean form: a view of a `*T` is `[]T` whatever binds the pointer (`[]const T` for a `*const T`, if
that exists), as its subscript already is.

## 54. The standard library has no datagram socket, and its TCP module is C shims with no seam a target without a C library can answer

**FIXED in sysl 0.1.0-alpha.6:** `sysl.net` (was `sysl.posix.net`) has `UdpSocket` beside the stream
`Socket`, and every call goes through `sysl.net.sys`'s hooks, an address crossing as an `Endpoint`.
keel.fsys answers them over keel's socket calls (net.sysl: datagrams only, a stream socket
`UNSUPPORTED`, a numeric name resolving to itself), and `udpecho` is written with `sysl.net`.

Milestone 11, `/bin/udpecho`. The program a socket API is for — bind a port, receive a datagram and
its sender, send one back — cannot be written with the standard library on keel, for three reasons,
each the shape findings 40, 48 and 49 had for files, standard input and processes:

- **There is no UDP.** `sysl.posix.net` is TCP only, and says so (*"What is deliberately out: UDP,
  multicast, unix domain sockets, non-blocking mode …"*); `sysl_net_socket` in its `__posix__/net.c`
  hard-codes `SOCK_STREAM, IPPROTO_TCP`. A portable `sysl.net` is promised "later, over this".
- **What there is reaches C by name, and keel learns so at the link.** The module is
  `@requires(posix)`, which a manifest that mentions no capabilities provides, so a freestanding
  program compiles against it. A probe (a workspace member depending on `rt`, built and removed):

      import rt.keel.user
      import sysl.posix.net

      net.resolve_passive(8007) match
          Ok(addrs) ->
              net.socket(addrs[0]) match
                  Ok(s) ->
                      var sock = s
                      val _ = sock.bind(addrs[0])
                  Err(_) -> user.exit(1)
          Err(_) -> user.exit(1)

      $ sysl build --target aarch64-freestanding … user/netprobe
      ld.lld: error: undefined symbol: sysl_net_resolve
      ld.lld: error: undefined symbol: sysl_net_socket
      ld.lld: error: undefined symbol: sysl_net_bind

  No diagnostic names a hook to supply, as `sysl.fs` and `sysl.io` now do; there is no
  `sysl.posix.net.sys` layer at all. Supplying `sysl_net_*` under those names from the program would
  work at the link and mean implementing C's `getaddrinfo` contract.
- **The address is C's.** `Address` is 128 opaque bytes laid out as a `sockaddr_storage` by the C
  shim and read back through `sysl_net_family`/`sysl_net_text`; there is no sysl spelling of an IPv4
  address and a port, so a hook layer would have nothing typed to pass across.

Workaround (used): keel's own calls, wrapped in the user runtime — `user.socket()`, `bind(sd, port)`,
`recvfrom(sd, into, timeout_ms) -> (n, SockAddr)`, `sendto(sd, bytes, SockAddr)`, `sockclose` — over
system calls 25-29, with `SockAddr { ip: u32, port: u16 }` in `keel.abi`. udpecho is 50 lines of sysl
and uses the standard library only for `parse_int` and `print`.

Clean form: a `sysl.net` whose addresses are sysl values (an `Ipv4`/`Ipv6` address and a port), a
`UdpSocket` beside the stream (`bind`, `recv_from`, `send_to`, a receive timeout), and a
`sysl.net.sys` hook layer — socket, bind, recv-from, send-to, close, and the timeout — answered by
`__posix__` on a hosted target and by the program on one without a C library, under the same
compile-time check that names a missing `sysl.fs` hook.

## Milestone 14 survey: a C library written in sysl

keel's libc (for ports only) exports the C names over keel's system calls; clang compiles C against
our headers and links `libc.a`. Every element was probed against prerelease 7e2a32d396 at
`aarch64-freestanding`; the C and the sysl archive were linked with ld.lld and run under QEMU. What
works directly: C-named `@export`s that clang-built C links, the `v*` family over `*va_list`, struct
layouts `@assert`ed against `c const offsetof`, `setjmp`/`longjmp` as module asm, `malloc` & co as
the program's allocator pair, `qsort` comparators and `atexit` tables.

## 55. `va_arg` reads only the stack on AAPCS64 targets other than Darwin (bug)

```
sum(n: int, ...) -> int
    var ap = va_start()
    var total = 0
    for _ in 0..<n
        total += va_arg(ap)
    total
```

`sum(3, 10, 20, 30)` answers **12** at `aarch64-freestanding`, with no diagnostic;
`reference/ffi.md § Variadic functions` promises 60, which is true only on aarch64-macos. sysl emits
LLVM's `va_arg` instruction, which the AArch64 back end lowers only for Darwin's `char *` va_list: on
AAPCS64 it bumps `__stack` and never reads `__gr_offs`/`__vr_offs`. `va_start` builds the 32-byte
struct correctly. Clang never emits the instruction for AArch64; it expands the walk itself. Almost
certainly also wrong on aarch64-linux and android. The avoided workaround: a hand-written walker over
`{__stack, __gr_top, __vr_top, __gr_offs, __vr_offs}` (ran green). Fix: expand `va_arg` in sysl's
AAPCS64 lowering as clang does.

## 56. An `@export` may not be variadic, so `printf`, `open`, `fcntl`, `execl` cannot be defined

```
@export("printf") c_printf(fmt: *u8, ...) -> int
```
```
'c_printf' is variadic, and what a C caller promotes into the tail is decided by the prototype it
compiled against rather than by this declaration — take a 'va_list' parameter instead, which states
the same thing and is what C's own 'v' variants do
```

For a C library the promotion argument is moot: the library's own header is the prototype every
caller compiles against. `reference/ffi.md § Variadic functions` itself names "a function that must
be callable from C at a variadic signature" as a concrete case. The avoided workaround: ~20 lines of
module asm per entry point saving x1–x7/q0–q7, building the `va_list` and branching to the `v` twin.
(Depends on 55 for the body.)

## 57. Module storage cannot be `@export`ed, so `errno`, `environ`, `stdin`/`stdout`/`stderr`, `optarg` cannot be defined

```
@export("errno")
var errno: int = 0
```
```
'@export' names what C sees — a function's symbol, or the name a struct's or a type's 'typedef'
carries in a generated header — and this declares none of them …
```

The reference covers only the reading direction (`§ An extern also declares a variable`). The
avoided workaround (ran): define the storage in module asm `.bss` and reach it through `extern`,
every size a hand-copied number nothing checks against `sizeof`.

## 58. The address of module storage is not constant data (`FILE *stdout = &files[1]`)

```
var files: [3]File = …
val stdout_ptr: *File = &files[1]      // reached from an export
```
```
… reaches 'keel.libc.stdout_ptr', which is module storage an initializer fills before the program's
own statements run. This artifact has no entry point to fill it in, and 'aarch64-freestanding' is
freestanding …
```

In C this is a link-time constant (a relocation). `reference/ffi.md § What constant data is` lists
scalars and `ptr_cast` of an integer and is silent on the address of a module binding. Avoided
workaround: compute it in a function, or lay it out in asm as in 57.

## 59. A C runtime written in sysl cannot call the C program's `main`

```
extern "main" program_main(argc: int, argv: **u8) -> int      // in a build-c archive
```
```
an 'extern' may name 'main' only on an image that starts somewhere else, whose entry calls it — and
this archive has no entry of its own, so 'main' is the C program's
```

`reference/packages.md` refuses it because "its `main` being the C program's" — but calling the C
program's `main` is exactly a crt0's job. Avoided workaround (ran): `_start` in asm doing
`bl __libc_start; bl main; bl exit`. Wanted: a way for an archive to declare itself the C runtime
(for instance a manifest `entry` on a `build-c` target), after which the extern is allowed.

## 60. Float ↔ text leans on C's `snprintf`/`strtod`, so a libc written in sysl has nothing for `printf("%f")` or `strtod`

```
f"${x}%.3f"            // x: f64, at aarch64-freestanding
```
```
'%.3f' is applied by C's 'snprintf', and 'aarch64-freestanding' has no C library under it to supply
one — only an integer specifier is rendered without C …
```

`library/sysl/print.sysl:132` and `library/sysl/text/parse.sysl:202` say float formatting and parsing
go to C. The libc *is* the `snprintf` sysl wants. Avoided workaround: Ryu/Grisu plus a correctly
rounded `strtod` hand-written inside keel's libc — several hundred lines that belong in
`sysl.fmt`/`sysl.text`, where integer formatting already moved. (keel must also save FP state per
process before C code may use floats: a keel item, not sysl's.)

## 61. `long double` has no sysl type (minor)

`ld_id(x: f128) -> f128 = x` → *"'f128' is not lowered yet — the widest float is 'f64'"*, as
`reference/types.md` says. The libc leaves `strtold`, `%Lf` and `<math.h>`'s `l` variants out.

## 62. Three diagnostic defects on the way (bugs, minor)

- 56's refusal advises "take a 'va_list' parameter"; `ap: va_list` is refused twice, and what works
  is `*va_list`. The advice should say `*va_list`.
- Some `@export` refusals end "… or a struct built out of those. " with an empty advice half.
- After `'f128' is not lowered`, the export check reports the same parameter again as "is ?, which
  C has no way to spell"; an unknown type should be silent.

Also seen, keel's side: a libc cannot depend on `rt` (both export `exit`, and `rt`'s `extern "main"`
is refused in an archive), so the svc wrappers move to a `user/sys` package; and an unnamed root
module's functions get bare global C names, so all libc code lives in module `keel.libc`.

## 63. The standard library has no notion of a process's user, and `sysl.fs` reads an owner but cannot change one

**FIXED in sysl 0.1.0-alpha.6:** `sysl.fs.set_owner` over a `sysl_fs_chown` hook, and
`sysl.process.user()`/`group()`/`real_user()`/`real_group()`/`set_user`/`set_group` over
`sysl_proc_get_id`/`sysl_proc_set_id`. keel.fsys answers all three (one uid per process, so the real ids
are the effective ones); `id`, `whoami`, `chown`, `login`, `su` and the shell's prompt use them, and the
runtime's `getuid`/`getgid`/`setuid`/`setgid`/`chown` are gone.

Milestone 12, `/bin/id`, `/bin/whoami`, `/bin/chown`, `/bin/login`, `/bin/su`. `sysl.fs` carries the
permission half of ownership portably and completely — `Meta.mode`/`permissions()` to read,
`set_permissions` (the `sysl_fs_chmod` hook) to write — and keel.fsys now answers both. The owner half
is read-only: `Meta.owner` and `Meta.group` are filled from the `stat` hook's `uid`/`gid`, but there is
no `chown` hook and no call that changes either:

    import sysl.fs

    val _: unit = fs.set_owner("/tmp/x", 1000, 100) match
        Ok(_) -> ()
        Err(_) -> ()

    $ sysl build -o own .
    error: undefined function 'sysl.fs.set_owner'

And nothing in the library names the *process's* identity: no `getuid`/`getgid` (or `setuid`/
`setgid`) in `sysl.process`, `sysl.env` or `sysl.posix` (a grep of the 7e2a32d3 library for `getuid`
and `chown` finds nothing). So `Meta.owner` is a number a program cannot compare with "me" without
going around the library.

Workaround (used, small): keel's own calls in the user runtime — `user.getuid()`, `getgid()`,
`setuid(uid)`, `setgid(gid)`, `chown(path, uid, gid)` over system calls 30-33 and 35; `chown` reads the
group it keeps with `fs.metadata(path)?.group`. Mapping a number to a name (/etc/passwd) is keel's own
module `keel.passwd`, which is right: that is a system database, not the standard library's.

Clean form: a `set_owner(path, owner, group)` beside `set_permissions`, over a `sysl_fs_chown` hook
(POSIX `chown`, `UNSUPPORTED` where a filesystem has no owners), and `sysl.process.user()`/`group()`
(and a privileged `set_user`/`set_group`) over a `sysl.process.sys` hook pair, so `id` and `su` are
portable programs and `Meta.owner == process.user()` is the "is it mine" test.

## 64. A width on a string hole needs C's `snprintf` on a freestanding target — but only when the string is not a constant

**FIXED in sysl 0.1.0-alpha.6:** the input below builds for `aarch64-freestanding`. `ls -l` writes
`${owner}%-6s` and `ps` `${p.pid}%5d`; both hand-written `padded` loops are gone.

Milestone 12, `/bin/ls -l`, padding the owner's name to a column:

    show(s: string) = print(f"[${s}%-6s]")

    show("ab")

    $ sysl build --target aarch64-freestanding -o pad .
    error: '%-6s' is applied by C's 'snprintf', and 'aarch64-freestanding' has no C library under it
    to supply one — only an integer specifier is rendered without C. Render the value another way: a
    plain hole of a string needs no C; or, if 'aarch64-freestanding' does have a C library under it
    (newlib under a Pico SDK build, Zephyr, FreeRTOS), grant it in package.hocon: 'targets {
    aarch64-freestanding { capabilities { libc = true } } }'

The same specifier on a module-level `val s = "ab"` builds and prints `[ab    ]` (the value folds), and
`${n}%8d` on a runtime integer is rendered without C. The library already has the C-free renderer for
this: `sysl/render.sysl`'s `display_pad` ("Width and precision count **bytes**, as C's do, so a
`string` renders the same width whether it went through `snprintf` or through here"). Padding a string
is a loop of spaces; nothing about it needs a C library, so the refusal is a gap in the lowering (or a
bug, given that the folded case and the library's own comment both say it can be done here). Finding
60 is the float half of the same dependence on `snprintf`.

Workaround (used, 8 lines): `ls`'s `padded(text, width)` appends spaces in a loop, and the line is
`f"${mode_string(m)} ${padded(owner, 6)} ${m.size}%8d $name"`.

Clean form: lower `%s` with a width, a precision or `-` through `display_str`/`display_pad` on every
target, as `%d` already is, so `%-6s` means the same with or without a C library.

## Milestone 13: shell plumbing

## 65. `sysl.env` has no hook layer, so a target with no C library can supply an environment only by impersonating libc

**FIXED in sysl 0.1.0-alpha.6:** `sysl.env.sys` declares `sysl_env_get`, `sysl_env_count` and
`sysl_env_entry`, text crossing as a pointer and a length; a freestanding program that reads its
environment without answering them is refused at compile time, naming them. keel.fsys answers them
(env.sysl) and `user/rt` no longer exports `getenv`. `environ` stays a `.data` word in the runtime,
but only because `keel_user_start` sets it before `main` fills module storage — nothing outside the
runtime names it now.

Milestone 13, `/bin/env` and the shell's starting variables. `sysl.fs`, `sysl.io` and `sysl.process`
each reach the system through a `*.sys` module of hooks a freestanding program answers with
`@export`s (`sysl_fs_*`, `sysl_io_*`, `sysl_proc_*`). `sysl.env` does not: it names C's own
`extern "getenv"` and `extern environ: **u8` directly.

    import rt.keel.user
    import sysl.env

    for (name, value) in env.vars()
        print(s"$name=$value")

    $ sysl build --target aarch64-freestanding -o env.elf user/env
    ld.lld: error: undefined symbol: environ
    >>> referenced by env.elf.ll ... (sysl.env$vars)
    ld.lld: error: undefined symbol: getenv
    >>> referenced by sysl.code.o.ll ... (sysl.env$raw)

Nothing refuses it before the link — keel's manifests take no capability away, so `os` (the module's
`@requires`) and `posix` (`vars`'s `@needs`) count as provided — and the link error names libc's
symbols rather than a hook the program owes. `sysl.process.sys`'s header promises the opposite for
its own hooks ("refused when it is compiled, naming the hooks it reached").

Workaround (used, ~35 lines in `user/rt`): the runtime defines libc's two names itself — `getenv` as
an `@export`ed sysl function walking the vector, and `environ` as a `.data` word in a top-level `asm`
block (module storage cannot be `@export`ed: finding 57), set by `keel_user_start` to the vector the
kernel lays after argv. keel.fsys reads the same vector (`user.environment()`) to build a child's
environment for `sysl_proc_spawn`.

Clean form: a `sysl.env.sys` hook pair in the house style — `sysl_env_count() -> isize` and
`sysl_env_entry(i, into, room, got) -> int` (text as pointer and length, never a C string) — answered
by `getenv`/`environ` on a hosted target and by an `@export` on a freestanding one.

## 66. `sysl.process` cannot build a pipeline: no standard input for a child, no pipe, and no start that neither waits nor captures

**FIXED in sysl 0.1.0-alpha.6:** `Stdio.FromFile`/`FromPath`, `stdin` on every start, `process.pipe()`
over `sysl_proc_pipe`, and `spawn(…) -> &Spawned` whose `wait` reads nothing. The shell's foreground jobs
— a single command, a pipeline, `<`, `>`, `>>` — run through them. keel.fsys's spawn hook now also does
the `PATH` search its contract asks for (`/bin` when the child has no `PATH`), so the shell names a
program as typed and the child's `argv[0]` is what it was. Background jobs are finding 70.

Milestone 13, the shell's `a | b | c` and `< file`. `Stdio` exists for the two output streams only,
and `begun` hands the hook `stdin_fd = -1` unconditionally, so no call can give a child a standard
input:

    val f = fs.open("/etc/group").unwrap()
    print(process.run("/usr/bin/wc", ["-l"], stdin = Stdio.ToFile(f)))

    $ sysl build -o p main.sysl
    error: function 'sysl.process.run' declares no parameter named 'stdin' — it takes 'program',
    'args', 'dir', 'env', 'timeout', 'inherit_env', 'stdout' and 'stderr'

The other two halves of a pipeline are missing as well: nothing in `sysl.fs`, `sysl.io` or
`sysl.process` makes a pipe (a grep of the 7e2a32d3 library for a `pipe` function finds none), and
`run` waits while `start` always redirects the child's standard output into a temporary file — the
module's own header explains why (a pipe between a waiting parent and a child can deadlock), which
is right for `capture` and is exactly what a pipeline wants instead: every stage started, sharing
pipes, then every stage waited for.

The hook already carries everything needed — `sysl_proc_spawn` takes `stdin_fd`, `stdout_fd` and
`stderr_fd` — and keel.fsys now honours all three and the environment. Only the library above it
cannot ask.

Workaround (used, ~70 lines of `sh`): a single command without `<` still runs through
`process.run(…, env = …, stdout = ToFile(f))`; a pipeline, or a `<`, runs through keel's own calls in
the user runtime — `user.pipe()`, `user.spawn(path, args, stdin =, stdout =, env =)`, `user.wait(pid)`,
`user.close(fd)` — with the shell closing its copy of every pipe end once the stage that needs it has
its own.

Clean form: `stdin: Stdio = Inherit` beside `stdout`/`stderr` (with a `FromFile`/`FromPath`
reading), a `sysl.process.pipe() -> Result[(File, File), IoError]` over a `sysl_proc_pipe` hook, and a
`spawn(program, args, …, stdin, stdout, stderr) -> Result[&Child, IoError]` whose `wait` answers a
`Status` without reading any file — the shape `posix_spawn` with file actions and Rust's
`Command::spawn` both have.

## Milestone 15a: fork and execve

## 67. A tuple of literals in a `match` arm does not take its type from a sibling arm (bug, minor)

**FIXED in sysl 0.1.0-alpha.6:** the input below builds and prints `7`. forktest's stopgap was the
right code anyway (`stop` on a failed pipe), so nothing in keel changed.

Milestone 15a, `/bin/forktest`'s fallback when `pipe` fails. A scalar literal in one arm takes the
type a sibling arm gives (`Ok((a, _)) -> a` / `Err(_) -> 0` is a `u64`), and so does a tuple of
literals once the declaration names the type — but not a tuple of literals with nothing but the
sibling arm to go on:

    pair(ok: bool) -> Result[(u64, u64), int] = if ok then Ok((u64(3), u64(4))) else Err(1)

    val (r, w) = pair(true) match
        Ok(ends) -> ends
        Err(_) -> (0, 0)

    $ sysl build -o p1 .
    error: match arms have different types: (ulong, ulong) and (int, int)
     --> main.sysl:3:14

`val t: (u64, u64) = … match …` compiles and runs (`(3, 4)`), but a destructuring `val` cannot carry
the annotation (`val (r, w): (u64, u64) = …` is refused at the colon, "'=' expected"), so the stopgap
is a whole-tuple binding and a second `val` to take it apart — or `(u64(0), u64(0))` in the arm. The
org's rule ("a `match` takes its type from a sibling arm") says nothing about the arm being a scalar.

Stopgap (used, 0 lines): forktest cannot go on without its pipe, so the arm became `Err(e) ->
stop(…)`, a `-> never` that prints the failure and exits — which unifies with anything, and is what
the test should do anyway.

Clean form: a literal inside a tuple (or array, or constructor) arm is inferred against the sibling
arm's element types, as a bare literal arm already is.

## 68. `sysl.process` has no way to express `fork` or replacing the program (`exec`)

**FIXED in sysl 0.1.0-alpha.6, the first shape:** `process.exec(program, args, env, inherit_env) ->
IoError` over a `sysl_proc_exec` hook, with `fork` left out on purpose (its docstring: a kernel's own
runtime is where a fork belongs). keel.fsys answers the hook with execve (40), flushing `print`'s line
first; forktest's three execs and its failed one go through `process.exec`, and the runtime's `execve` is
gone. `rt.keel.user.fork()` stays, as the library says it should.

Milestone 15a. keel now has `fork` (39) and `execve` (40), and a sysl program can call them only
through keel's own runtime (`user.fork()`, `user.execve(path, args, env)`). `sysl.process` offers
`run`, `capture` and `start` — each makes a *new* child from a program on disk, over the
`sysl_proc_spawn` hook (finding 49) — and nothing that copies the calling process or replaces its
image:

    import sysl.process

    process.fork()
    process.exec("/bin/echo", ["hi"])

    $ sysl build -o p1 .
    error: undefined function 'sysl.process.fork'
    error: undefined function 'sysl.process.exec'

(the hooks in `sysl.process.sys` are `sysl_proc_spawn`/`_wait`/`_kill`/`_temp_path`; there is no
`sysl_proc_fork` or `sysl_proc_exec` for a target to answer). On a hosted target the library's own
spawn is fork + execvp in a C shim, so the primitives exist underneath and are not exposed.

Whether the library should have them is a design question rather than an obvious gap: `fork` hands
a program a copy of every piece of runtime state (open `Buf`s, half-written output buffers, threads
that do not come along) and is famously hard to use safely in a language runtime — Rust's standard
library has no fork (`CommandExt::exec` replaces the image, on Unix only), and Go offers only
`syscall.ForkExec`, its runtime's threads not surviving a bare fork. `exec` alone (replace the image, keep the pid and the
descriptors) has none of fork's hazards and is what a shell's `exec` builtin, a login program and a
wrapper that sets up and then becomes its target need.

Stopgap (used): `rt.keel.user.fork()` and `execve(path, args, env: Option[[]const string])`, ~45
lines beside `spawn`, with a six-argument `svc` wrapper.

Shapes to choose between: `exec(program, args, env) -> IoError` (answers only on failure) over a
`sysl_proc_exec` hook, with `fork` left out; or both, `fork` documented as for programs that own
their whole runtime; or neither, with a target's own runtime the place for them, as now.

## Milestone 15b: signals and job control

## 69. The standard library has no signal surface, and `sysl.process` cannot put a child in a process group or give it the terminal

**FIXED in sysl 0.1.0-alpha.6:** `sysl.signal` (signals as counted flags: `watch`/`take`, `ignore`,
`restore_default`, `send`, `raise`) over `sysl.signal.sys`'s five hooks, and `sysl.process` gained
`Group` (`Inherit`, `New`, `Join`) and `foreground` on every start, `process_group`,
`foreground_group` and `set_foreground_group`, over `sysl_proc_getpgrp`/`_tcgetpgrp`/`_tcsetpgrp` and
`sysl_proc_spawn`'s new `pgid` and `foreground`. keel.fsys answers all of them (signal.sysl;
`sysl_proc_spawn` maps them onto SPAWN_SETPGROUP/SPAWN_FOREGROUND), and `watch`'s SA_RESTART needed a
kernel change: `sigaction` takes a sixth argument, `flags`, and a handled signal whose action has
SA_RESTART returns the process to the `svc` of the call it interrupted. `stdsig` checks all of it from
EL0. The shell's foreground jobs now run through `sysl.process` (`Group.New`/`Join`, `foreground`,
`set_foreground_group`, `process_group`), it ignores SIGINT with `signal.ignore`, `kill %n` and `/bin/kill`
use `signal.send`. What remains on keel's own calls is findings 70 and 71.

Milestone 15b. keel now has POSIX-shaped signals (41 sigaction, 42 sigprocmask, 43 sigreturn, 44
kill), process groups (45 setpgid, 46 getpgid) and a console foreground group (47 tcsetpgrp, 48
tcgetpgrp). A sysl program can reach none of it through the standard library. `sysl.process` can
send a signal to a `Child` it started (`Child.kill`, over the `sysl_proc_kill` hook, which keel.fsys
now answers with SYS_KILL) and report `Signalled(n)` from `wait`; that is the whole surface. There is
no way to install a handler, ignore a signal, block one, or start a child in a group of its own:

    import sysl.process

    process.on_signal(2, (n) -> print(n))
    val c = process.start("/bin/sleep", ["1"], group = process.NewGroup)

    $ sysl build -o p main.sysl
    error: undefined function 'sysl.process.on_signal'
    error: function 'sysl.process.start' declares no parameter named 'group' — it takes 'program',
    'args', 'dir', 'env', 'stderr', 'timeout' and 'inherit_env'

(`grep -rl sigaction` over the library finds only `sysl/posix/tty/mode.sysl`, whose comments explain
why it installs no handler, and a C file.) The second half cost the shell its use of `sysl.process`:
a job needs its own process group and must be the console's foreground group from its first
instruction, or a Ctrl-C typed as it starts goes to the shell — so every command, the single ones
included, now goes through keel's raw spawn with `SPAWN_SETPGROUP | SPAWN_FOREGROUND`, and the
milestone-13 `env > f` line no longer exercises `sysl.process` at all.

Whether the library should have either is partly design. A handler is the hard half: it runs between
two instructions of whatever the program was doing, so almost nothing a sysl body ordinarily does is
safe inside one — it may not allocate, release a counted reference that might reach zero, or print
through a buffered writer — and `sysl/posix/tty/mode.sysl` already records a hang from exactly that.
Rust's standard library has no handler API either (the `signal-hook` crate does, by a self-pipe and
an atomic flag); Go's `os/signal` delivers to a channel rather than running user code in the handler.
Process groups and the terminal are the easy half: posix_spawn has `POSIX_SPAWN_SETPGROUP`, Rust has
`CommandExt::process_group`, Go `SysProcAttr.Setpgid`/`Foreground`.

Stopgap (used): `rt.keel.user` — `sigaction(sig, handler, mask)`, `sigprocmask`, `kill`, `setpgid`,
`getpgid`, `tcsetpgrp`, `tcgetpgrp`, `nanosleep`, `procs`, `poll` (a WNOHANG wait), and `spawn(…,
group, foreground)`, ~70 lines; the restorer is a four-line top-of-file `asm` block in the runtime
(`keel_sigreturn_trampoline`), its address taken through an `extern` variable as keel.trap takes its
vector table's. A handler is a plain top-level function `(sig: u64)`, its address `u64(usize(&f))` —
the kernel calls it with the signal in x0, which a scalar parameter receives.

Shapes to choose between: a flag-setting surface only (`on_signal(sig) -> &Atomic[bool]`, or a
`Stream` of signal numbers fed by a self-pipe), with the raw handler left to targets' runtimes; a
`group`/`foreground` pair on `start` and `run` over a `sysl_proc_spawn` that takes them; or neither,
with job control the business of a target's own runtime, as now.

## Moving onto alpha.6: the shell on `sysl.process`

## 70. `sysl.process` has no wait that does not block, so a shell cannot hold a background job as a `Spawned`

**FIXED in sysl 0.1.0-alpha.7:** `Spawned.try_wait()` and `Child.try_wait()` (`None` while the child
runs; the answer remembered, so `wait` after it answers at once) over a `sysl_proc_poll` hook, which
keel.fsys answers with `wait4(pid, …, WNOHANG)`. The shell lays every job out once (`start_job`): a
background job keeps its `&Spawned` stages and `reap_jobs` asks them with `try_wait` before each
prompt; `fg` waits for them. `run_background`'s second layout on keel's calls is gone, and so is the
shell's use of `user.poll`/`user.wait`/`user.spawn`. The boot test's `true | false &` is reported
`[1] exit status 1 true | false`. Left open then: `Spawned` had no accessor for its pid, so `cmd &`
printed the job's process group (`group()`) — the first stage's pid, not the last one's as a POSIX
shell does.

**FIXED in sysl 0.1.0-alpha.8:** `Spawned.pid()` and `Child.pid()`. `cmd &` prints the last stage's
`pid()` and the shell keeps it for `$!`, which it now expands; `group()` stays the number `kill %n`,
`fg` and `set_foreground_group` act on. The boot test's `sleep 1 | sleep 2 &` prints a number one
more than its group's, `echo $!` prints the same number, and `ps` lists it as the `sleep` whose
group is the printed number's predecessor.

The shell's `cmd &`, `jobs` and the `[n] done …` report before each prompt need to ask whether a stage
has ended without waiting for it — POSIX's `waitpid(pid, WNOHANG)`, Rust's `Child::try_wait`. `Spawned`
has `wait` (`@blocks`) and `kill`, and the hook has no non-blocking mode (`sysl_proc_wait`'s `timeout_ms`
bounds the *child's life*: a deadline already past stops a running child rather than reporting it):

    import sysl.process

    main()
        val job = process.spawn("sleep", ["100"], group = process.Group.New).unwrap()
        print((*job).try_wait())

    $ sysl build -o p main.sysl
    error: type 'sysl.process.Spawned' has no method 'try_wait'

(Written `job.try_wait()`, the refusal misleads: *"a method call reaches through one level of
indirection and &sysl.process.Spawned has more, so the rest is written: '(*x).try_wait(…)'"* — for a
method that does not exist at any level.)

Nor can a program reap the child some other way and keep the `Spawned`: dropping one that was never
waited for stops and reaps the child by its pid, which by then may be another process's.

Stopgap (kept, named): a background job runs through keel's own calls — `rt.keel.user.pipe`/`open`/
`spawn(…, group)`, reaped by `user.poll` (WNOHANG) with `user.nanosleep` for the half-second grace after
`kill %n`, and `fg %n` waits for it with `user.wait`. The shell lays a job out twice (`run_foreground` on
`sysl.process`, `run_background` on keel's calls), ~50 lines that go once this exists.

Clean form: `Spawned.try_wait(*self) -> Result[Option[Status], IoError]` — `None` while the child runs,
the `Status` (remembered, as `wait`'s is) once it has ended — over a `sysl_proc_wait` that can be asked
not to block (a `how` flag, or `timeout_ms` of a value that means "now, without stopping it").

## 71. `sysl.process` can put a child in a process group, but cannot make the calling program a group's leader

**FIXED in sysl 0.1.0-alpha.7, both shapes:** `set_process_group(pgid: int = 0)` over `sysl_proc_setpgid`
and `new_session()` over `sysl_proc_setsid`. keel.fsys answers them with `setpgid(0, pgid)` (154) and
`setsid` (157), which keel gained for it, with `getsid` (156): `Process.sid`, inherited by spawn and
fork, a kernel-started process leading its own; a group never spans two sessions (`setpgid`,
`spawn`'s group and `TIOCSPGRP` are bounded to the caller's), a session's leader stays in its group,
and a caller whose pid numbers a group is refused a session. The shell's `user.setpgid(0, 0)` is
`process.set_process_group()`, and `user.setpgid` is gone. `stdsig: session ok` checks both from EL0.

A job-control shell starts by putting itself in a group of its own and taking the terminal, so that a
Ctrl-C at its prompt does not reach whatever started it (on keel, init and login). alpha.6 gives the
second half — `set_foreground_group(process_group())` — but the first has no call:

    import sysl.process

    process.set_process_group(0)

    $ sysl build -o p main.sysl
    error: undefined function 'sysl.process.set_process_group'

(`grep -rln setpgid` over the alpha.6 library finds only `process/hosted/__posix__/spawn.c`.)

Stopgap (kept, named): `user.setpgid(0, 0)`, one line at the shell's start.

Clean form: `set_process_group(pgid: int = 0)` (POSIX `setpgid(0, pgid)`: zero, a new group numbered by
this program's pid) over a `sysl_proc_setpgid` hook, beside `process_group`; or the session-level
`new_session()` (`setsid`), which is what a login program does for the shell it starts.

## 72. An imported enum variant loses to another file's private constant of the same name (bug, minor)

**FIXED in sysl 0.1.0-alpha.7:** the reduction below builds, and the spawn and exec hooks' `PATH`
search writes `i64(ENOENT)` again, the import of keel.abi's variant beside net.sysl's `private const
ENOENT`.

keel.fsys's fsys.sysl imports `ENOENT` (a variant of keel.abi's `enum Errno: i64`); its net.sysl, in the
same module, declares `private const ENOENT: int = 2`. In fsys.sysl, `i64(ENOENT)` resolves to net.sysl's
constant and is refused as private. Reduced (module `m` in two files, `n` a module beside it):

    // n/n.sysl
    module n
    enum Errno: i64
        EPERM = 1
        LIMIT = 7

    // m/a.sysl
    module m
    private const LIMIT: int = 2
    first() -> int = LIMIT

    // m/b.sysl
    module m
    import n.LIMIT
    second() -> int = int(i64(LIMIT))

    $ sysl build -o p .
    error: 'm.LIMIT' is private to '…/m/a.sysl', the file that declares it
     --> m/b.sysl:5:27

With `n`'s `LIMIT` an ordinary `const` instead of a variant, the same program builds and the import wins
(prints 9). A name a file cannot reach should not be a candidate there — the rule 0.0.150 applied to a
`private` type hiding a variant — and the file's own import should be what the name means.

Stopgap (used): `i64(Errno.ENOENT)`, qualified, in the spawn and exec hooks' `PATH` search.

Clean form: in a file that imports a name, another file's `private` declaration of that name is not a
candidate, whatever kind of thing the import names.

## Milestone 16: threads in a process

## 73. `sysl.posix.threads` has no hook layer, so a program for a target with system calls and no C library cannot start a thread

**FIXED in sysl 0.1.0-alpha.10, and adopted**: `keel.fsys` (`user/fsys/keel/fsys/threads.sysl`) answers
`sysl_thread_spawn/join/self/yield` and `sysl_futex_wait/wake` over clone, gettid, sched_yield and futex;
`user/rt` places the first thread's TLS block; `user/threads` runs `sysl.threads` Mutex, Condvar, Channel and
thread-locals on four cores in the boot test (controls `FUTEX_WAKES`, `PLACE_FIRST_TLS`).

Milestone 16 gives keel `clone` with musl's thread flags, `futex`, TLS and `exit`/`exit_group` by
Linux's numbers. A keel program written in sysl would reach them through the standard library's
threads, as it reaches files through `sysl.fs` and processes through `sysl.process`. It cannot: the
one threads module, `sysl.posix.threads` (`library/sysl/posix/threads/threads.sysl`), is `@requires(posix)`
and names pthreads by symbol —

    private[sysl] extern "pthread_create" c_pthread_create(...)
    private[sysl] extern "pthread_join" c_pthread_join(t: usize, result: **u8) -> int
    private[sysl] extern "pthread_self" c_pthread_self() -> usize
    private[sysl] extern "sched_yield" c_sched_yield() -> int

and `mutex.sysl`/`channel.sysl` beside it do the same for `pthread_mutex_*`/`pthread_cond_*`. There is
no `sysl.thread.sys` (or `sysl.posix.threads.sys`) module of `extern` hooks that "no module here
defines", the shape `sysl.fs.sys`'s header describes ("a program for a target with system calls and no
C library: the program, with an `@export` per hook"). So keel.fsys, which answers `sysl.fs`, `sysl.io`,
`sysl.process`, `sysl.signal`, `sysl.net` and `sysl.env`, has nothing to answer for threads:

    import sysl.posix.threads

    spawn[Counter](&work, &counter)      // in a user/<prog> built --target aarch64-freestanding

reaches `pthread_create` itself, which only a program impersonating libc could define (FINDINGS 65's
shape again). Not written: milestone 16 proves the calls with a raw-svc C program (`linux/threads.c`),
and the C library half (pthreads) is cstd's.

Clean form: a hook layer in the house style that `sysl.posix.threads` (or a `sysl.thread` above it)
is written over — `sysl_thread_spawn(entry, arg, stack, stack_len, *tid) -> int`,
`sysl_thread_join(tid) -> int`, `sysl_thread_self() -> u64`, `sysl_thread_yield() -> int`, and the
futex pair `sysl_futex_wait(*u32, expected, timeout_ns) -> int` / `sysl_futex_wake(*u32, n) -> int`
that a `Mutex`/`Condvar` written in sysl needs — answered by pthreads on a hosted target and by an
`@export` over `clone`/`futex` on a freestanding one. Its stack and TLS have to be the program's to
give (a freestanding runtime owns neither allocator conventions nor a TLS layout the compiler knows),
which is the design question this finding leaves open.

## 74. `sysl.time` reads a clock through a seam but has no sleep, so a freestanding program cannot wait for a time

**FIXED in sysl 0.1.0-alpha.10, and adopted**: `keel.fsys`'s `time.sysl` answers `sysl_sleep_us` over
nanosleep; `sleep` and `stdsig` use `sysl.time.sleep` (control `SLEEP_WAITS`).

Milestone 17 gives keel `clock_gettime`, `nanosleep` and `clock_nanosleep` by Linux's numbers, and
keel.fsys now answers `sysl.time`'s two seams (`sysl_wall_us`, `sysl_monotonic_us`; `user/fsys/keel/fsys/time.sysl`),
so `sysl.time.now()` and `monotonic()` work from EL0 (`stdsig: time ok`). Sleeping does not: the only
sleep in the library is `sysl.posix.time.sleep`, `@requires(posix)` over a C file
(`posix/time/__posix__/sleep.c`, `sysl_posix_time_nanosleep`):

    import rt.keel.user
    import sysl.time
    import sysl.posix.time.sleep

    sleep(time.millis(100))     // a user/<prog> built --target aarch64-freestanding

is not refused where it is written: the module's `@requires(posix)` lets it through analysis on a
freestanding target, and the build fails at the link instead —

    sysl: error: clang failed (exit 1):
    ld.lld: error: undefined symbol: sysl_posix_time_nanosleep

— a private C helper of the posix module, not a seam (answering it from keel.fsys would be
impersonating that module's C file, FINDINGS 65's shape). That `@requires(posix)` is not checked
against the target before the link looks like a bug in its own right: the refusal names a symbol no
line of the program contains. And `sysl.time` itself declares no sleep seam beside its two clock seams. `clock.sysl`'s header names exactly the board case this misses ("a board with only a
tick | the board's own package, over its timer") — the board can be read but not waited on.

What was written instead: `stdsig`'s `clocks()` sleeps with keel's own `user.nanosleep` (rt's raw
call) between two `sysl.time.monotonic()` readings. Clean form: a third seam in `sysl.time` —
`sysl_sleep_us(long) -> long` (the time left, for an interrupted sleep) — with `sleep(d: Duration)` over
it, answered by `nanosleep` on a host and by keel.fsys (or a board package) on a freestanding target.

## 75. No terminal-mode surface reaches a freestanding program, so turning echo off for a password is a raw `ioctl`

**FIXED in sysl 0.1.0-alpha.10, and adopted**: `keel.fsys`'s `tty.sysl` answers `sysl_tty_get/set` over the
TCGETS/TCSETS ioctls; `login` and `su` read passwords through `sysl.tty.hidden()`, and rt's own pair is gone.

keel's console now has Linux's termios (TCGETS/TCSETS, ECHO, ICANON, VMIN/VTIME, ISIG). `login` and `su`
read passwords and must turn echo off. The library's terminal-mode code is `sysl.posix.tty`
(`mode.sysl`): `@requires(posix)`, and its raw/cooked switch is two C functions in `__posix__/termios.c`
(`sysl_tty_raw`, `sysl_tty_cooked`) — not a seam, and with no "echo off, line mode on" state between
them, which a password prompt is:

    import sysl.posix.tty

    val _ = tty.raw()       // freestanding: past analysis, then at the link
    // ld.lld: error: undefined symbol: sysl_tty_raw / sysl_tty_cooked / atexit / isatty

and raw is the wrong mode for a password anyway (it also ends line editing). `sysl.term` and `sysl.term.edit` are written over `sysl.io` readers and know nothing of modes. So what
was written: rt's `tcgetattr`/`tcsetattr` (the `ioctl` by number) and `hidden(fd)`/`shown(h)` around the
password's `getline` (`user/rt/keel/user/user.sysl`), the newline `getpass` writes included. Clean form:
a `sysl.term` mode seam in the hook style — `sysl_term_get(fd, *Mode) -> int` / `sysl_term_set(fd,
*Mode) -> int` over a small struct of the portable bits (echo, canonical, signals, min/time) — with
`read_hidden(prompt) -> Option[string]` above it, answered by `tcgetattr`/`tcsetattr` on a host and by
keel.fsys here.

## 76. The `posix` capability means both "POSIX semantics" and "a C POSIX library", so keel can declare neither honestly

**FIXED in sysl 0.1.0-alpha.10:** libc is split from posix; `sysl.posix.*` needs posix and libc and is
refused on a non-POSIX target anyway. The 33 `posix = false` lines are gone from keel's manifests.

A freestanding manifest provides every capability it does not mention, so a keel program that imports
a C-calling `sysl.posix.*` module (`sysl.posix.time.sleep`, FINDINGS 74) gets past analysis and fails
at the link. `capabilities { posix = false }` in the target block turns that into a compile-time
refusal — but 8 of keel's 41 manifests cannot take it (`sh`, `env`, `id`, `login`, `su`, `whoami`,
`stdsig`, `forktest`):

    error: a 'sysl.process.Spawned' can die here, and its destructor reaches 'sysl.process', which
    requires 'posix', and 'aarch64-freestanding' does not provide it
    error: this reaches 'sysl.env.vars', which needs 'posix', and 'aarch64-freestanding' does not
    provide it                                                        (user/sh/main.sysl:596)

though `sysl.process`'s own header says it is for exactly this case ("a program answers itself, with an
`@export` per hook, on a target with no C library: a kernel with its own process calls") and keel.fsys
answers every hook. keel *is* POSIX in the sense `sysl.process` needs; what it lacks is a C library. One
capability names both, so the program must either understate (`posix = false`, refusing modules it
supports) or overstate (posix provided, admitting modules that call C). Clean form: the `sysl.posix.*`
bindings that call C require `libc` (off by default on freestanding), the hook-backed modules require
`posix` alone; keel then declares nothing and `sysl.posix.time` is refused for want of libc. keel dev
70faf3c carries `posix = false` on the 33 manifests that can take it.

## KFS: keel's new filesystem

## 77. A `match` arm of `Err(…)` does not take `Result`'s other type argument from a sibling `Ok(…)` arm (bug)

**FIXED in sysl 0.1.0-alpha.10:** the `Err` arm takes `Result`'s other type argument from the sibling
`Ok` arm. The `val next = r match` in `kfs/keel/kfs/extent_tests.sysl` is written without an
annotation now.

KFS stage 3's allocator answered a `Result` from a `match` whose arms each name one half of it. The
shortest input (sysl 0.1.0-alpha.9):

    enum E
        Bad

    pick(n: int) -> Result[int, E]
        val r = n match
            0 -> Err(E.Bad)
            _ -> Ok(n)
        r

    error: cannot infer the type argument 'T' of 'Err' here — annotate the expected type
     --> main.sysl:6:14

The reference says a `match` takes a type from its sibling arm (`reference/compact.md`, the integer
literal paragraph: "a `match` or an `if` takes it from the sibling arm"), and FINDINGS 67 was the same
rule failing for a tuple of literals. Here the `Ok(n)` arm fixes `T = int` and the `Err` arm fixes `E`;
together they determine `Result[int, E]`, as they would if written in the other order or annotated.
The workaround, which KFS used, is to restructure (or annotate `val r: Result[int, E]`).

## 78. `sysl build-lib` emits a capturing closure inside a generic function without its environment type (bug)

**FIXED in sysl 0.1.0-alpha.10:** `sysl build-lib kfs --target aarch64-freestanding` builds, and the
probe below builds. The workaround-free source needs alpha.10 for the freestanding build.

KFS stage 6 changes an inode in place through `change_inode(fs, h, ino, edit: &Fn(*Inode) -> unit)`,
every caller handing it a closure that captures the new values (`(n) -> set_atime(n, now)`), and every
caller is generic over the device and the platform, as all of KFS is. `sysl test kfs` compiles, links
and runs it; `sysl build-lib kfs` (host or `--target aarch64-freestanding`, the stage gate's check)
fails in clang. The shortest input (sysl 0.1.0-alpha.9), one file of a package:

    module probe

    apply(f: &Fn(u64) -> u64) -> u64 = f(1)

    add[T](x: T, v: u64) -> u64 = apply((n) -> n + v)

    $ sysl build-lib .
    sysl: error: clang failed (exit 1):
    …/sysl-std-KiT2oH/sysl.code.o.ll:2568:33: error: load operand must be a pointer to a first class type
     2568 |   %t3 = load %struct.$closure4, ptr %t2

The emitted `$closure4.call` loads its environment as `%struct.$closure4`, a type the module never
defines. What decides it, each probed:

| | `build-lib` |
|---|---|
| the closure captures `v`, inside generic `add[T]` | **fails** |
| the same, with a non-generic caller in the library instantiating `add[u32]` | **fails** |
| a closure capturing nothing, inside a generic function | checks |
| a capturing closure inside a non-generic function | checks |
| `sysl build` of a program with the failing function, called or not | builds and runs (`5`) |
| `sysl test` of the package | passes |

So the program path lowers the closure only per instantiation, with its environment, and `build-lib`
lowers the generic body's closure once, uninstantiated, without one. Nothing in the reference limits
where a capturing closure may appear (`reference/functions.md`'s closures; generics are an ordinary
context for one), and the code is accepted by every analysis pass: this is codegen. The workaround
would be to give up the closure for a begin/end pair that hands back a `*Inode` and re-seals after — a
shape that lets a caller forget the seal, chosen only because a check command crashes.

## 79. A read of a shared table's record retains its counted fields, and nothing in the source shows where (gap)

KFS stage 11 runs the package on four cores under section 19's locks: each buffer under its own
`buffer.lock`, the cache's index under `cache.lock`, the journal's lists under `journal.lock`. The
filesystem is one `Fs` reached through a `*Fs` (a `&sync Fs` is refused, rightly: it holds `Buf`s), so
the compiler checks nothing about it — and the four-thread test died in the heap allocator
(`keel: trap translation fault level 0 … elr=keel.heap$keel_alloc far=0xb0ffff0000401b02`, a free list
written through a corrupted pointer). The cause was count traffic on objects every core shares, from
expressions that read nothing counted. Shortest input (`sysl emit-llvm -O2 --target aarch64-freestanding`,
prerelease dd0abec8):

    struct Item
        block: u64
        data: Buf[u8]

    struct Holder
        items: Buf[Item]

    probe_index(h: *Holder, i: usize) -> u64 = h.items[i].block

emits `@sysl.buf$Buf.index.probe$Item(...)`, which answers a COPY of the element (`arc.copy.probe$Item`:
the `data` core's count incremented), then `arc.dispose.probe$Item` — a plain `load; add; store` pair on
a count other cores touch under other locks. Every form found, each confirmed in the IR:

| expression | count traffic |
|---|---|
| `table[i].field` on a `Buf` of structs | the element's every counted field, retained and released |
| `b.view()` | the `Buf`'s core and its storage, the one count all readers share |
| `self.helper()` where `helper(self)` and the caller is `*self` | **the whole struct copied**: `Fs.cached(self)` called from `Fs.buffer(*self)` retained every `Buf` in the filesystem, on every lookup |
| `f(s.field)` where the parameter is a struct taken by value | its counted fields (`pending_copy(fs.j.committing, …)` racing the commit thread's own copy) |
| `val x = fs.j.running` under a lock | released at the end of the function — after the unlock |

None is visible in the source, and none is wrong single-threaded. What the language says: a `&sync`
crossing requires atomic counts (reference/memory.md), `@guards(field)` lets a `Mutex[T]` cross whatever
it holds, and `*T` is the raw tier the check looks through. There is no spelling for a table whose
**records** are each guarded by a lock of their own — the shape a buffer cache, an inode table and a
page cache all have — so the code is outside every check, and its correctness depends on knowing which
reads emit retains.

Workaround (used, kfs/keel/kfs/table.sysl and the journal): records in chunks reached by address
(`Table.at(i) -> *T`), never copied; a buffer's bytes as a `*u8` (a view of a raw address has no
owner) with the owning `Buf` touched only under `cache.lock`; `*self` on `Fs.cached`; `*Txn` and `*Buf`
parameters for the journal's lists; a local's `release()` before the unlock that publishes it. Each was
found by grepping `emit-llvm` for `arc.copy.kfs.keel.kfs$…` in the package's functions; after them the
only copies of `Fs`, `Txn` and the records are at mount and in the commit thread's own steps, and the
test passes on four cores, its heap balance exact.

Clean form, any of: an element read through `[]` that is a place (a field load, no copy), as indexing an
array already is; a warning where a by-value `self` method is called from a `*self` one on a struct with
counted fields; or a record-level form of `@guards` — a table type whose records the compiler knows are
reached only under their own lock, so the check could cover the shape instead of being bypassed.

**Fixed in sysl 0.1.0-alpha.12.** A subscript on a type implementing `IndexPlace` is a place, as `Buf`'s
now is, and a read-only by-value `self` is passed by address. `Table` implements `IndexPlace`, so
`fs.buffers[i].block` is a field load and `.at` is gone. `Table` itself stays, for its records' fixed
addresses while it grows, not for copying. Three forms stay because they are the language working as
designed: a struct parameter taken by value is a copy (hence `*Txn`); `view()` retains the storage
(hence the raw `*u8` bytes); and a local is released at the end of its scope (hence `data.release()`
under the cache lock). alpha.12's `Guarded[L, T]` was not adopted, because no KFS record is owned by a
single lock: an in-memory inode's fields are split between `icache.lock`, `orphans.lock` and its
`inode.lock`, and most of section 19's locks guard data that lives in buffers. kfs/SPEC.md section 19,
"Locks are named, not wrapped around records".

## Moving onto sysl 0.11

## 80. A write through a `&sync` is refused unless the field is atomic or a promise is made, and no promise names the lock a kernel actually holds (gap)

sysl 0.11 makes a field reached through a `&sync T` read-only (reference/memory.md, "A field reached
through a `&sync T` is read-only"): an assignment, a compound assignment or a `*self` member is refused
unless the field is an `Atomic`, a `@guards` names it, or the type is `@unchecked(Share)`. On moving
keel from alpha.13 the rule refused 31 writes in six types. Shortest input (`sysl run`, 0.11.10):

    import sysl.sync.SpinLock

    struct Owner
        lock: SpinLock

    struct Members
        live: u64                   // written only holding the owner's lock

    bump(o: &sync Owner, m: &sync Members)
        o.lock.lock()
        m.live += 1
        o.lock.unlock()

```
this '+=' writes a field reached through a '&sync Members', which is read-only: every thread holding the reference may reach it at once, and a plain write would race theirs. Make the field an 'Atomic', name it in a '@guards' so a write holds the lock, or write '@unchecked(Share)' above 'Members' where its writes are synchronised another way
```

The rule is right, and it found a real race: `keel.proc.start_with` wrote the new process's `name`
after `start_image` had made its first thread runnable, while `procs` could be reading it. What keel
writes through a `&sync` falls into four shapes, and only the last is expressible with a check:

| shape | keel's types | what sysl offers |
|---|---|---|
| fields guarded by a lock in **another** object | `sched.Threads` and each thread's `Thread.user`, under `Process.sig.lock` | a promise only |
| a lock held across a sleep, condition-variable style (`WaitQueue.sleep(&guard)`) | `sched.Signals`, `selftest.Ring` | a promise only: `Guarded.with` cannot let the lock go to sleep |
| writes ordered by an atomic handoff, not a lock | `selftest.Turns.trace` (each turn's slot, published by `turn`'s release store) | a promise only |
| written once, before the value is shared | `sched.Env`, `Process.name` | built before sharing: checked |

`@guards` would not have checked the first three either. It does not check that a member holds any
lock: this compiles and prints 1 —

    @guards(n)
    struct Cell
        lock: SpinLock
        private n: u64

        bump(*self)
            self.n += 1             // no lock taken

        get(self) -> u64 = self.n

    val c: &sync Cell = Cell(SpinLock(0), 0)
    c.bump()
    print(c.get())

— so `@guards(field)` is a promise about the members, scoped to private fields, as `@unchecked(Share)`
is a promise about the type. The diagnostic's "name it in a '@guards' so a write holds the lock" says
more than the attribute does.

Used: `@unchecked(Share)` on `Threads`, `Signals`, `Ring` and `Turns`, each with a comment saying which
lock or handoff orders its writes. `Env` is filled before it is shared, `copied_signals` copies the
parent's actions under its lock into a new value, and the name is a parameter of `start_image`, set
before the first thread can run. The promises are blanket: a write added later to any of the four types
without its lock compiles.

Clean form, any of: a `@guards` that names the lock — `@guards(live, by = owner.lock)` or a lock
parameter a member must be handed already held, as a `held: &Locked[L]` token the lock's `lock()`
answers; a `Guarded`-style `with` whose closure may sleep on a wait queue that releases and retakes the
guard; and, for the diagnostic, wording that does not promise a check the attribute does not make.

## 81. Nothing in sysl reports or bounds a function's stack frame, so a kernel learns its stack depth from a crash (gap)

On sysl 0.11.10 keel's `-O0` gate failed about one boot in five, during KFS's multi-core self-test:
`keel: trap translation fault level 3 esr=0x96000047 elr=... (keel_vectors) far=0xffff004000028000`, the
lowest byte of a kernel stack's guard. Painting every stack at allocation and scanning for the lowest
write at `free_stack` measured the deepest KFS worker:

| build | deepest worker, of a 16 KiB stack |
|---|---|
| alpha.13, kfs 0.1.0, `-O0` | 14,928 bytes |
| 0.11.10, kfs 0.1.1, `-O0` | 16,384 bytes: all of it, every run |
| 0.11.10, kfs 0.1.1, default | about 4,500 bytes |

A timer interrupt taken at the worker's deepest point pushed its 272-byte trap frame into the guard. The
path is KFS's write path (`write_root`, `declare_access`, the lock-order `take`/`give`), and the largest
frames in the `-O0` kernel are KFS's: `mount` 25,184 bytes, the generated `Corruption.debug` 5,312 and
`FsError.debug` 4,560 (new in 0.11), `settle` 4,272, `finish` 4,192, `chunk_in` 3,696. Nothing said so
before the crash. Shortest input (0.11.12, `sysl build -O0`):

    deep(n: usize) -> u8
        var block: [65536]u8 = [0; 65536]
        block[n % 65536] = u8(n)
        block[(n * 7) % 65536]

    main()
        print(deep(3))

It builds without a word, and `deep`'s prologue reserves 65,600 bytes. `sysl build --help` has no option
for a frame limit or a stack report, and no reference page names one (`grep -ri` for frame size, stack
usage and stack budget over `docs/content/reference` finds nothing). keel already sizes thread stacks and
cannot ask the compiler what they hold.

What the mainstream does:
- **Linux:** treats a frame over 2 KiB on 64-bit as a build error (`-Wframe-larger-than`, `CONFIG_FRAME_WARN`)
  and ranks frames with `make checkstack`. It reports each task's peak use and has a stack tracer, both at run
  time, and runs interrupts on per-CPU stacks. It does not build at `-O0`.
- **Windows:** `/analyze` warns at large frames (C6262), and a driver can ask how much stack is left.
- **Safety-critical systems** (GNATstack for Ada/SPARK) compute a whole-program worst-case bound, with indirect
  calls and recursion annotated.

Used: kernel stacks raised to 24 KiB with an 8 KiB guard; the measurement code was thrown away.

Clean form, in two parts:
- **(a) The mainstream minimum,** cheap because LLVM has both:
  - a per-function frame limit that fails the build, as LLVM's `warn-stack-size` attribute does for clang's
    `-Wframe-larger-than`, settable per package and per function, so a kernel can hold every function to
    2 KiB and exempt `kmain`;
  - a per-function stack report, as `-fstack-usage` produces.
- **(b) Optionally,** a whole-program bound checked through the call graph as `@no_alloc` already is, such as
  `@stack(8192)` on `keel_trap`. Indirect calls would have to be annotated: KFS calls every operation through
  a closure (`keel.kfs.op`).

## 82. An allocation cannot fail: a null from the allocator traps, so a kernel cannot answer ENOMEM from any path that allocates (gap)

keel's heap (`keel_alloc`, behind sysl's `allocator` block) has one answer when RAM runs out:
`panic("keel: out of memory: the kernel heap asked for more frames than are free")`, which powers the
machine off (`heap.sysl:16-17`, `:168-170`). The heap could return null instead, but nothing above it
could act on that. reference/memory.md: "A box is made from what the allocator answers, and a null
answer **traps** before anything is stored, exactly as a failed array allocation does." The library has
no fallible form: there is no `try_push`, `try_reserve` or fallible box constructor anywhere under
`library/`. Shortest input (0.11.12, `sysl run`):

    import sysl.buf.{Buf, buf}

    main()
        var b: Buf[u64] = buf()
        b.reserve(usize(1) << 61)
        print("reserved", b.len())

It exits with status 133 (SIGTRAP), printing nothing; nothing the program writes can catch it.

Every system call that builds a `Buf` or a box is therefore one exhausted heap away from powering off
the machine. That covers:
- `spawn` and `execve` packing arguments and the environment (`proc/family.sysl`);
- `fork` copying (`proc/fork.sysl`);
- path and directory handling in the filesystem calls;
- every TCP connection's state.

A user process can drive all of these. Linux answers -ENOMEM from almost every allocation site
(`kmalloc` returns NULL, and callers unwind), and starts its OOM killer only when reclaim fails. Rust for
Linux built `try_push`, `try_with_capacity` and `Box::try_new` (since moved into the `alloc` crate as
`try_reserve` and friends) because `alloc`'s infallible default was unacceptable in a kernel. For keel
this is the step after demand paging and reclaim: reclaim needs somewhere to fall back to that is not a
panic.

Used: nothing yet. Every allocation in the kernel is a panic on failure, and the boot test never runs
the heap dry.

Clean form, any of:
- fallible twins on the containers and boxes, answering `Result[_, AllocError]`: `Buf.try_push`,
  `try_reserve`, `try_buf_with_capacity`, and a fallible box constructor;
- a module- or package-level setting under which an allocation that may fail must be written in its
  fallible form, so a kernel's call paths can be checked not to reach the trapping one, as `@no_alloc`
  is checked through every call today;
- an allocator hook that is allowed to answer null, with the trap kept only where the program chose the
  infallible form.

## 83. A `volatile` device read can be compiled to a writeback load, which HVF cannot emulate: keel stops under HVF at the default level on 0.13.4 (gap)

On sysl 0.13.4 (`/opt/homebrew/bin/sysl`), keel builds, and boots and passes under TCG and under HVF at
`-O0`, but under HVF at the default level QEMU dies before the first timer tick:

    keel: trap brk esr=0x00000000f200004b elr=0xffff00004020d87c far=0x0000000000000000
    Assertion failed: (isv), function hvf_handle_exception, file hvf.c, line 2447.

`keel.gic.redist_base` (`gic/gic.sysl:85-93`), inlined into `kmain` through `gic.init`, reads
`GICR_TYPER`, a `typer: volatile u64` field, and the read comes out as a **post-indexed** load:

    ffff00004020d898:  ldr  x10, [x8], #-0x8      // x8 = 0xffff0000_080a0008, GICR_TYPER

The `#-0x8` writeback is LLVM's load/store optimiser folding the later `sub x8, x8, #8` (back to the
frame's base, for `GICR_WAKER` at 0x14) into the load. A writeback load or store, like a load or store
pair, reports a data abort with ESR's ISV bit clear. A hypervisor emulates an MMIO access from the
syndrome, so with no syndrome it cannot. HVF asserts, and KVM refuses such an access. Linux avoids
this by writing every `readl`/`writel` as inline asm (`arch/arm64/include/asm/io.h`) with a plain
`ldr`/`str` and no writeback.

reference/memory.md says `volatile` "promises the one load or the one store the source wrote and nothing
else", and reference/attributes.md says it makes every access "exactly the declared type's width". A
writeback load is still one load of that width, so the compiler keeps both promises. Neither page
promises which addressing form the access takes, and nothing in the language can ask for a form a
hypervisor can decode.

Shortest input: not reduced. A probe with the same struct, loop and wake-up sequence, built with
`sysl build-c --target aarch64-freestanding`, compiles to plain `ldr x10, [x8, #0x8]`. The fold only
appears where register allocation in the large inlined `kmain` makes the base register's decrement
foldable. The same keel source built by 0.11.10 booted under HVF, and the instruction is reproducible
from `scripts/boot-test.sh` on branch `alloc-013` (`scratch/keel.elf`).

Clean form, any of:
- `volatile` accesses never use writeback or pair addressing on AArch64 (what a C compiler targeting
  Linux gets from the `asm` accessors). It could be a rule of `volatile`, or of a target or package
  setting such as `codegen.mmio_single_access`;
- a library `sysl.mmio.read[T]`/`write[T]` guaranteed to be one plain `ldr`/`str` of the width.

Workaround available: an `asm` read for each register type, as Linux does. Not taken here (a workaround
is a stop-and-report).

## 84. A field of a `@byte_order(big)` struct read through a by-value parameter is not reversed (bug, silent)

Found moving to sysl 0.23.0; 0.22.0 does the same, at `-O0` and at the default level. A `sockaddr_in`
holding its port and address as a big-endian struct answered them backwards from its `port(self)` and
`ip(self)`, so a C program's connect to 127.0.0.1 went to 1.0.0.127. Shortest input (`sysl run`):

    @byte_order(big)
    struct Wire
        n: u16

    read(w: Wire) -> u16 = w.n

    var w = Wire(1)
    println(w.n, read(w))

prints `1 256`; the reference (`attributes.md`, `@byte_order`) promises the reversal at every read, so
`1 1`. The same field is wrong from a `(self)` method and when the struct is a field of the parameter;
it is right through `*self`, a pointer, a `val` or `var`, a call's result, an array element, a pattern's
payload, and a local the parameter's struct was copied to first. There is no diagnostic.

The ABI's `SockAddrIn` therefore still swaps its two fields itself. keel.net reads its headers only
through pointers, which are right.

## What worked in milestone 17

- **No sysl gap in the kernel half.** A poller waits on one module `WaitQueue` with an event count under
  one `IrqLock` (`sched/poll.sysl`), every source calling `poll_notify()` from whatever context it is in
  (the console's interrupt included: the `@no_alloc` chain through keel.trap accepted it unchanged).
  `enum Outcome { Found(n: u64), Signal }` and `PollWait`'s bare enum with `==` kept the loop plain.
- **The kernel `struct termios` is a 36-byte sysl struct** (`[NCCS]u8` after a `u8`), `@assert`-pinned,
  and `console_termios()` builds Linux's defaults from an array literal in a function — not a module
  `val` (FINDINGS 31), set in `console.init`.
- **A raw-mode read's four VMIN/VTIME cases** came out as one loop choosing a deadline per byte, the
  `match` on the wait's outcome carrying statements in its arms.
- The one name clash met (a `Wait.Interrupted` beside `Cooked.Interrupted` in one file) was avoided by
  renaming before compiling, so whether expected-type resolution would have picked the right one was not
  tested.

## What worked in milestone 16

- **No sysl gap in the kernel half.** The thread group is a `&sync Threads` box hung off `Process`
  (`[16]Option[&sync Thread]` for joining beside `[16]*Thread` raw members for the signal and exit
  paths, which may not take counts), the per-thread state a plain `UserSide` struct inside `Thread`,
  and a `@crossing(f)` on `spawn_user` let `clone_thread` pass a closure capturing `*Process`, a
  `UserRegs` and a `u64` with no complaint. `Option[&sync Thread]` slots are moved out under an
  `IrqLock` and joined after it is let go with ordinary code.
- **Module storage arrays of `WaitQueue` and `*Thread` with no initializer** (`futex.sysl`'s buckets)
  are zero-filled as `nap.sysl`'s single queue is.

## What worked in milestone 15b

- **The whole design fitted the existing shapes.** The signal state is a `&sync Signals` box beside
  `env` (a `Process` built by value already sits close to the 16 KiB kernel stack at -O0), holding an
  `IrqLock`, an `Atomic[u64]` pending set read lock-free on the way to EL0, and a `[32]Action` array;
  a `&sync` box took all three. `keel_returning_to_user` is an `extern` from keel.trap exactly as
  `keel_user_sync` is (FINDINGS 47), and Ctrl-C reaches keel.proc from keel.console the same way
  (`keel_console_interrupt`), both for the `@no_alloc` check and because keel.proc imports
  keel.console.
- **The signal frame is `SigFrame`, declared once in keel.abi and `@assert`-pinned in keel.proc to
  start with the trap frame's 34 words**, so pushing it is a word copy from the saved registers and
  `sigreturn` a word copy back, with SPSR cut to NZCV. One `@assert(offsetof(...))` per seam was
  enough to keep three declarations of one layout (keel.trap's `Frame`, keel.proc's `UserRegs`,
  keel.abi's `SigFrame`) in step.
- **A handler in a single-file program needs its storage `static`**: a function of the entry file
  that reads an ordinary top-level `var` is a nested function and has no address (*"'on_signal' is a
  nested function, so it has no address to take … A top-level function is what has an address"*);
  with the counters declared `static var` it captures nothing and `&on_signal` is accepted. The
  diagnostic said what to do.
- **`match` over string literals** (`"KILL" -> 9`) read the signal names in `kill` and the shell
  with no table.
- **Every control failed its test**: a pipe read that ignores signals hangs `sigtest` at its
  interrupted read; a `sigreturn` that restores x19-x30, SP, PC and flags but not x0-x18 makes the
  interrupted read answer 2 bytes (the handler's leftover x0) instead of EINTR; and with the
  foreground group never handed to a spawned job, Ctrl-C goes to the shell, which ignores it, and the
  spinner runs on until the boot times out.

## What worked in milestone 15a

- **One assembly entry serves both a new program and a forked child**: `keel_enter_user` now takes
  a whole register frame (`UserRegs`, keel.trap's `Frame` layout pinned by `@assert`s, since keel.proc
  cannot import keel.trap), so a new process enters with a frame that is all zero but ELR, SP_EL0 and
  x0, and a forked child with a copy of its parent's `svc` frame, x0 = 0. A `&sync Fn` closure
  captured the 272-byte struct by value, as the language says it may.
- **`LeafDesc.software: u4` made the copy-on-write mark a field**, not a mask: bit 55 is
  `leaf.software = 1`, and a `@packed` struct read and written through `cpu.from_word`/`to_word`.
- **Share counts beside the bitmap**: a `*u16` table placed in the frames after the bitmap, under
  the allocator's own lock, so "lower the count or free the frame" is one step; 32 more frames used.
- **Every control failed its test**, the stale-TLB one included, under HVF *and* TCG: with no
  `tlbi aside1is` after write-protecting the parent, the parent's write right after `fork` went
  through its still-cached writable translation into the frame its child shared, and the child saw
  it (`user: FAILED: the child saw the parent's writes after the fork`). Without copy-on-write the
  child's writes reached the parent; with share counts never lowered, 379 frames leaked per run.
- No change to the 16 KiB kernel stack was needed: `sys_fork` and `sys_execve` pass at -O0 with
  their copying split into functions of their own, as `sys_spawn`'s is.

## What worked in milestone 13

- **The descriptor table generalised with one enum**: `keel.sched.Holds` (`Free` first, so a zeroed
  descriptor is free; `Console`, `File`, `PipeRead`, `PipeWrite`) is a field of the `OpenFile` that
  was already there, and `match f.holds` in `descriptors.sysl` is the whole dispatch for read, write,
  close, dup2, dup and a child's copy. keel.fs only lost code (its `close`, `close_all`, `inherit`).
- **A pipe is 20 lines on milestone 4's primitives**: one `IrqLock` for the table and two
  `WaitQueue`s per pipe, zero-filled module storage needing no initializer (the trap of finding 31
  does not arise).
- **A `&sync` box refuses a `Buf` field and refuses a slice of an array inside it**, each with a
  message that says what to do instead ("Read it by index, or walk it with 'for'"); the environment
  became a boxed fixed array read by index. Both refusals are the design working.
- **A kernel stack is 16 KiB, and -O0 is what finds the edge**: the first spawn with a 1 KiB
  environment inline in `Process` overflowed into the guard page (a trap frame pushed at
  `far=0xffff004000018000`, the boot never finishing) under `KEEL_OPT=-O0` only. `llvm-objdump`'s
  `sub sp` per function measured it (`start_loaded` 4,368 bytes at -O0 against 3,104 on dev); boxing
  the environment and splitting the SpawnAttr reading into its own function brought it back.
- **Every hook argument `sysl_proc_spawn` takes is now honoured but `dir`**, so the shell's single
  commands carry their environment through `sysl.process` unchanged; `env > file` then `grep` checks
  that path, `env | grep` the raw one.
- Controls: a pipe read that waits while the pipe is empty even with no writer left — `files` hangs
  at its end-of-input check and the boot times out; `dup2` putting the copy at the lowest free
  descriptor instead of its target — `user: FAILED: dup2 did not answer its target`.

## What worked in milestone 12

- **The permission model is 30 lines** (`kernel/keel/fs/perm.sysl`): one `permits(inode, cred, want)`
  with Unix's owner-then-group-then-other choice, called from `resolve` (search on every directory a
  path walks), `open`, `create`, `unlink`/`rmdir`/`rename` (w+x on the directory), `chdir`, `truncate`,
  `access` and the loader (x, and set-user-ID). `Cred` is a two-field struct in `keel.sched` beside
  `Process`, so keel.fs needs no new import cycle.
- **The format grew without moving a field**: `uid` took the old `reserved` at 6, `gid` half of
  `reserved2` at 60, and the `@assert(offsetof(...))`s pin both; `mode` became POSIX's `st_mode`, so
  keel.fsys's `converted` lost its kind-to-type-bits step and `Meta.kind()`/`permissions()` read it
  directly.
- **`sysl.crypto.pbkdf2_hmac256` runs on keel unchanged** (freestanding, general registers only) and on
  the host in mkfs: one `keel.passwd` module hashes for both. 1,000 iterations cost no visible time
  under TCG. Its output for `alice`/`wonderland` matches Python's `hashlib.pbkdf2_hmac`.
- **`sysl.io`'s `Lines.getline()` read a line at a time across processes**: login, its shell, `su` and
  su's shell each read standard input through their own reader and none swallowed another's line,
  because keel's console answers one cooked line per `read`.
- **`sysl.fs.set_permissions` worked the moment the hook did**, and `copy_dir_all` now carries the mode
  (`cp -r` in session 1 passes through the real `chmod`).
- Controls: `CHECK_PERMISSIONS = false` in perm.sysl — alice's `cat /etc/secret` prints the secret and
  the transcript fails there; `may_change_ids` answering `true` in syscall.sysl — alice's `login` as
  root succeeds, gives her a `#` shell, and the boot never finishes.

## What worked in milestone 11

- **A value parameter made the virtqueue shareable.** `struct Avail[const N: usize]` and
  `Used[const N: usize]` (`reference/generics.md`) let the disk's 32-entry queue and the card's two
  16-entry queues use one declaration, with `@assert`ed offsets on each driver's layout; `negotiate`,
  `set_queue` and `driver_ok` moved beside them, and the disk driver lost 59 lines and still passes.
- **`@assert(alignof(Ipv4Header) == 1)` holds** with every field a `u8`, `Be16`, `Be32` or `Mac`, so
  a header may be viewed at offset 14 under `codegen.strict_align` with no fault and no `@packed`.
- **The stack is one IrqLock and one WaitQueue**: the card's interrupt acknowledges and wakes; the
  stack's thread (`spawn(netd)`, a named function into a `&sync Fn`) handles every frame where the
  device left it and replies from there; a socket's receive and `ping` sleep on the same queue with a
  deadline, woken by the timer every tick while anyone waits (keel has no timed sleep; an `Atomic`
  count keeps the timer from taking the lock otherwise).
- **Module storage needed no initializer** except the waiter count: the lock, the queue, the card's
  state, the ARP table and the socket table are zero-filled (finding 52 is why the table holds `u32`s).
- **Size**: `keel.net` is 926 lines with comments (wire 149, card 239, stack 538), the socket calls
  75, udpecho 56; the card's memory
  is 18 contiguous frames (two rings, 16+16 buffers of 2 KiB).
- **Timing**: per boot 1.7-1.8 s under HVF, 2.0-2.3 s at -O0, 3.2-3.5 s under TCG — the network adds
  about half a second: ARP and ping answer in milliseconds, and the host clients' first datagrams wait
  for keel to listen.
- Control: `SPOIL_IP_CHECKSUM = true` (every IPv4 header keel sends one too high) fails: `keel: ping gateway failed`, `keel: udp echo saw no bye; echoed 55` (keel
  received and answered every datagram; slirp dropped every answer), both host clients `FAILED`, and
  the boot does not finish (udpecho keeps receiving). The receiving side's checks are the same
  `checksum` over the received header, which the host's datagrams pass.

## What worked in milestone 10

- **Spawn, not fork, cost almost nothing new.** `spawn` is `start` with a parent: the loader, the
  argument layout and the thread were milestone 6's, and the table is a fixed array of raw pointers
  under one `IrqLock`, each entry keeping its own box alive through `Process.me: Option[&sync
  Process]` exactly as a thread does. A parent's `wait` sleeps on one `WaitQueue` that every ending
  wakes; an ending hands its children to init under the same lock. `getppid` is one field.
- **Module storage with no initializer is zero, and zero is a valid lock, queue and table.** The
  console's `IrqLock`, `WaitQueue`, `Mutex[Line]` and ring, and the process table, are declared with
  no initializer; `emit-llvm` shows no `@main` (finding 31's trap was checked for, not hit).
- **An exit status is `exit(code)`, and the compiler says so.** `main() -> int` is refused: *"'main'
  yields nothing or a 'Result[unit, E]', so it may not result in int — a program's exit status is not
  something a signature can say. 'exit(code)' is how a program chooses its own"*. `false` is
  `exit(1)`; the runtime's `exit` already ends the process with the code.
- **The shell's string handling needed nothing missing**: words collected as `Buf[u8]` and turned into
  `string`s with `from_utf8`, quotes handled byte by byte, `==` on strings, `s"/bin/$name"`. 137
  lines with its comments; 29.9 KiB of text.
- **`sysl.io.lines` over the console is the whole of the shell's input loop** once the runtime answers
  `read` (finding 48): the kernel hands out one cooked line per `read`, so the reader never holds
  bytes of the next command.
- **Size**: the kernel image is 245 KB, from 1.41 MB with every program embedded; the disk carries 22
  programs in 648 of its 1,024 blocks, most of each ELF being the 64 KiB segment alignment.
- **Timing**: per boot 1.1-1.4 s under HVF, 1.7-1.8 s at -O0, 3.4 s under TCG (the programs are read
  from the disk now, and each boot runs a shell session).
- Controls: `wait` answering code 0 for every child fails the transcript (`$ false` and no `sh:
  false: exit status 1`); a console that echoes only the newline fails it at the first command (`$ `
  then `hello`).

## What worked in milestone 9

- **The hook layer is the right seam.** Twenty-five `@export`s in a workspace member of their own
  (`user/fsys`, 227 lines with comments), each a line or two over a system call, and `copy_file`,
  `read_bytes`, `entries`, `File` with its buffering, `truncate`, `set_current_dir` and the error
  values all worked on the first boot. The compile-time check named exactly the five hooks `cp`
  reached (`open`, `read`, `write`, `seek`, `close`), and a workspace library — not the program —
  was accepted as the supplier.
- **One mapping, `Errno.try`.** `status(r)` turns a negative answer into a code: `Errno.try(-r)`, a
  `match` over the variants `IoError` names, `ENOSYS` as unsupported, anything else `Other`; an
  unknown number is `Other` too rather than a trap (finding 41's withdrawal confirmed in use).
- **argv needs nothing from sysl but `_start`.** On `aarch64-freestanding`, `main(args: []string)`
  is laid out as C's `main(i32 argc, ptr argv)` calling `sysl.args.args_of`, exactly as on a host; the
  kernel writes Linux's layout at the top of the stack and `_start` loads `x0 = [sp]`, `x1 = sp + 8`.
  `echo` proves it; 600 arguments are refused at `start_with` (`TooManyArgs`).
- **Exit status** is `exit(n)`, the platform's `extern` the runtime already exports; `cp` exits 1 on
  a failed copy and 2 on a bad command line. (`main -> Result[unit, E]` gives only 1.)
- **Size**: `cp` is 16.8 KiB of text (hello: 3.3 KiB); the largest pieces are `File.read` 1.4 KiB,
  `copy_file` 1.3 KiB, `IoError.message` 1.1 KiB. The ELF is 97 KB, nearly all segment alignment
  (`user.ld`), not code.
- Controls: a `read` hook that reports one byte fewer than it delivered fails the guest's `cmp`
  (`cmp: EOF on /m9/copy.txt after byte 17`, `/m9/big.bin /m9/big.copy differ: byte 8192`), four
  `fscheck` checks, and the host's `cmp` of `mkfs get /m9/big.copy` (25 bytes short, `differ: char
  8192`).

## What worked in milestone 8

- **One source, two targets, one workspace.** `ondisk/` is a workspace member with no target of its
  own; the kernel (`aarch64-freestanding`, strict-align, no FP) and `tools/mkfs` (the host) both depend
  on it with `{ workspace = true }`, and `sysl build tools/mkfs` and the kernel build each compile it for
  their own machine. `@assert(sizeof/offsetof)` pins the layout once for both.
- **`Result[T, Errno]` with `?` through the whole filesystem**, and one conversion to the register at
  the dispatch (`Err(e) -> u64(-i64(e))`). A simple enum with explicit values is exactly an errno
  table; matching on one variant (`Err(ENOENT) ->` to create a missing file) reads as intended.
- **`defer unlock()` with early `return`s and `?`s** in every call that takes the filesystem lock.
- **The whole filesystem state inside a `Mutex[State]` in a zero-initialised module `var`**: no
  initializer, no `@main` entry (finding 31 checked with `emit-llvm`), and the only way to the state is
  through the lock.
- **Paths as `[]const u8`** in the kernel: no allocation, no UTF-8 question, and the user side passes a
  `string`'s bytes and length as they are. `string` and `s"..."` on the kernel heap were used only for
  messages.
- **The hosted tool was ordinary sysl**: `sysl.fs.entries`/`read_bytes`/`write_bytes`, `Buf`, `split`.
- **A user program's `[0; 1000]` local needs `memset`**: the user runtime now carries keel.rt's four
  functions too (finding 18's workaround, a second copy).
- Controls: `WRITE_BACK = false` in `keel/fs/cache.sysl` (sync writes nothing) passes boot 1 and fsck,
  and boot 2 prints `user: first boot, no /out.txt yet` instead of `user: persisted across reboot`;
  `keel: fs synced at shutdown, 0 blocks written`. A bitmap bit cleared under an owned block gives
  `host: fsck: block 7 is owned by inode 1 and marked free`; one set for a free block gives `host: fsck:
  block 500 is marked used and nothing owns it`; both exit 1.

## What worked in milestone 7

- **`volatile` struct fields for a ring the device writes.** `Desc`, `Avail`, `Used` and `UsedElem` are
  plain structs with `volatile` fields; `sh.used.ring[i].id` through a `*Shared` is a single 32-bit load
  each time, and `[SLOTS][SECTOR_SIZE]u8` nests. `@assert(offsetof(...))` pins the virtio-mmio
  register block and the queue layout against the specification, as it did the GIC's.
- **The barrier built-ins are exactly the vocabulary virtio needs**: `dmb(ishst)` before publishing the
  available index, `dmb(oshst)` between it and the notify store to Device memory (Linux's `writel`
  barrier), `dmb(ishld)` between reading the used index and its elements, `dsb(st)` before
  `QueueReady`. No asm block in the driver. (finding 28's items 1 and 2 are answered by them.)
- **Module storage with no initializer is zero, and `@main` stays empty**: `private var disk: Disk` (an
  `IrqLock`, a `WaitQueue`, pointers, counters) and `private var slots: [8]Slot` fill no `main`
  (finding 31 checked with `emit-llvm`).
- **`sysl_bounds_fail` is an `@export` away.** keel's version (in `keel.trap`, `@no_alloc`) prints the
  form, values, length and `file:line:column` — `keel: bounds check failed: index a=121 b=0 length=3
  at keel/selftest/bounds.sysl:15:15` — and powers off. The location string is NUL-terminated, read
  through a `*u8`.
- **Wire structs at their natural order.** virtio's fields are little-endian, which is aarch64's order,
  so the structs are plain integers; a struct field cannot state a byte order (`sysl.encoding`'s
  `get_u32_le` works on byte slices, not on a volatile field), which would matter only on a big-endian
  target, of which sysl has none.
- **Unsigned arithmetic wraps**, so the free-running 16-bit ring indices are `i + 1` on a `u16`.
- Padding the queue's struct to place each ring on its own boundary took hand-counted `pad` arrays
  (finding 30: a field cannot ask for alignment).
- Controls: not waiting for the used ring (`run` returns after the notify) fails at once — `disk read
  failed: device error`, `disk smp wrong: good 64 bad 336`. Not acknowledging the interrupt either hangs
  the run (an interrupt storm on the boot core) or, when the other cores finish first, shows as 719
  interrupts for 400 requests; the test now fails on more interrupts than requests. **Removing all three
  ring barriers does not fail** (5/5 HVF, 3/3 TCG): QEMU's device model reads the rings in its own
  thread after a trapping MMIO notify, which serialises the guest's stores, so no test here can show a
  missing virtio barrier; they are right by the specification. Without keel's `sysl_bounds_fail`, the
  compiler's `brk #1` now halts through the trap handler (`not keel's breakpoint, halted`), and the
  ordered check fails on the missing `bounds check failed` line.

## What worked in milestone 6

- **A user program is ordinary sysl.** `print`, `s"..."` interpolation, `val`/`var`, `loop`, a
  `for` over a range, `*volatile u64` — all at EL0, built by `sysl build --target
  aarch64-freestanding` with the program's own `targets` block naming `../user.ld` (linked at 4 MiB).
  The runtime it needs is one 150-line module, `user/rt`: `_start` (three instructions), four `svc`
  wrappers (an `asm` block each, `in nr : "x8"` / `out r : "x0"`), `putchar` line-buffered over
  `write`, `exit` for `panic`, and a first-fit allocator over `brk`. `hello` is 2.5 KB of text.
- **A workspace holds the kernel and the programs.** `workspace = ["kernel", "user/*"]`; `user/abi`
  (the call numbers and errno values) is a member the kernel and the runtime both depend on with
  `abi { workspace = true }`, so the two sides cannot disagree about a number; `user/rt`'s manifest
  declares the `allocator` once for every program (with link.ld aliases, finding 19). Each program
  states its own `codegen` and `targets` — only the root project's apply — which is right.
- **The ELF loader's structs are sysl structs.** `ElfHeader` and `ProgramHeader` with `offsetof`
  `@assert`s against the specification, read by a generic `read_at[T](bytes, at) -> Option[T]` that
  copies into a zero-initialized `var out: T` byte by byte — no alignment assumption under
  `strict_align`, the byte order aarch64's and ELF's alike. (`sysl.encoding.get_u32_le` is there for a
  format of the other order.)
- **`@no_alloc` held across the new trap path.** System calls, user faults and the kill check are
  reached from `keel_trap`, and the module-level check went through all of `keel.proc`'s handlers and
  the page-table code without a change.
- **`*extern(A) -> R` spells a handler table**; only finding 31 stopped it.
- **A `new` type for a user address** refuses `*a` and `ptr_cast(a)`, which is most of finding 32's
  value already.
- Controls: `TTBR0_SWITCH = false` in sched.sysl (TTBR0 loaded once, when a process starts) breaks the
  preemption test — a spinner resumed on another core finds another process's pid in its own memory
  (`keel: process 5 exited 3`), another takes a translation fault (`process 6 killed`), and `preempt
  user wrong: spinners killed 2 of 4`. `VALIDATE_USER_POINTERS = false` is finding 32's control.

## What worked in milestone 5

- **Starting a core is one PSCI call and six instructions of module-level asm.** `psci.cpu_on`
  pins four inputs and an output to `x0`-`x3` (`in id : "x0"`, …, `out status : "x0"`), the same
  register in and out as two variables, which the asm form accepts. `keel_secondary_start` zeroes
  TPIDR_EL1, takes the boot stack from x0, calls `keel_secondary_boot` (sysl, MMU off, PC-relative
  only — finding 13's rule, which held) and jumps to `keel_secondary_main` in the high half. Both
  sysl halves are `@export`s that cannot be `private` (finding 26).
- **Per-core setup is sysl**: the redistributor found by matching GICR_TYPER's affinity against
  MPIDR, its wake-up, the CPU interface, the timer PPI, the reschedule SGI, the timer, the `Cpu`
  record, and an idle thread made of the code already running on the boot stack.
- **The milestone-4 locks needed no change for four cores.** The run-queue handover, the
  wait-queue lock order and the `Mutex` handoff were already written as multi-core arguments; the
  boot tests pass under HVF and TCG with 4 cores, and the controls fail: a `Mutex` that does not
  lock totals 399,779 of 400,000 across cores; the heap without its lock takes translation faults
  during the four-core churn; without reschedule IPIs the 400,000 additions finish on one
  core (`cores 1`) before any idle core's tick notices the work.
- **Dropping acquire/release does not show under HVF.** The `Mutex` guard rewritten with `Relaxed`
  swaps and stores passed five runs out of five, total 400,000 each: the critical section is long
  next to the window, and the `msr daif` asm blocks around it are compiler barriers. The orderings
  are right by argument, not by this test.

## What worked in milestone 4

- **`&sync Fn() -> unit` is the right type for a thread's body, and its capture check is exact.**
  Capturing a `&Cell` is refused at the closure ("the 'c' it captures reaches a '&keel.selftest.Cell',
  whose count is not. Hold it as a '&sync keel.selftest.Cell'"); capturing a `&sync` struct holding
  `Atomic`s, arrays and plain fields works, and mutating through it works. The check also looks
  inside a generic: `&sync Mutex[&Cell]` is refused at its declaration because the mutex's private
  `value` reaches a `&Cell`. `@crossing(f)` on `spawn` adds nothing once `f` is a `&sync Fn`: removed,
  the same closure is refused the same way.
- **The context switch is 17 instructions of top-of-file asm** called through an ordinary
  `extern "keel_switch" switch_context(from: *Context, to: *Context)`, plus 3 for a new thread's first
  return; `Context`'s offsets are `@assert`ed as `Frame`'s are (finding 7 still means writing them
  twice). Everything else — run queue, lock handover, preemption, wait queues, `Mutex[T]`, stacks with
  guard pages mapped into a window of their own — is sysl.
- **`@no_alloc` on `keel.trap` checked the whole preemption path**: `preempt`, `switch_locked`,
  `finish_switch` and the wait-queue wakes are reached from the IRQ handler and proven allocation-free.
- **`defer m.unlock()`** inside a loop body releases on every iteration, which is what the mutex test's
  40,000 locks rely on.
- A thread's `&sync Thread` box, its stack from the frame allocator, and its closure all come back once
  it is joined (`keel: threads reclaimed`), and the controls show each half: no `free_stack` leaves 36
  frames and 9 stacks behind; finding 23's natural `exit` leaks 13 blocks.
- `sysl.sync.Atomic` and `SpinLock` were enough for every scheduler structure; the only new asm
  wrappers are TPIDR_EL1 (read, write), MPIDR_EL1, a broadcast `tlbi vaae1is`, a table-publishing
  `dsb ishst; isb`, and `yield` (findings 10 and 14's pattern, six functions, ten instructions).

## What worked in milestone 3

- **sysl's own allocation in the kernel**: `Buf[u64]` grown to 10,000 elements, an interpolated
  `string`, a `&T` box captured by a closure, all through `keel_alloc`/`keel_free`, and every frame
  back afterwards. The `allocator` block was the whole wiring (plus finding 19's alias); the standard
  module is rebuilt for the pair on demand. The `heap` capability needed nothing: a manifest that does
  not mention it provides it.
- `panic` and a failed `unwrap` end in `exit`, an ordinary C symbol: `@export("exit")` in `keel.psci`
  prints and powers off, so out of memory is a panic with a message.
- `@no_alloc` on `keel.trap` is checked **through every call**: a `s"..."` added to `keel.irq.dispatch`
  was refused at the handler's call to it ("this reaches 'keel.irq.dispatch', which makes heap
  storage"). The exception path is proven allocator-free. Releasing a reference is still allowed there
  and reaches `keel_free`, which is why the heap masks IRQs around its lock.
- `sysl.sync.SpinLock` is the lock for both allocators, with IRQs masked through two small asm
  functions (`cpu.irq_save`/`irq_restore`).
- `Option[Frame]` where `Frame = new u36`: a distinct, bitfield-sized frame number in an `Option`,
  with no ceremony.
- The device tree is read with `blob[0..<n]` over a `*u8`, `sysl.encoding.get_u32_be`, and slice
  equality against a string's bytes (`b[at..<at + s.len] == s.bytes`): about sixty lines, no parser.
- A module `var` array of raw pointers (`[8]*Page`) starts as nulls, and `null` compares against a
  field of a raw struct pointer as expected.

## What worked in milestone 2

- Page tables entirely in sysl: `TableDesc`, `LeafDesc`, `Tcr`, `Sctlr`, `Ttbr` and `Par` are
  `@packed` bitfield structs with `@assert(sizeof(...) == 8)`, and enum-valued fields (`MemAttr: u3`,
  `Access: u2`, `Shareability: u2`, `Cacheability`, `Granule0`/`Granule1`) are written by name. Two
  enums with variants of the same name (`Granule0.Kb4 = 0`, `Granule1.Kb4 = 2`) resolve by the field's
  type in a constructor. Finding 8's round trip through memory is two generic functions,
  `cpu.to_word[T]` and `cpu.from_word[T]`, with the size `@assert`ed per instantiation.
- `type Frame = new u36` as a bitfield field: the output address is a frame number that cannot be
  confused with an address.
- The boot path is one sysl call: `_start` sets a physical stack, `bl keel_boot`, adds the answer to
  SP and branches to `kmain`'s link address (7 instructions; milestone 1 had 4). Everything before
  the switch, including the table walk and the pool, is ordinary sysl that happens to compile to
  PC-relative code — at -O1 and -O0, under HVF and TCG.
- A linker script with `AT()` per section: QEMU loads by physical address and adjusts the ELF entry
  point to `_start`'s physical address by itself.
- `sysl.sync.Atomic` with the MMU on: `ticks.add(1, Relaxed)` is an `ldxr`/`stxr` loop on Normal
  memory and works (finding 6's fault is gone). The trap handler's probe flags are atomics too.
- A data abort the handler steps over: `*volatile u64` from `ptr_cast` is one `ldr`, so `elr += 4`
  resumes after it.

## What worked in milestone 1

- The vector table as top-of-file asm: `@align(2048)` and `@section(".text.vectors")` placed it at
  0x4008_1000, and `.irp slot, 0, ..., 15` with `"mov x1, #\\slot"` gave the 16 slots their indices.
- `@export("keel_trap")` gives the asm a fixed symbol to `bl` to, and the handler changing
  `frame.elr` changes where `eret` goes. At -O0 the published symbol is an entry that calls the
  definition, which is fine for a callee.
- `@assert(offsetof(...))` caught a real mistake: a reserved array in the GICv3 redistributor was
  sized for 0x400 bytes instead of 0x2fc, and the build refused it with "the left side is 1280".
- `[32]volatile u32` arrays in a register struct, and GICv3 system register names
  (`icc_iar1_el1` and the rest) in asm, all accepted.
- `ExceptionClass::Image` names a fault in the trap line, so a data abort prints
  `keel: trap DataAbort` with no table of strings.

## What worked in milestone 0

- volatile u32 struct over ptr_cast(0x0900_0000): exact ldr/str, the poll loop is not hoisted.
- `extern __bss_start: u8` / `&__bss_start`; .bss is zeroed in sysl, no memset emitted.
- `asm "hvc #0"` with `in id : "x0"`: HVF answers PSCI SYSTEM_OFF and QEMU exits 0.
- @export("putchar") in keel.pl011 is picked up through the standard library's extern seam, so print works.
- A bounds trap calls the weak `sysl_bounds_fail` (a ret stub), then brk #1; a kernel can supply its own.
- No memcpy/memset calls in any freestanding object so far.
