# TwinCAT/CODESYS Dialect Work — Status

**Living document.** Update this as work progresses so it's possible to
resume from a different machine. This branch (`twincat-dev` on
`thusser/ironplc`) is the testing/integration branch for all TwinCAT-related
work in one place -- individual pieces get merged into `main` separately via
PRs, but `twincat-dev` should always reflect everything, landed or not.

## 2026-12-15 (later): `GVL_Math` (#2710) and P2007 investigated

Both are real IronPLC gaps, not corpus problems (non-test projects, variant B).

**`GVL_Math` P4007 (6 files, 5 with no other error)** is Garret's open #2710 (and
#2718 for the bare-name form). Reproduced in a minimal project (scratchpad
`gvl/`): a function block reading `GVL_Math.d2r` gives P4007 for a plain
`VAR_GLOBAL`, a `CONSTANT` list, and with or without `{attribute 'qualified_only'}`,
so the attribute and the declaration contents do not matter. The five files are
`F_Azimuthvelocity`, `F_Elevationvelocity`, `F_Derotatorvelocity`,
`F_DerotatorPosition2` and `FB_PointingModelForward` (BROTLib), which read the
constants `d2r`, `r2d` and `Omega`. `GVL_IO` and `GVL_Safety` follow once their
`AT %I*` syntax errors are fixed.

Cause from the code: a `.TcGVL` is a `GlobalVariableList`, a scope named after the
list. In a body the head of `GVL_Math.d2r` goes through `visit_named_variable` in
`rule_use_declared_symbolic_var.rs` to `SymbolEnvironment::resolve_variable`, which
answers for variables only, so a list is `Undeclared` and the rule reports P4007.
Garret's constant passes (`xform_fold_initializer_expressions`,
`xform_resolve_constant_expressions`) keep their own tables of each list's
constants, which is why initializers and bounds work. Lowering ignores lists
(`execution_model.rs:104`: no storage until a body can use one).

Proposal posted on #2710 (two PRs): (1) accept a list name as the head of a
structured variable when the list declares the field, keeping the rule that a POU
variable with the list's name hides it; (2) type `GVL.x` with its declaration's type.
Storage in the VM is left out; the constants-only case could later be folded into the
expression, as bounds are. Not checked: how `variable_type::type_id` treats a head
that is not a variable, and whether another visitor also rejects the head. Asked
Garret whether he is working on it and whether step 1 belongs in `resolve_variable`
or only in the rule: [comment](https://github.com/ironplc/ironplc/issues/2710#issuecomment-7730614849),
[proposal](https://github.com/ironplc/ironplc/issues/2710#issuecomment-7730671896).

**P2007 duplicate type declaration (3 files, MONETcommon)** is a name clash across
projects: `E_CommandDecision`, `E_CommandRejectReason` and `ST_CommandState` are
declared in both MONETcommon and `BROTLib/Telescope/Command/`. Variant A (the
project alone) has no error; it appears only when both are checked together
(variant B). TwinCAT keeps them apart through each library's own namespace.
IronPLC merges every project's types into one flat namespace, so this is the
"sibling projects need namespacing" gap of the 11-15 entry, not a small fix.

## 2026-12-15: synced to `main` @ `5d2316e24` (0.260.0); corpus 207/493 (A), 235/493 (B)

Fast-forwarded local `main` and merged it into `twincat-dev` (21 commits, no
conflicts; `twincat-dev` differs from `main` only by this document). Release
build only; `cargo test` and `just` not run.

- **Merged upstream since 12-14** (all Garret's): array element types (#2842,
  #2843), constant expressions as array bounds (#2844; `**` now reports P4117, so it
  matches the XAE result of round 5, though it parses as an expression), a GVL's
  constant in an array or subrange bound (#2852, which is #2712), the BIT type
  (#2837), type name spans (#2835), `EN`/`ENO` as names (#2845), a subrange as a
  return type (#2853), a constant's name as a string length (#2855), rejecting an
  instance initializer that sets a constant (#2860), VM `run_task`,
  `execute_task` and `Duration` times (#2839 to #2841), starting values through
  instances (#2859), and variables through `ironplc-vm-variables` (#2861).
- **Open, Garret's:** #2862, the prefactor for #1422 (a method call's receiver
  becomes a restricted variable path: head plus `Field`/`Subscript`/`Deref` steps;
  behaviour-preserving, the parser still writes only the two old forms). It is the
  prefactor of our #2369 plan, now revised on his branch
  `claude/plan-method-call-receivers` (`d63f52a21`). "Core change PR 1" (parse and
  analyze any receiver) follows. Not read in detail. Branches `gvl-qualified-bounds`
  and `fix/init-through-instances` also appeared.
- **No reply yet** to our comments on #2369 (the two questions), #1870, #2815.

| Build | Variant A | Variant B | Non-test (B) |
|---|---|---|---|
| `main` @ `88f84170f` | 205/493 | 233/493 (not run) | 193/294 (with #2844: 193) |
| + #2844 | 206/493 | 234/493 | 193/294 |
| `main` @ `5d2316e24` | **207/493** | **235/493** | **194/294** |

- P0002 files (A): 67 → 64. The non-test syntax-only failures: 34 → 33.
- Largest codes (files, A): P4012 162, P2008 133, P4088 119, P4007 78, P0002 64.
- Nothing else moved: the VM and variables merges do not touch the corpus, and the
  method-call receiver change is not in `main` yet.

## 2026-12-14 (late, 2): non-test blockers ranked; interface calls and tier 1

**Ranking** (non-test, variant B, `main` + #2844, 101 failing files; causes per
file, "alone" = files that pass if only this cause is fixed; script `rank.py`
in the session scratchpad, not kept):

| Cause | Files | Alone |
|---|---|---|
| syntax: method call through a pointer (`pDome^.SetState`) | 20 | 20 |
| `ADSLOG_MSGTYPE_*` undefined (`Tc2_System`) | 19 | 4 |
| P9999: method call through an interface | 17 | 3 |
| P9999: EXTENDS/IMPLEMENTS/ABSTRACT clause | 7 | 0 |
| `GVL_Math` undefined | 6 | 5 |
| P4049 operator not defined for the operand types | 6 | 3 |
| P2011 parent type not declared | 6 | 1 |
| `LREAL_TO_STRING` undeclared | 5 | 0 |
| P2007 duplicate type declaration | 3 | 3 |
| array element receiver, `AT %I*` in a GVL, `FB_X(THIS)` (3 each) | 9 | 9 |

Greedy order (fix what frees the most, repeat): pointer receiver 213, `GVL_Math`
218, `ADSLOG_MSGTYPE_*` 222, interface method call 226, P2011 229, P4049 232, P2007
235, then array receiver, `FB_X(THIS)`, `AT %I*` 244; about 12 fixes reach 248/294,
then a long tail of single library types (`MC_*`, `AXIS_REF`, `ComBuffer`).
Caveats: a syntax error hides all later errors in its file, so "alone" for the 20
pointer-receiver files is a ceiling; P4012 was dropped from a file when it also has
an unresolved type, syntax or missing-symbol error (heuristic); greedy is a
ranking, not an optimal plan.

**Interface method calls (P9999, 17 files, 314 call sites)** are deliberate, not a
gap in the parser: `rule_method_call_declared.rs` reports "needs dynamic dispatch"
for any call through an interface-typed variable. The design is our #1870
(`specs/design/oop-dispatch.md` on branch `oop-dispatch-design`), open since
2026-10; three questions to Garret (method-local instances, interface value from a
`REFERENCE TO`, opt-in flag and run-time policy) have been unanswered since
10-21 and 11-10. Corpus shape: every interface has at least two implementers (a real
block plus a stub or mock; most mocks are in the test projects); `I_Nasmyth` and
`I_Filter` have none.

**Tier 1 measured on the corpus** (the "to measure" item of #1870): rule as in the
doc (one concrete type reaches the variable, following assignments between
interface variables), non-test projects only, regex approximation (`tier1.py` in the
scratchpad). 284 of 314 call sites static, 29 "never assigned in visible code", 1
unknown. **12 of the 17 files have every call static**; the other five are
4 never-assigned and 1 library-prefixed type my parser does not resolve. Examples:
`Comm : I_Comm` always `FB_Comm_MQTT_Influx` (its base `FB_Comm_MQTT` is the other
implementer), `Telescope` always `FB_MonetTelescopeControl`, `Roof` always
`FB_RoofControl`. Limits: bindings through `inst.Method(p := x)` and positional
arguments are not parsed (so some "never assigned" may be assigned, and "static"
could become dynamic); pointers, `REFERENCE TO` and expressions are not followed;
the closed world is only what the compilation sees.

**Gap in #1870:** `Dome`, `Nasmyth`, `Filter` and `MirrorCovers` in `FB_Comm_MQTT`
are declared and never assigned anywhere in the corpus (the doc's optional
component, pattern 3, guarded by `<> 0`). Calls through them are dead code but must
still compile. The doc does not say what tier 1 does with a variable whose set of
concrete types is empty.

## 2026-12-14 (late): focus on the non-test projects; method-call receivers

Decision: concentrate on the eight non-test projects first (the `*Tests`
projects wait; TcUnit below stays as a reference).

**Non-test projects** (variant B, `main` + #2844): **193/294**. 101 files fail.

| Code | Files | Only error in the file |
|---|---|---|
| P0002 syntax | 34 | 34 |
| P4007 undefined variable | 33 | 11 |
| P9999 not implemented | 25 | 5 |
| P4012 | 25 | 0 |
| P2008 | 17 | 1 |
| P4017 | 13 | 5 |
| P4049 | 6 | 3 |
| P2011 | 6 | 0 |
| P2007 | 3 | 3 |

- **P0002 (34), by first error:** about 20 pointer derefs
  (`pDome^.SetState(...)`, `pCover^`, `pPendant^`, all in the IAG50cm state
  classes, plus `pDome^.fbComm.PublishLog(...)`); 3 array receivers
  (`roofs[i].Close()`, `motors[i].Reset()`, `aipSlot[i].Reset()`); 3
  `fbX : FB_X(THIS);` initializers (#2578); 3 `AT %I*` / `AT%Q*` in a GVL; 2
  `PROPERTY PUBLIC` (#1884, our #2827); `VAR_IN_OUT CONSTANT` (`FB_Axis`);
  `atonMoveTimeout[i](IN := ...)` (array element FB invocation); `fbRTC_EX2(EN :=
  ...)` in `FB_AstroClock` (not looked at). No member chains: the 28
  `rig.fbTel.Init()` files are all in test projects.
- **Ceiling:** 193 + 34 = 227/294 if nothing hides behind the syntax errors.
  Not verified; later errors will appear in some of those files.
- **P4007:** `ADSLOG_MSGTYPE_*` (15 files, `ADSLOGSTR` family of `Tc2_System`),
  `GVL_Math` (6), `MC_*` motion types, `TcIotMqttQos`, `E_ReadMode`.
- **P4017:** `LREAL_TO_STRING` (5 files), `F_STRING`, `TO_USINT`, `TO_INT`,
  `DWORD_TO_HEXSTR`, `LEN2`.
- **P2008:** types from libraries IronPLC does not have: `ComBuffer`, `AXIS_REF`,
  `FB_FormatString`, `FB_GetHostName`, `MC_*`.
- **P9999 (25 files, 365 diagnostics):** which capabilities not looked at yet.

**Method-call receivers (#1422, plan PR #2369).** The plan has no code yet
(branch `plan-method-call-receivers`, three PRs: prefactor, core 1, core 2).
It waits on two questions to Garret, asked again with these numbers on
[#2369](https://github.com/ironplc/ironplc/pull/2369#issuecomment-7708505706):

1. Is it acceptable to reject `p^.M()` when a derived block overrides `M` until
   the dispatch design lands? (XAE: the override runs through a
   `POINTER TO FB_Base`.) In the corpus the pointers are `POINTER TO
   FB_DomeControl`, `FB_CoverControl`, `FB_PendantControl`; `SetState` is a
   method of those three controllers, and nothing extends them, so the rule
   would reject none of the blocking calls. Checked for `SetState` only, not for
   the other deref calls.
2. Should the prefactor build on #2811 (merged) or keep its own receiver change?

`array-element-fb-call` has no commits of its own yet (same as main before the
sync).

## 2026-12-14 (night): TcUnit 1.3.1 source checked with IronPLC

Design: `specs/design/tcunit-support.md` (#2692, Garret, status "proposed"). It
compiles and runs TcUnit's own source unchanged; our shim issue #2591 is closed
as superseded. Next phase is not designed (suggested order: make `check` pass,
then `ironplcc test`, then the report).

Cloned tag 1.3.1 (MIT, 12 MB) to `/home/husser/code/tcunit-src/TcUnit`, outside
the repo. `ironplcc check --dialect twincat` on `TcUnit/TcUnit/TcUnit`, `main`
+ #2844 build: **216 errors**.

| Cause | Errors |
|---|---|
| Unresolved types: `T_MaxString` (36), `TypeClass`, `TYPE_CLASS`, `FB_MemRingBuffer`, `BIT` (P2008 42, P2021 7, P2042 6, P2013 1) | 56 |
| P2004 enumeration not declared (`IBaseLibrary.TypeClass.TYPE_*`) | 40 |
| P4023 named argument not declared | 37 |
| P2033 arithmetic on reference types (`FB_StreamBuffer`) | 32 |
| P0002 syntax errors, 23 files | 23 |
| Library or symbols missing (P6011 x4, `ADSLOGSTR`, `ST_ADSLogStringMessage`, `TwinCAT_SystemInfoVarList`, `GVL_Param_TcUnit`, `F_AnyToUnionValue`, ...) | about 15 |
| Reference types (P2032 5, P4049 2, P4026 1), P4117 2, P4012 2, other | about 13 |

**P4023 (37), checked.** Every one is a string function called with the
TwinCAT/CODESYS parameter names: `LEN(STR := ..)` 11, `CONCAT(STR1, STR2)` 5,
`LEFT(STR, SIZE)`, `RIGHT(STR, SIZE)`, `FIND(STR1, STR2)`, `DELETE(STR, LEN,
POS)`. IronPLC's built-ins declare the IEC names (`IN`, `IN1`, `L`; seen in
`intermediates/stdlib_function.rs`). Named arguments on these functions are
legal in TwinCAT (TcUnit compiles there). Not tested in XAE: whether TwinCAT
also accepts the IEC names. A probe is needed before changing the built-ins,
and the change would be dialect-gated (ADR-0036).

**P2004 (40), checked.** All are `IBaseLibrary.TypeClass.TYPE_BOOL`-style case
labels in `F_AnyTypeClassToString` (41 errors in that file, 40 enumeration
values plus one more), and `TypeClass` is also a field type elsewhere
(`ST_AssertArrayResult`). `IBaseLibrary` is a library TcUnit references
(`Base Interfaces`, not bundled; P6011), so the enum does not exist for
IronPLC. This is a missing compatibility library plus a library prefix on an
enumerated value (#2764, #2822), not an enum bug. A clean-room library needs the
enum's members from public documentation, which has not been looked for.

**P0002 (23).** Most that I read are a method call on a pointer or member
receiver (`Table[i]^.AreAllTestsFinished()`, #1422), in core files (`TEST`,
`TEST_FINISHED`, `RUN`, `FB_TestSuite`). I read the first lines only, not all
23. These hide later errors, so the 216 will grow once they parse.

**Suggested order (mine, not Garret's).** (1) method call on a complex receiver (#1422); (2) the
missing libraries (`Base Interfaces`, `Tc2_Standard`, `SysFile`, `SysDir`,
`T_MaxString`, `ADSLOGSTR`, `TwinCAT_SystemInfoVarList`); (3) TwinCAT string
parameter names; (4) pointer arithmetic (P2033). Not yet looked at: the
reference-type errors and the library parameters (`GVL_Param_TcUnit` P4007,
P4117).

## 2026-12-14 (evening): variant B and what P4012 is

**Variant B** (each project checked together with the in-corpus projects it
references, transitively; own files scored), `main` + #2844 build:
**234/493**, against 206 for variant A on the same build (`main` alone should be
233, as on 2026-12-13; not run).

| Project | Pass | | Project | Pass |
|---|---|---|---|---|
| AstroBROT | 22/22 | | MONETcommon | 17/33 |
| AstroBROTTests | 0/18 | | MONETcommonTests | 11/51 |
| BROTLib | 103/127 | | MONETNRuntime | 1/4 |
| BROTLibTests | 14/63 | | MONETSRuntime | 1/5 |
| HalfBROT | 33/41 | | MONETRoof | 1/5 |
| HalfBROTTests | 3/15 | | MonetRoofTests | 1/5 |
| IAG50cm | 15/57 | | | |
| IAG50cmTests | 12/47 | | | |

Files per code: P4012 134, P4088 104, P0002 65, P4007 45, P9999 39, P2008 30,
P4017 26. P2008 drops from 133 (variant A) to 30. MONETcommon passes 17 here but
20 alone; the three files that regress were not looked at.

**P4012 ("Function block invocation is not a variable in scope") is a knock-on,
not a bug of its own.** Variant A, 162 files, 7237 diagnostics:

- Only 2 files have P4012 and nothing else. The others also have P2008 (119
  files), P4088 (106), P4007 (53), P4017 (26) or P9999 (24).
- 4284 diagnostics (101 files) are TcUnit calls (`TEST`, `TEST_FINISHED`,
  `Assert*`); TcUnit is not bundled. 588 (46 files) are library-prefixed calls.
  2365 (116 files) are calls on variables the file declares itself.
- That last group comes from variables whose function block type does not
  resolve. Checked in one file only: `FB_RefractionShift.TcPOU` declares
  `fbHaDec2AltAz : FB_HADEC2ALTAZ`, which gets P2008 because the type lives in
  AstroBROT and BROTLib alone does not see it. Not verified for the rest.
- In variant B P4012 is still 134 files, mostly the TcUnit group.

So the largest single blocker is TcUnit (P4088 `EXTENDS TcUnit.FB_TestSuite`
plus the P4012 on `TEST`/`Assert*`), and the test projects are 199 of the 493
files. Garret's design doc `specs/design/tcunit-support.md` (#2692) overlaps
with our #2591. IronPLC still does not follow a reference to a sibling source
project by itself (P6011 for AstroBROT); not asked of Garret yet.

## 2026-12-14 (later): XAE round 5; array bounds (#2844) and task files (#2815)

XAE 4024.66 (tctool 0.4.1), probes in `xae-handover-round5.md`. Posted on
[#2844](https://github.com/ironplc/ironplc/pull/2844#issuecomment-7707881998) and
[#2815](https://github.com/ironplc/ironplc/issues/2815#issuecomment-7707986859),
with the PouCall order follow-up in
[#2815](https://github.com/ironplc/ironplc/issues/2815#issuecomment-7708016389).
`UPPER_BOUND` on a fixed array is rejected in this build, so bounds were read
online as `SIZEOF(a)/SIZEOF(INT)` over ADS plus the lower bound (and constant
indices, which XAE range-checks at compile time).

**Operators in an array bound** (`N : INT := 4`; the answer to #2844's open question):

| Bound | XAE |
|---|---|
| `N / 2` | compiles, 2 (`N := 5` also 2, truncates) |
| `N MOD 3` | compiles, 1 |
| `N ** 2` | rejected, parse error (`'] or ,' expected instead of '**'`) |
| `(N + 1) / 2`, `-N + 8`, `-N..N` | compile, 2, 4, -4..4 |
| `N / 0` | rejected, "does not evaluate to a valid signed integer constant" |
| REAL constant | rejected, `Cannot convert type 'REAL' to type 'ANY_INT'` |
| `U - 1` with `U : UINT := 0` | rejected, same text as division by zero |
| constant with an expression initializer (`N2 := N * 2`) | compiles, 0..8 |
| `SIZEOF(INT)`, `INT_TO_UINT(N)` | compile, 0..2, 0..4 |
| `GVL_P.M - 1` (qualified_only GVL) | compiles, 0..2 |

A local `VAR CONSTANT` behaves like the global. So `/` and `MOD` are accepted
and `**` is not: #2844 should drop `**`, and the `twincat` dialect should
reject it in the parser. XAE also accepts `SIZEOF` and a function call in a
bound, which IronPLC reports as P4117.

**Task files** (#2815; the checklist is Garret's, so nothing is ticked):

- Contradicted: the `.TcTTO` is not authoritative. The `.tsproj` task and the
  `.TcTTO` must agree on priority and cycle time or the build fails
  (`No Task below System->Tasks exists with Priority 20 and CycleTime 20ms !`).
  Two `.TcTTO` files are allowed and both tasks ran. A `CONFIGURATION` in ST
  compiled with 0 errors and 0 warnings (empty body, effect not checked).
- Confirmed: units are µs in `.TcTTO`, 100 ns in `<Task CycleTime>`, ns in
  `<Context><CycleTime>`. A lower priority number runs first (ordering only, not
  preemption). Uncalled programs are not instantiated. A task that calls nothing
  runs nothing. A `<PouCall>` naming a function block is rejected. Several
  `<PouCall>` run in document order (MAIN listed first in both orderings).
- Not settled: CycleTime 0 and 1.5 ms both compile when all three files agree,
  but running them crashed the user-mode runtime twice each, so freewheeling was
  not observed. A missing or non-integer `<Priority>` fails the build with
  warnings only (not run online). Instance name, ignored elements, watchdog
  and core assignment not tested.
- Runtime restart after a crash: `Start-ScheduledTask 'TwinCAT UmRT_Default'`.

## 2026-12-14: synced to `main` @ `88f84170f` (0.260.0); corpus 205/493

Fast-forwarded local `main` and merged it into `twincat-dev` (155 commits, no
conflicts; `twincat-dev` now differs from `main` only by this document).
Release build only; `cargo test` and `just` not run.

- **Merged upstream since 2026-12-06** (all Garret's, TwinCAT-relevant): reading
  TwinCAT files only through their project (#2818, ADR-0071) and following
  independent project files (#2823); method calls through `THIS^`/`SUPER^` and by
  bare name (#2811 to #2814; #2800 stays open); edges of inherited function block
  inputs (#2824); a function as a statement (#2825) and without a return type
  (#2834, #2836); pointer and reference types as globals (#2828, #2829); `UNION`
  (#2830); VM `advance_to` and variable listings (#2820, #2831, #2838).
- **Open, Garret's:** #2835 (type name spans), #2837 (BIT, conflicts with current
  `main` in about ten files), #2842 and #2843 (array element types), #2844 (array
  bounds as constant expressions, supersedes our #2709), #2839 to #2841 (VM).
- **Ours:** #2827 (`PROPERTY PUBLIC`) is open, no review, no CI run (only the CLA
  check; probably awaiting maintainer approval).
- **#2844 is a draft until someone checks `/`, `MOD` and `**` in a bound in XAE**
  (only `-`, `*` and parentheses are confirmed, #2701). Probes are in
  `xae-handover-round5.md`, together with the `.TcTTO` assumptions of #2815.

**Corpus** (same 493 files, variant A, per project; script rewritten, see below):

| Build | Pass | P0002 | P2008 | P4088 | P4007 |
|---|---|---|---|---|---|
| `main` @ `88f84170f` | 205/493 | 67 | 133 | 119 | 77 |
| + #2842 + #2843 | 205/493 | 67 | 133 | 119 | 77 |
| + #2844 alone | 206/493 | 65 | 133 | 119 | 78 |

- Garret's merged work did not change the pass rate (205 on `57ff31a5c`, 205 now).
- #2844 passes one more file. The two `ARRAY[..GVL.C]` files also need #2712.
  P4007 rises by one: a knock-on that was hidden behind the syntax error.
- #2842 and #2843 change nothing on this corpus. #2844 conflicts with #2843 in
  `parser.rs` and `problem-codes.csv`, so it was scored on its own.
- Largest per-file blockers: P4012 162, P2008 133, P4088 119, P4007 77. Not
  compared with an earlier run for P4012.
- Per-project pass: AstroBROT 22/22, BROTLib 100/127, HalfBROT 33/41, IAG50cm
  15/57, MONETcommon 20/33; the test projects pass 12 of 199 (AstroBROTTests 0/18).
- Script: `per_project.py` takes the `ironplcc` binary, runs `check --dialect
  twincat` per `.plcproj` directory under `/home/husser/code/brotlib`, and passes
  a file when no diagnostic has its primary location there (P6011 and P6007 are
  ignored). It was in the session scratchpad and is not kept in the repo.

## 2026-12-06: synced to `main` @ `d9a95d20c` (0.257.0); corpus 195/493

Merged `origin/main` into `twincat-dev` (`35460e4b8`, 66 commits, no conflicts).
The release build passes; `cargo test` and `just` not run.

- **Merged upstream since the last sync** (all Garret's): library prefixes on type
  names (#2640) and rejecting a prefix that names the file's own project (#2659),
  `SUPER^()` as a call of the base body (#2641; #2579 is closed),
  formal calls that omit `VAR_INPUT` (#2642, #2660), restarting a `VAR_TEMP`
  function block instance every scan (#2696, P4106 in #2691), and the TcUnit design
  doc `specs/design/tcunit-support.md` (#2692), which overlaps our #2591.
- **New issues by Garret in our area:** #2669 to #2673 (library prefixes on calls
  and globals, `Tc2_Standard.TON`, a `<Namespace>` that differs from the library
  name, P6011 in the language server for a sibling project). To check against
  #2590 for duplicates.

**Corpus.** The brotlib repos changed up to 2026-11-24 and the corpus is now 493
files in 14 projects, so 156/420 is not comparable. Same method as on 2026-11-15.
Both builds on the same files:

| Build | Pass | P0002 | P2008 | P4088 | P4070 |
|---|---|---|---|---|---|
| `main` @ `048528065` (last sync) | 190/493 | 232 | 40 | 4 | 1 |
| `twincat-dev` @ `35460e4b8` | 195/493 | 73 | 130 | 44 | 10 |

("P0002" etc. count files by their first problem.)

- The prefix parsing frees 159 files from syntax errors, but only 5 pass. The rest
  stop on `TcUnit.*` and sibling-project names that nothing resolves (P2008, P4088
  for `EXTENDS`, P4070 for `IMPLEMENTS`). That makes #2590 and #2591 the main
  blocker now. The six `*Tests` projects pass 10 of 199 files.
- **Newly passing (6):** BROTLib `FB_FixedCabinet`, `F_CommandRejectText`,
  `F_TCSCommandText`; MONETcommon `F_CommandRejectText`, `F_StageAbort`;
  MONETcommonTests `FB_LogRecordingComm`.
- **Newly failing (1):** IAG50cm `FB_CoverState`, P2011 on
  `POINTER TO FB_CoverControl`. A knock-on: `FB_CoverControl` still fails to parse
  on `FB_CoverIdleState(THIS)` (#2578), and the old build stopped before reporting
  it.
- #2589 (`GVL.cLimit`) not re-checked.

## 2026-11-15 (evening): XAE rounds 1 and 2; sibling projects need namespacing

XAE 4024.66, compile plus online reads on the user-mode runtime. Probe sources and
raw logs are on the runner in `XaeProbe\results\SUMMARY.md`; the handover is
`xae-handover.md` (untracked, repository root).

| Probe | Result |
|---|---|
| A, A2: empty value or trailing comma in a declaration initializer, in both `x : FB := (...)` and the call-style `x : FB(...)` (which passes arguments to `FB_init`) | all rejected (`Expression expected instead of ','`, `Expression expected instead of ')'`, `No matching FB_init method found`) |
| B: `RETURN (c)` in a CASE branch, an action, a property getter | compiles; `c` TRUE skips the rest, FALSE runs it, same as `IF c THEN RETURN; END_IF` |
| C1: variable `Error` beside enum constant `Error` | compiles; the variable is read (0 = Idle), with and without `qualified_only`. Matches IronPLC since #2378 |
| C2: global `RUNNING` beside enum value `RUNNING` | rejected, `ambiguous use of name 'RUNNING'`. IronPLC silently picks the global (#2406) |
| D: `FB_A` in the project and in referenced `Lib` | compiles; unqualified `FB_A` is the project's own (`a.x` = 2), `Lib.FB_A` the library's (`b.x` = 1) |
| D2: `FB_A` in `LibA` and `LibB`, none in the project | unqualified `FB_A` rejected, `ambiguous use of name 'FB_A'`, in either reference order; `LibA.FB_A`, `LibB.FB_A` compile |
| D3: `Lib.FB_A` and `Nonsense.FB_A` | first compiles, second rejected (`Unknown type: 'Nonsense.FB_A'`) |

- **Name resolution in XAE:** the project's own name first, else the one referenced
  library that provides it, else ambiguous; a prefix must name a referenced library
  (the project's own name is not a prefix, from #2590). Flat merging of sibling
  projects, which #2603 does, is therefore wrong when names overlap. This is why
  scoring with siblings gave 153/420 against 156/420: the duplicate-declaration
  errors in IAG50cm and MONETcommon are our bug, not a corpus quirk. This replaces
  the "unchecked" remark in the section below.
- **To correct in the design doc:** `REQ-CL-sources-009` (merged with #2603) says a
  loaded project satisfies a reference "by that project's sources", which implies
  flat merging. It needs rewording once the namespacing design exists.
- **#2585:** A and A2 showed the extension leaked into the call-style declaration
  rule (`fb_call_style_init_params`). Fixed in `fafce877a`, rebased onto `main`
  @ `0928f47e8`, `cd compiler && just` passes, force-pushed. Reply posted on the PR.
  Garret's `:=` snippet was the structure-initializer form, which was never
  affected.
- **#2601 limitation closed:** `RETURN(cond)` in CASE, actions and properties is
  confirmed in XAE. Not yet run through IronPLC.
- **Runner side effects:** `Lib`, `LibA`, `LibB` (company `Probe`) are installed in
  the runner's library repository. In XAE `s` and `st` are IL operators and not
  usable as identifiers.
- **Next:** design for namespacing sibling projects (scoping questions to Tim
  first), which also decides item 2 of #2590; comments on #2406 (C1, C2) and
  #2590 (D to D3) not yet posted.

## 2026-11-15 (later): synced to `main` @ `048528065`; corpus unchanged at 156/420

Merged `origin/main` into `twincat-dev` (`7ce1d627a`, no conflicts); build and
`cargo test --workspace` pass on the new pinned toolchain (`rust-toolchain.toml`,
Rust 1.100.0).

- **Merged since the section below:** ours #2570, #2584, #2603; Garret's #2567
  (named-array initial values), #2600 (POU header semicolon, behind
  `--allow-pou-header-semicolon`, P4100) and #2608 (sized STRING in VAR_EXTERNAL,
  supersedes our #2571). #2571 and #2586 are closed.
- **Corpus:** 156/420, identical to `main` @ `08bfbe790` in every project and in
  the first-problem-code counts (P0002 196, P2008 38). None of the newly merged
  work changes a result on this corpus. The 160/420 build needed #2585 and
  #2588, which are still open, so those two are the next movement.
- **Open ours:** #2585 (Garret asked on 11-15 whether XAE 4024.66 compiles empty
  values in declaration initializers, `t1 : TON := (PT := , IN := FALSE);` and
  `t2 : TON := (PT := T#1S, );`; if XAE rejects them, `fb_call_style_init_params`
  goes back to `param_assignment() ** ","`), #2588 (no review), #2568 (blocked, no
  review), #1870 and #2369 (waiting on Garret).
- **Local branches that can go:** `fix-located-array`, `global-var-initializers`,
  `external-string-spec`, `fix-semicolon-after-fb-header`,
  `sibling-project-references`, `fix-conditional-return`.

## 2026-11-15: synced to `main` @ `08bfbe790`; Garret merged and gated three parser PRs

Merged `origin/main` into `twincat-dev` (no conflicts); `cargo test --workspace`
passes. Not yet re-scored on the corpus.

- **Merged, ours:** #2581 (keyword-named FOR counters), #2583 (empty member
  initializer list).
- **Superseded by Garret's own PRs** (he kept the author line where he reused our
  commit):
  - #2599 (merged) replaces #2582: PERSISTENT on VAR_INPUT/VAR_OUTPUT and with
    RETAIN, plus an analyzer rule and P4099 for the places XAE rejects it.
  - #2601 (merged) replaces #2587: `RETURN(cond)` behind
    `--allow-conditional-return`, enabled by the codesys and twincat dialects,
    P4098 without it. Untested in XAE: inside CASE, actions, properties.
  - #2600 (open) replaces #2586: the `;` after a POU header behind
    `--allow-pou-header-semicolon`, for PROGRAM, FUNCTION and METHOD too.
- **Pattern:** Garret gates extensions behind an `--allow-*` flag that the
  codesys and twincat dialects turn on. Closed #2582 and #2587 as superseded.
  #2586 stays open until #2600 merges.
- **Rebased onto the new `main` and force-pushed:** #2584, #2585 (one conflict in
  `subprogram_control_statement`, kept main's RETURN rule), #2588. Tests pass on
  each.
- **Gated with one flag per extension** (pushed, descriptions updated):
  - #2585: `--allow-omitted-call-argument` (P4101) and
    `--allow-trailing-call-comma` (P4102), token rules. P4100 is left for #2600.
  - #2588: `--allow-qualified-type-names` (P4103) and
    `--allow-dotted-enum-value` (P4104), analyzer rules, since the AST keeps the
    prefix and `dotted`. A dotted name that resolves to a constant or member is
    not flagged.
  - #2584: no flag. The standard's `located_var_spec_init` (Ed. 2, B.1.4.3)
    includes `array_spec_init`, so the mixed-block rule was only missing a
    standard alternative. From memory of the grammar, not checked against the
    text.
  - Not done: Sphinx build, corpus re-score. The P-codes will conflict in
    `problem-codes.csv` once these merge.
- **Opened by Garret:** #2567 (initial value on a variable of a named array
  type).
- Removed the `ironplc-fix-2576` worktree (14 GB). `/home` was at 99%.

**Corpus re-score, new method, not comparable to 95/232.** The scoring script
from 2026-11-10 was lost, so I rewrote it: `ironplcc check --dialect twincat`
once per `.plcproj` directory (14 of them), a file fails if a diagnostic other
than P6011 and P6007 has its primary location in it. This covers 420 files, not
232. I could not tell why the totals differ. The repos' last commits are
2026-11-09 and 2026-11-10. Same corpus, three builds:

| Build | Pass | P0002 | P2008 | P4088 |
|---|---|---|---|---|
| `main` @ `e206fc883` (0.253.0) | 156/420 | 198 | 36 | 3 |
| `main` @ `08bfbe790` (includes #2581, #2583, #2599, #2601) | 156/420 | 196 | 38 | not recorded |
| `main` plus #2570, #2571, #2584, #2585, #2586, #2588 (temporary merge) | 160/420 | 73 | 102 | 40 |

("P0002" etc. count files by their first problem.)

- Parser work freed about 125 files from syntax errors, but only 4 pass, because
  they now stop on unresolved names: P2008 (36 to 102) and P4088, EXTENDS of a
  base that lives in a sibling project (`EXTENDS BROTLib.FB_BaseAxis`), 3 to 40.
  P4070 (IMPLEMENTS) adds 9. These are #2590 and #2591.
- The six `*Tests` projects pass 6 of 166 files.
- The merged build used a hand merge of the additive conflicts in
  `problem-codes.csv`, `options.rs`, the CLI args and the docs, only for scoring.
- **Correction (same day):** sibling-project resolution is not the big gain I
  claimed here. Naming a sibling as another path already loads its sources, and
  scoring each project with its referenced siblings (transitively) gives 153/420
  against 156/420 alone. IAG50cm holds its own copies of POUs that BROTLib also
  defines (`F_HourAngleOffsetOnAxis`, `NCError_TO_STRING`,
  `FB_PointingModelForward`), so loading both gives P4013/P4014/P4016 duplicates
  (IAG50cm 20 to 18, MONETcommon 17 to 14, BROTLibTests 1 to 3). Whether XAE also
  rejects those copies is unchecked. Calls through `I_Comm` then stop on P9999
  (dynamic dispatch, #1870), and the remaining P2008 are other unbundled libraries
  (Tc2_MC2, Tc3_IotBase, the Tc2_System gaps), so the library spec PR and #1870
  come before more resolution work.
- **Branch `sibling-project-references`** (PR **#2603**, one commit `0f8b79532`): item 1 of #2590 only. A `PlaceholderReference` whose name equals
  the `<Name>` (else file stem) of a project loaded alongside is satisfied, so it
  no longer gives a false P6011; a sibling shadows a bundled library of the same
  name. References are resolved once all CLI paths are known. New
  `REQ-CL-sources-009`. Item 2 (a prefix must name a referenced library, as XAE
  does) is not started and could turn passing files into failures.


## 2026-11-10: corpus re-checked on a changed corpus; review replies; global string and structure initializers

**Corpus.** `~/code/brotlib` changed a lot since the last run (the repos were
last updated 2026-10-17 to 2026-11-04), so earlier numbers are not comparable.
It is now 232 files (`.TcPOU`, `.TcGVL`, `.TcDUT`, `.TcIO`) in 12 projects.
Method: `ironplcc check --dialect twincat` once per project directory; a file
fails if any diagnostic has its primary location in it (P6011 and P6007 are not
scored). Two builds, same files:

| Build | Pass | P0002 | P2008 | P9999 |
|---|---|---|---|---|
| `main` @ `be6c29bf1` (2026-10-17) | 77/232 | 93 | 26 | 18 |
| `main` @ `e206fc883` (0.253.0) | 95/232 | 91 | 28 | 0 |

The 18 new passes are BROTLib (29 to 43 of 64) and IAG50cm (11 to 15 of 50).
Every file that had P9999 on the old build is gone from that list. I did not
check which PRs did it. The syntax errors barely moved (93 to 91), so parser
work is not what gained the files. The four `*Tests` projects are 0 of 49.

**The 91 syntax errors** (first P0002 per file, classified by a regular
expression on the offending line, so approximate):

| Cause | Files |
|---|---|
| `EXTENDS TcUnit.FB_...` (qualified base, #1430) | 40 |
| Method call on a pointer, array element or field (#1422, plan #2369) | 17 |
| Qualified name elsewhere (type `BROTLib.E_Blink`, `MC_HomingMode.MC_DefaultHoming`, CASE label `e_blink.slow`) | 12 |
| `IMPLEMENTS` with a qualified name | 3 |
| `FB_X(THIS)` as an initializer | 3 |
| `SUPER^()` | 2 |
| `AT %Q*` wildcard address | 2 |
| Empty argument (`JogForward :=,`) | 2 |
| `RETURN(value)` | 1 |
| Other | 9 |

Qualified names are 55 of the 91. The 9 others include `FOR step := 0 TO 1 DO`
(`step` is a keyword; the clash guess from 2026-10-17 is confirmed),
`fbRTC(EN := b, ...)` (#2549), `VAR_OUTPUT PERSISTENT`,
`fbClient : FB_IotHttpClient :=();` and `roofs[i].Reset();`. Two of them
(a `VAR_INPUT` and a `n : INT;` line) I have not read in context. Only the first
error per file is seen, so fixing one may expose the next.

**Reviews.** garretfick reviewed #2369 on 2026-10-26 (six inline comments) and
#1870 on 2026-10-01. Answered 2026-11-10:

- **#2369.** The plan keeps `MethodReceiver`, as a head plus steps (field,
  subscript, deref), instead of replacing it with `SymbolicVariableKind`, which
  allows `BitAccess` and `PartialAccess`. The AST route item and the gating
  question are gone (no new allow flag). A call through `POINTER TO FB_Base`
  (or an interface) is rejected, with a new problem code, when a derived block
  overrides the method; otherwise the static call is exact. Chaining
  (`a.At(1).Start()`) is out of scope and becomes an issue. Open question 4
  records the risk that the class hierarchy is not fully known at analysis time.
- **#1870.** The three open points are restated with proposals. Garret's tier-1
  comment (an interface that is never used) is not covered by the design doc.

**PRs and issues.**

- **#2568** moves the `stages.rs` tests to `stages/tests.rs` (closes #2408).
- **#2570** parses string and structure initial values in a `VAR_GLOBAL`
  (closes #2506, part of #1937). **#2571**, stacked on it, parses a sized
  `STRING` or `WSTRING` in a `VAR_EXTERNAL` (closes #2569). Together they
  complete #1937.
- **Parser gaps from the 91 syntax errors.** Issues #2572 to #2580, one per
  shape, each with a minimal repro. Fixed by PRs (all `just` passing):
  #2581 (#2572, FOR counter `step`), #2582 (#2573, `PERSISTENT` on
  `VAR_INPUT`/`VAR_OUTPUT`), #2583 (#2574, `:= ()`), #2584 (#2575, located
  `ARRAY` in a mixed `VAR` block), #2585 (#2577, omitted call arguments, the
  argument is dropped), #2586 (#2580, `;` after the block header), #2587
  (#2576, `RETURN(cond)`). Not started: #2578 (`FB_X(THIS)`, needs `THIS` typed
  as `POINTER TO` the block) and #2579 (`SUPER^()`, needs a node for calling the
  base body); both overlap #2369 and #1870. `VAR_INST` was already #1425.
  All nine are checked against XAE (4024.66, compile and runtime):
  - #2576: `RETURN(cond)` is a conditional return, not a value return, and the
    argument must be BOOL (the issue was retitled). It parses as
    `IF cond THEN RETURN; END_IF` and is not gated to the TwinCAT dialect.
  - #2572, #2573, #2574, #2577, #2580: accepted by XAE with the meaning the PRs
    assume. An omitted input keeps its previous value (not the declared
    default), `()` takes the declared defaults, `PERSISTENT` on an output
    survives a restart and a PLC reset like `VAR PERSISTENT`. XAE rejects
    `action`, `program` and `function` as FOR counters, `PERSISTENT` on
    `VAR_INST` and on a function's `VAR_INPUT`, and `()` on a whole array or a
    scalar; #2581 and #2582 are wider on the first two (not yet checked).
  - #2575: XAE rejects an array at a bit address in a function block
    (`AT %QX0.0 : ARRAY ...`, "not possible on Bit-Adress"); `%Q*`, `%I*` and
    `%QB0` arrays are accepted. #2584 parses all of them. The bit-address case
    stays a known gap: rejecting it only for TwinCAT needs a new option (the
    options have no dialect field), and CODESYS 3.x behaviour is unverified.
    The issue's table was wrong on it.
  - #2578: the parentheses in `s : FB_S(THIS)` are `FB_init` parameters, not
    `VAR_INPUT` values. It compiles only when `FB_S` has an `FB_init` with a
    `POINTER TO` parameter; `THIS` has type `POINTER TO` the enclosing block.
    The issue's repro used a `VAR_INPUT` and needs correcting.
  - #2579: `SUPER^();` calls the base body (once per call, also from a method,
    twice if written twice, not implied when omitted). XAE rejects it in a
    block with no base and in a PROGRAM.
- **P2008 classification (28 files, `main` @ `e206fc883`).** All unknown type
  names, no compiler bug: 11 are declared in a file of the same solution that
  does not parse (cascade), 11 are BROTLib types used from IAG50cm, HalfBROT
  and MONETcommon (`PlaceholderReference` to a sibling project, which nothing
  resolves; P6011 is not scored), 10 are vendor library types (Tc2_MC2,
  Tc2_SerialCom, Tc3_IotBase, plus `TIMESTRUCT`, `TC_Restart`,
  `FB_GetHostName` and `FB_FormatString`, which the bundled Tc2_System and
  Tc2_Utilities lack). The groups overlap. Bundling vendor types is Tier B
  clean-room work (spec commit first, public docs only, no exported `.library`
  files), and the sibling-project reference needs Garret's view.
- **Qualified names, PR #2588** (part 1 of #1430). `TcUnit.FB_X`, `Lib.E_Blink`
  and `Type.value` parse; the prefix is kept for `plc2plc` and ignored for
  lookup. Files with a syntax error went 91 to 44, but passes stay 95/232:
  the freed files now fail on P2008 (28 to 54) because the TcUnit base block
  and the BROTLib project are unresolved. XAE (4024.66) rejects `Type#value`
  for enumerations, so `plc2plc` keeps the spelling it was given; it accepts
  `on` as a member name; it checks a library prefix against the real library
  (`Nonsense.TON` rejected), which IronPLC does not; the project's own name is
  not a valid prefix. Next steps, filed: #2590 (resolve prefixes and
  sibling-project references, needs Garret on how a reference finds its
  source), #2591 (TcUnit interface shim from public docs; the corpus only has
  `tcunit.library`, a forbidden input; depends on #2590) and #2589
  (`a : INT := GVL.cLimit` gives P4038, XAE accepts it).
- **#2331.** The P9998 no longer reproduces (all four shapes are P9999). What is
  left is copying a function block's whole structure or array output, which
  needs a data region for the output field on the lowered route.
- **#2545 and #2546.** s-celles proposed a tri-state `TIMER_RUNNING` fix for TOF
  and TP. Replied that an interim PR in `vm/src/intrinsic.rs` is welcome.

## 2026-10-29: synced to upstream `main` @ `8a75b19e7`

`twincat-dev` merged `upstream/main` (`ironplc/ironplc`, 64 commits) with no
conflicts, merge commit `2106c764c`, pushed. `cargo test --workspace` passes
(11169 passed, 0 failed, 194 ignored). The fork's own `main` is still at
`10769d995` (2026-07-21); `twincat-dev` is the branch that tracks upstream.

Upstream #1199 (TwinCAT dialect tracking) was closed as completed on
2026-09-08; remaining gaps are tracked as individual issues (#1430 qualified
names, #1422 method-call receivers, #1692, #1425, #1429, #1498 design-doc
audit). Fork PR #1 (pragma skipping) was closed: its tree is identical to
upstream #1207, already on `main`.

## 2026-10-21: synced to `main` @ `ef74fc120`; OOP PRs landed; open work sorted

`twincat-dev` merged `origin/main` (77 commits) with no conflicts, merge commit
`4fb0e4d2a`. Not pushed. The test suite was not run after the merge.

**The 2026-10-17 entry's "waiting for review" list is out of date.** garretfick
landed all of it himself, with the commits still authored by thusser:

- **#2148** closed, landed as **#2378**. Same commit plus one fix: the pass asks
  `SymbolEnvironment::resolve_variable` instead of `find`, so in the strict
  dialect a `VAR_GLOBAL` not reached through `VAR_EXTERNAL` no longer hides an
  enumerated value.
- **#2000** closed, landed as **#2389** (all commits plus a merge of `main`).
- **#1900** squash-merged. **#1901** closed, landed as **#2370**.
- **#1998** closed (superseded by #2389). #1999 was already closed.

**Issues.** #1888 (`THIS^` has no type) is fixed by #2389 and closed. Repros run
on the merged tree with `ironplcc check --dialect twincat`:

- `THIS^.x := x;` in a method: clean.
- #1889, `Advance();` for an own method without `THIS^.`: still P4012.
- #2143, `flag := THIS^.Prop;` (INT into BOOL): passed unreported. Fixed in
  **#2452** (branch `fix-self-ref-property-type`, merged into `twincat-dev`):
  the property is registered with its declared type, so the mismatch is P4035
  and `SUPER^.Prop` and inherited properties are typed too. The corpus (218
  files) is unchanged. The `THIS^.other_local` and `THIS^.Other` cases stay
  pinned as untyped and unreported.

**Open work.**

- **#2370 follow-up: already done.** #2375 (merged 2026-10-17) closed all
  five gaps: P4070 for an `IMPLEMENTS` name that is not an interface, inherited
  interfaces checked, each problem reported once, the rule compares the
  signatures the type environment records, and the docs fixed. The first
  version of this entry listed them as open because it only read #2370.
- **#2146** (member FB instance calls): arguments of `inst.inner(...)` are not
  checked against the instance's inputs (`rule_method_call_declared::is_member_instance`
  returns early), codegen reports P9999 for a call through `THIS^`/`SUPER^`, and
  `method_arguments` records no implicit conversions for those calls. Not
  started. It touches the same call resolution as #1889 and #2369.
- **#1894** (modules over 1000 lines): `xform_resolve_symbol_and_function_environment.rs`
  was already split on `main`. `xform_resolve_type_decl_environment.rs` is
  split in **#2453** (tests moved to a sibling file, merged into `twincat-dev`,
  waiting for review). `parser.rs` (2389) and `renderer.rs` (2131) need a real
  seam and are not started.
- **#2369** (method-call receivers plan) and **#1870** (OOP dispatch design):
  review requested from garretfick in a comment today. #1870 still has open
  points: which instances get a table entry, interface values from a
  `REFERENCE TO`, and the opt-in flag. `license/cla` showed no result on both
  PRs (and on #1998); not checked why.

**Order proposed.** #2143 is done (#2452, waiting for review). The #2370
follow-up needs no work. #1889 and #2146 wait for #2369 because all three touch
call resolution. #1894's two analyzer test moves can go anytime. #1430
(qualified names) stays blocked on a design decision with garretfick. One branch
per fix from `origin/main`, merged into `twincat-dev` afterward.

## 2026-10-17: synced to `main` @ `be6c29bf1`; corpus re-checked; method-call receivers planned

`twincat-dev` merged `origin/main` (258 commits) with no conflicts, merge
commit `b94a517cc`. `cargo test --workspace` passes (9990 tests) and
`cd compiler && just` passes. The only difference from `main` is this
document.

**Where the OOP PRs are.** All four were rebased or merged onto current
`main` today and are waiting for garretfick's review:

- **#2148** (a variable in scope hides an enumerated value). The reworked
  version, decided once from the symbol environment, had never been pushed; the
  PR still showed the first approach. It is pushed now.
- **#2000** (`THIS^`/`SUPER^` typing). Same story: the review fixes were only
  local. It now contains #2148's commit and drops out of the diff when #2148
  merges. #1999 and #1998 are redundant and stay open until #2000 merges.
- **#1900** (interfaces as types) and **#1901** (`IMPLEMENTS` conformance), the
  second stacked on the first. All six findings from the review of #1901 were
  re-run and pass; two of them (GET/SET scopes, inherited properties) came
  with #2310 on `main`.

Merged since the last entry: #1871 (PROPERTY), #1872 (method calls in
expressions), #1892 (interface prototypes), #2310 (GET/SET scopes, properties
as symbols), #2317 (a field that redeclares an inherited property, P4044).
#2066 was closed as superseded by those. Access modifiers (#1424) are closed.

**Corpus re-check.** `ironplcc check --dialect twincat`, one file at a time,
over the 8 solutions under `/home/husser/code/brotlib`. This run takes every
`.TcPOU`, `.TcIO`, `.TcGVL` and `.TcDUT`, 218 files, so the numbers are not
comparable with the 174-file run in the 2026-09-23 entry. The first error code
per file:

| Code | Files |
|---|---|
| clean | 46 |
| P0002 syntax | 91 |
| P2008 cross-file resolution | 37 |
| P9999 not implemented | 21 |
| P4017 undeclared function | 12 |
| P4038 non-constant initializer | 7 |
| P4007, P4012, P4016 | 4 |

The dependency confound from 2026-09-23 still applies to P2008 and P4017.

**What the 91 syntax errors are.** Classified by a regular expression on the
offending line, so the counts are approximate, and only the first error per
file is seen:

- **Qualified names, about 50 files:** `EXTENDS TcUnit.FB_TestSuite` (40),
  `IMPLEMENTS BROTLib.I_Telescope` (3), a declared type `BROTLib.E_Blink` (3),
  and constants such as `GVL_Math.LREAL_MIN` (4). Issue #1430. Most of the 40
  are the `*Tests` projects. Needs a design decision with garretfick, since it
  probably also needs the library mechanism.
- **Method calls through a pointer, about 15 files:**
  `pCover^.SetState(pCover^.fbCoverOpeningState);`. Issue #1422, now planned.
- **Smaller:** `FB_X(THIS)` as a call-style initializer; empty or trailing
  arguments (`JogForward :=,`, `Error=> ,`); `RETURN(value)`; `SUPER^();`;
  qualified enum values as CASE labels (#1942); `AT %Q*` wildcard addresses; a
  bare constant as an initializer (#1890); and `FOR step := 0 TO 1 DO`, which
  I have not looked into (a keyword clash on `step` is a guess).

**Method-call receivers (#1422).** Plan PR #2369,
`specs/plans/2026-10-17-method-call-receivers.md`. `MethodCall.receiver` becomes
a `SymbolicVariableKind`, so `a.b.M()`, `p^.M()` and `a[i].M()` parse through
the existing variable chain; the method resolves on the receiver's declared
type. Three PRs: a prefactor, then analysis, then the lowered route. Open
questions for review are in the PR.

**Still to check in XAE** (carried over, plus two new):

- Trailing comma in an FB call's argument list, positional and named (from
  2026-09-27; now also in the failing-syntax list above).
- Method call through a pointer to an unrelated FB (`p := ADR(o); p^.M();`).
- **New:** `p^.M()` where `p : POINTER TO FB_Base` holds an instance of a
  derived block. Which method runs? The plan calls `FB_Base`'s.
- **New:** `p^.M()` inside a FUNCTION, with `p` a pointer parameter. The plan
  proposes reporting it like `m.M()`, which is unverified.

## 2026-09-27: OOP work picked up; three PRs and one issue opened

garretfick is not working on OOP dispatch (#1434). He is fixing codegen
wrong-result bugs only, and handed the OOP syntax work over. Dispatch needs
a design doc first, covering both static and opt-in dynamic dispatch;
syntax work needs none.

Opened today:

- **#1870** design doc `specs/design/oop-dispatch.md` (branch
  `oop-dispatch-design`). Proposes a closed-world branch over implementers
  (no new opcode), fat interface references, one opt-in flag. Four
  decisions asked of garretfick in a comment on #1434.
- **#1871** PROPERTY syntax (branch `property-syntax`, refs #1420/#1692).
  Accessors are stored as `MethodDeclaration`s; `GET`/`SET` stay
  identifiers outside a property because of `RS.SET`.
- **#1872** method calls in expression position (branch
  `method-call-expression`, closes #1421). New P4057 for a void method in
  an expression.
- **#1869** `REF=` skips the type check between function blocks.

**Still to check in XAE** (Windows machine, TwinCAT 3.1.4024):

- **Trailing comma in an FB call's argument list.** MONETN and MONETS
  `MAIN.TcPOU` now get past `IF CabinetControl.IsStartPushed() THEN` (#1872)
  and fail next at

  ```
  	bBrakeOpen		:= HydraulicsControl.brakeOpen,
  );
  ```

  Production code, so TwinCAT presumably accepts it, but unverified. Check
  in XAE before filing an issue: an FB call and a function call, each with
  a trailing comma after the last argument, positional and named.
- **Method call through a pointer to an unrelated FB** (`p := ADR(o);
  p^.M();` with `p : POINTER TO FB_Base`). TwinCAT accepts the `ADR()`
  without a warning; what runs at the call is unknown. Only needed once the
  dispatch design (#1870) is agreed.

Next blockers in the corpus, most frequent first: method calls on
`p^`/`a[i]` receivers (#1422), access modifiers `METHOD PUBLIC`/`PRIVATE`
(#1424).

## 2026-09-23: synced to `main` @ `4223ec06` (42 commits); corpus re-checked

Routine sync, clean this time -- and notably the first in a while with
**zero conflicts**. `twincat-dev` merged `origin/main` (`4088b9c9` ->
`4223ec06`, 42 commits) with nothing to resolve, because there is no
overlapping code left to fight over: upstream absorbed or superseded
everything this branch had carried (method codegen via #1449,
`VAR PERSISTENT`/`S=`/`R=` via their own PRs #1681/#1682). After the merge
the only thing unique to `twincat-dev` is this living document.

The 42 upstream commits are arithmetic/temporal/string correctness work
(arithmetic operator overloads for time and date types, temporal literal
range P2039, enum flag gating, string temp buffers) -- **no OOP commits**.
That is the direct answer to "what is still blocking us": upstream's
attention is elsewhere, and the OOP backlog (see #1434 and its sub-issues)
is not being worked.

**Corpus re-check.** Re-ran the standing per-file check (`ironplcc check
--dialect twincat`, one file at a time) against all 8 real solutions under
`/home/husser/code/brotlib`, built from the post-sync tree (`main` @
`4223ec06`, debug build).

**Two numbers, and only one of them is about the compiler.** The
dependency-independent measure -- the one matching ADR-0012's yardstick of
"zero parse errors on syntactically valid vendor code" -- is syntax
acceptance: **117/174 files (67.2%) parse with no `P0002`.** Only
**41/174 (23.6%) are clean of *all* diagnostics**, and that lower figure
is dominated by the library graph below, not by parser gaps.

| Code | Count (first code per file) |
|---|---|
| P0002 syntax | 57 |
| P2008 cross-file resolution | 36 |
| P9999 not-implemented-in-codegen | 18 |
| P4038 non-constant initializer | 11 |
| P4017 undeclared function | 8 |
| P4012 non-FB invocation | 2 |
| P4016 duplicate function name | 1 |

**Per-solution numbers are confounded and must not be read as a
cross-solution comparison.** The solutions depend on each other:

```
AstroBROT      (leaf -- vendor libraries only)
MONETRoof      (leaf -- vendor libraries only)
BROTLib        -> AstroBROT
IAG50cm        -> BROTLib
HalfBROT       -> AstroBROT, BROTLib
MONETcommon    -> AstroBROT, BROTLib, HalfBROT
MONETN         -> AstroBROT, BROTLib, HalfBROT, MONETRoof
MONETS         -> AstroBROT, BROTLib, HalfBROT, MONETRoof, MONETcommon
```

A downstream project references its dependencies as **library
interfaces**, not source, and IronPLC bundles none of them. A
project-level check of `IAG50cm.sln` says so directly: `P6011`
(14 occurrences, e.g. `project references compatibility library
'BROTLib', which IronPLC does not bundle`), followed by 37 `P2008` and
50 `P4007` -- that one missing interface cascading, not parser or
analyzer defects. Even the leaves are not clean: `AstroBROT` references
`Tc2_Standard`/`Tc3_Module`, which are also unbundled. So in per-file
isolation no `BROTLib`/`AstroBROT`/`HalfBROT`/`MONETcommon` declaration
can resolve anywhere downstream, and the "clean" column below mostly
ranks each solution by how many unbundled siblings it references:

| Solution | parses (valid) | clean of all codes (confounded) |
|---|---|---|
| AstroBROT | 20/23 | 4/23 |
| BROTLib | 48/58 | 21/58 |
| HalfBROT | 8/11 | 2/11 |
| IAG50cm | 25/51 | 8/51 |
| MONETcommon | 6/10 | 2/10 |
| MONETN | 5/11 | 2/11 |
| MONETRoof | 3/6 | 1/6 |
| MONETS | 2/4 | 1/4 |

Combining the source directories into one unit is not a valid substitute:
`IAG50cm/ + BROTLib/ + AstroBROT/` in a single invocation produces a
different wrong answer (`P4016` duplicate function name, `P4044`
duplicate field), because it stops modelling them as separate libraries.
A fair per-solution number needs each solution's dependency closure --
which is the declaration-only/external-library gap itself, not something
the corpus check can work around.

**The one conclusion that survives the confound is the syntax one.**
IAG50cm's `P0002`s are genuine open parser gaps: qualified enum-value
initializers (`HomingMode : MC_HomingMode := MC_HomingMode.MC_DefaultHoming;`)
and a method call through a pointer-deref receiver
(`pCover^.SetState(pCover^.fbCoverClosingState);`, the #1422 receiver
limitation). Both are gaps earlier entries already recorded; neither is
new. The 2026-08-20 headline (48/166) is likewise a "clean" number and so
is not comparable for the same reason; its IAG50cm 22/50 does not
reproduce even as a clean count (the Sep 9 `release` and Sep 23 `debug`
binaries both give 8/51, and IAG50cm has no `.TcPOU` changes since
2026-08-20), but neither figure should be over-read.

## 2026-09-13: PRs #1681 and #1682 merged upstream; twincat-dev synced

Both `VAR PERSISTENT` (#1681) and `S=`/`R=` (#1682) are now on upstream
`main`. #1681 needed one fix after review: garretfick flagged a failing
"Build Website / Documentation Job" -- the docs site has a Sphinx
extension (`docs/extensions/ironplc_flags.py`) that cross-checks every
`--allow-*` flag in `options.rs` against `enabling-dialects-and-
features.rst` and `ironplcc.rst`, including each dialect's own
**Enables:** list. `allow_persistent_var` was missing from both files
and both dialect lists -- same category of "hand-maintained list,
invisible to `cargo build`" gap as the CLI-wiring/`FLAG_FIXTURES` one
already in memory, just on the docs side this time. Fixed, verified
with a full local `sphinx-build -a -W -n` before pushing, merged.

Synced `twincat-dev` to the post-merge `main` (34 commits: OOP EXTENDS
field-inheritance codegen, STRING_TO_* behavior policies, P4050 unused-
var-hides-global rule, and more). One real conflict, in
`assignment_statement()` in `parser.rs`: upstream changed
`expression()`'s return type from `ExprKind` to `Expr` directly, so
every `Assignment { ..., value: Expr::new(expr), ... }` construction
(including the two new `S=`/`R=` branches) needed to drop the
`Expr::new(...)` wrapper. Resolved by taking `origin/main`'s side
(`value: expr`) in all four affected branches. Full CI green after.

## 2026-09-08: PR #1682 opened -- S=/R= set/reset operators (#1680)

Picked up #1680 next. The issue's own suggested fix (written before
this investigation) speculated new `SetAssign`/`ResetAssign` tokens and
explicitly flagged "check whether REF= is one token or two before
choosing" -- so checked. Finding: `REF=` (`ref_bind_op()` in
`parser.rs`) is **two** separately-lexed tokens (an identifier spelled
`REF` immediately followed by a bare `=` with no whitespace, matched
contextually inside `assignment_statement()`), not a dedicated keyword
token -- and it turns out **not gated by any dialect flag at all**
(confirmed by grep across the analyzer and `xform_demote_keywords.rs`;
`r REF= x;` parses under every dialect today, apparently a pre-existing
gap rather than intentional).

This mattered more for `S`/`R` than it did for `REF`: single-letter
names are extremely common as real variable names, so a dedicated
keyword token would have meant tokenizing every bare `S`/`R` as a
keyword first and relying on demotion catching every non-operator use
-- a much larger blast radius than `REFERENCE`/`POINTER`/`ABSTRACT`.
Followed `REF=`'s two-token, grammar-contextual technique instead,
which sidesteps that risk entirely. Net effect: **no new dialect
flag** for this feature -- smaller in surface area than `VAR
PERSISTENT`, once the lexing question was settled instead of guessed.
Told the user about this scope change (removing the flag I'd
originally described) before implementing, since it revised the plan
significantly from what was first proposed.

Codegen explicitly refuses (`P9999`) for `S=`/`R=` rather than emit an
unconditional store -- there's no lowering yet for "write only when
true, otherwise unchanged," matching garretfick's own stated philosophy
closing #1199 and the identical precedent already set for
`THIS^`/`SUPER^` in `compile_this_super.rs`.

Also caught before pushing: `cd specs && just`'s plan-citation check
correctly failed on a test doc comment that referenced "the plan"
(which gets deleted before merge) -- fixed with a small follow-up
commit before opening the PR.

Full CI green. Opened
**[#1682](https://github.com/ironplc/ironplc/pull/1682)** against
upstream `main` from `feature/twincat-set-reset-bind`, merged cleanly
into `twincat-dev` (automatic merge, no conflicts, alongside the
already-landed `VAR PERSISTENT` changes).

## 2026-09-08: PR #1681 opened -- VAR PERSISTENT support (#1679)

Picked up #1679 (the two issues filed earlier today) as the next
independent task. Implementation turned out larger than the issue's own
suggested fix once the grammar was actually read: `RETAIN` reaches
`FUNCTION_BLOCK`/`PROGRAM`/`VAR_GLOBAL` bodies through three genuinely
different code paths (a dedicated `retentive_var_declarations()`
production for FB/METHOD bodies, a flexible optional-qualifier group
for `program_var_declarations()`, and another for
`global_var_declarations__qualifier()`), not one shared rule -- so
`PERSISTENT` needed a new rule mirroring the first and one added
alternative to each of the other two, not a single grammar change.

Gated behind a new `allow_persistent_var` flag (`[Codesys, TwinCat]`,
matching `allow_reference_to`/`allow_pointer_to`/`allow_adr` --
`PERSISTENT` isn't IEC-standard the way `RETAIN` is, so unlike `RETAIN`
it doesn't parse unconditionally). Full CLI wiring (`ironplc-cli/bin/main.rs`) and a `FLAG_FIXTURES` entry
were both required and easy to miss -- both untested by `cargo build`,
caught only by `cargo test`/`just`. Same lesson as the rebasing-era
finding that any new dialect flag needs CLI wiring + a feature-flag
fixture checked explicitly, now confirmed on a forward feature add
rather than a rebase.

Bonus find while implementing: `sources/src/xml/transform.rs`'s
`transform_var_list` already read a PLCopen-XML `persistent` attribute
into `VarList.persistent` (schema + position-parsing side both
complete) but never checked it -- silently dropped on the floor. Fixed
in the same PR since it's the same qualifier reaching the same DSL
enum.

Full CI green (`cd compiler && just`, `cd specs && just`). Plan removed
before opening. Opened
**[#1681](https://github.com/ironplc/ironplc/pull/1681)** against
upstream `main` from `feature/twincat-var-persistent`, merged cleanly
into `twincat-dev`.

## 2026-09-08: Full TwinCAT dialect gap audit; filed #1679, #1680

garretfick closed **#1199** (the top-level TwinCAT tracking issue) on
2026-09-08, saying "largely speaking the issues here are resolved. I'd
like to handle remaining issues one-by-one." Prompted a genuine
assessment of how far that actually gets us: confirmed by direct
`ironplcc check --dialect twincat` runs that `INTERFACE`, `IMPLEMENTS`,
`ABSTRACT`, `THIS^`, and `SUPER^` all unconditionally fail semantic
analysis with P9999 regardless of dialect flags -- so what's closed is
"parses TwinCAT XML/projects, basic ST, static method dispatch on
concrete types," not the OOP surface a real TwinCAT/CODESYS codebase
actually leans on.

Ran a full dialect audit (forked, ~270s / 136 tool calls) to find gaps
outside the already-tracked OOP corner. Key discovery: **issue #1434**
("Tracking: OOP support gaps vs. CODESYS and IEC 61131-3 Ed. 3")
already exists with a parsed/analyzed/executes table and 13 linked
sub-issues -- a better version of any OOP-gap issue we'd have filed
ourselves, including things neither of us had found (`VAR_INST`/
`VAR_STAT` not parsed -- #1425; TwinCAT `<Property>` XML elements
silently discarded -- #1418; `CLASS`/`NAMESPACE` -- #1429/#1430). No new
OOP issue filed; #1434 already covers that ground.

Outside OOP, confirmed two genuine, previously-unfiled, high-impact
gaps (each a hard P0002, verified empirically, not doc-inferred) and
filed them, matching the existing #1419-#1430 one-construct-per-issue
style:

- **[#1679](https://github.com/ironplc/ironplc/issues/1679)** --
  `VAR PERSISTENT` is not parsed at all (no token, no
  `DeclarationQualifier` variant). Not mentioned in
  `beckhoff-twincat-dialect.md`. Standard mechanism for values
  surviving a reload/reboot; used constantly in real projects.
- **[#1680](https://github.com/ironplc/ironplc/issues/1680)** -- `S=`/
  `R=` set/reset assignment operators are not parsed. Common idiom for
  edge-latched booleans. Suggested following the existing `REF=`
  precedent (`ref_bind_op()` in `parser.rs:1163`) rather than a new
  pattern.

Lower-traffic gaps found but not filed (judgment call, revisit if they
become relevant): `UNION`/`END_UNION`, bare `CONTINUE` in loops,
`LTIME` sub-millisecond literal suffixes (`ns`/`us` -- only `ms`
currently parses, which defeats `LTIME`'s point). Also noted: the
design doc itself has stale claims in both directions (undersells
things that already work, like enum underlying types and `REF=`) --
already tracked by open issue #1498, not re-filed.

Nothing implemented this round -- audit and issue-filing only, no code
changes, `twincat-dev` unchanged except this entry.

## 2026-09-07: PR #1625 merged; PR #1666 opened -- real .TcIO interface fixture (#1428)

garretfick merged #1625 himself directly (two merge-commits resolving
conflicts against `main`, no review comments) -- `oop.st` and its golden
pair are now on upstream `main` as `c8d7d4e5`. Synced `twincat-dev` to
the post-merge `main` (32 commits, clean merge, full CI green), pushed.

Checked #1428's remaining items for a second independently-doable piece:
item 2 asks for a real `.TcPOU` *and* `.TcIO` fixture (not inline XML).
The `.TcPOU` half turned out to already be done -- garretfick's own PR
#1452 added `twincat_method_solution/.../FB_Motor.TcPOU` with sibling
`<Method>` elements. The `.TcIO` half (Beckhoff's file type for a
standalone `INTERFACE`, the `<Itf>` element) had zero real-file
coverage: only inline XML string literals in
`sources/src/parsers/twincat_parser/tests.rs`. No open PR touched it.

Wrote and committed a plan
(`specs/plans/2026-09-07-twincat-tcio-interface-fixture.md`), then
implementing it surfaced something the plan hadn't accounted for:
`analyzer/src/rule_unsupported_extension.rs` unconditionally flags
`INTERFACE` and `IMPLEMENTS` as P9999 regardless of dialect -- interface
dispatch is a later ADR-0041 phase, not built yet. A happy-path
`check --dialect twincat` test can never pass against real
`INTERFACE`/`IMPLEMENTS` content today. Updated the plan in place and
wrote the test as a negative assertion instead (`ironplcc check` fails
with exactly the two expected P9999 diagnostics, at the right files) --
this still proves the actual gap (the `.TcIO` file is discovered,
parsed, and position-mapped correctly through the real CLI pipeline),
just not via a green `check`.

Added `ironplc-cli/resources/test/twincat_interface_solution/` (a
`.sln`/`.tsproj`/`.plcproj` scaffold, `I_Drivable.TcIO`, `FB_Axis.TcPOU`
implementing it, `MAIN.TcPOU`) and
`check_when_twincat_solution_declares_interface_then_p9999` in
`ironplc-cli/tests/cli.rs`. Full CI green
(`cd compiler && just`, `cd specs && just`). Plan removed before
opening the PR. Opened
**[#1666](https://github.com/ironplc/ironplc/pull/1666)** against
upstream `main` from `feature/twincat-tcio-interface-fixture`, and
merged the same commits into `twincat-dev` (clean, no conflicts).

Once interface dispatch actually lands, this test's assertions should
flip from failure to success.

## 2026-09-04: PR #1625 opened -- shared OOP corpus fixture (#1428)

Opened **[#1625](https://github.com/ironplc/ironplc/pull/1625)**
against upstream `main`, from `feature/oop-shared-corpus-fixture`:
adds `compiler/resources/test/oop.st`, one shared fixture covering the
already-shipped OOP surface (`INTERFACE`/`EXTENDS`, multi-interface
`IMPLEMENTS`, `ABSTRACT` FB, `METHOD` declarations, method calls,
`THIS^`/`SUPER^` field/method access and subscript), registered as a
new golden-pair case in `plc2plc/src/tests/corpus.rs`. Plan written and
committed first (`specs/plans/2026-09-04-oop-shared-corpus-fixture.md`,
`d3570868`), removed before the PR per the branch workflow. First draft
of the fixture was narrower than intended -- caught before opening the
PR (Tim asked "that's a pretty small test file, intentional?") and
expanded to also cover `THIS^` calling a method, `SUPER^` reading a
field, multi-interface `IMPLEMENTS`, and a subscript through `THIS^`,
none of which the first draft had even though each already round-trips
individually elsewhere. Full `just` CI clean throughout.

Verified clean before starting: #1428 itself still open/unassigned/
0 comments since filing; none of garretfick's currently-open PRs touch
plc2plc, the parser test files, or the shared corpus; recent commit
history on those exact files is all unrelated. Deliberately does not
touch `PROPERTY`, `INTERFACE` bodies, or access-specifier syntax --
all still unparsed (#1419-#1424) and still his active lane.

Also merged the branch into `twincat-dev` (`15170359`) per the usual
practice of carrying work here whether or not the upstream PR has
merged yet.

**Correction to this session's own initial recommendation**: originally
proposed picking up #1428's "enforce round-trip re-parsing everywhere"
item as the independent piece to work on -- turned out to already be
closed, via PR #1417, merged 2026-08-23 (same day #1428 was filed).
Should have checked before recommending it; caught and corrected before
any implementation started, pivoted to the fixture-gap item instead.

## 2026-09-04: routine sync to `main`, no conflicts

8 commits, all garretfick's own work (constant-range diagnostics,
function-form built-ins for AND/OR/XOR/NOT, single-PROGRAM
enforcement, symbol-order preservation) -- nothing touching
TwinCAT/OOP files or the test files this branch is about to add
fixtures to. Clean merge, no conflicts (`f48090dd`). Full `just` CI
clean.

Also settled on the next independent piece of work: issue #1428
("no OOP fixtures in any corpus or golden set") turned out to be
mostly already closed -- PR #1417 (merged 2026-08-23, same day #1428
was filed) already added round-trip re-parse enforcement to the
plc2plc golden corpus, which was the item recommended here initially.
What's still open: `compiler/resources/test/` (40 shared `.st`
fixtures) and `plc2plc/src/tests/corpus.rs`'s golden-pair list (17
cases) have no OOP entry -- the existing OOP coverage
(`methods.rs`/`fb_inheritance.rs`/`this_super.rs` in both `parser`
and `plc2plc`) is all inline per-file Rust string literals, hand-
duplicated between the two crates rather than sharing one canonical
source. Plan: add `compiler/resources/test/oop.st` covering the
already-shipped, stable OOP surface (EXTENDS/IMPLEMENTS/INTERFACE,
ABSTRACT FB, METHOD declarations, method calls, THIS^/SUPER^) and
register it in plc2plc's golden corpus. Deliberately does not touch
PROPERTY/INTERFACE-body/access-specifier grammar, which is still
garretfick's active, unfinished lane (#1419-1424).

## 2026-09-02: routine sync to `main`, no conflicts

20 commits, all garretfick's own bug-fixing sweep (constant-range
checks, install.sh, `--dump-vars`, discovery docs, steering-doc
reorg, etc.) -- nothing TwinCAT/OOP-specific. Clean merge, no
conflicts (`869efe16`). Full `just` CI clean (compile, coverage
≥85%, clippy, fmt, dupes).

Checked issue #1199 and thusser's PRs/assigned issues while here:
no new activity since the 2026-08-24 comment quoted below; no open
PRs, nothing assigned. Nothing pending for us right now.

## 2026-08-31: PR #1362 merged via #1449; `twincat-dev` synced to `main`

PR #1362 is **closed**, superseded by garretfick's own **PR #1449**
(merged 2026-08-28, `a860646a`). Same three commits (original
authorship preserved), rebased onto a fresh `main` with conflicts
resolved on his end -- including the exact `effect_of`/`METHOD_CALL`
gap the 2026-08-24 entry below predicted whoever rebased #1362 would
hit again. He also added four verifier tests, a disassembler test and
arm, and updated `specs/design/bytecode-instruction-set.md`. Our
METHOD-call codegen (including the void-`RETURN` stack-leak fix) is
now on `main`, out of our hands.

Synced `twincat-dev` to `main` (44 commits: our merge conflicted, since
`main` now carries #1449's own version of everything twincat-dev's
prior sync had improvised locally). Conflicts and resolutions:
- **`compile_method.rs`** (add/add): took `main`'s version wholesale --
  it's a strict superset, additionally fixing a method-local variable
  leak between sibling methods (#1439) and binding a method's own name
  to its return slot (`GetSpeed := speed` pattern), neither of which
  `twincat-dev`'s version had.
- **`compile_stmt.rs`**: same `MethodCall.receiver` match as before;
  took `main`'s wording (`self_ref.span()` instead of `call.span()` for
  the `SelfRef` diagnostic -- more precise).
- **`compile.rs` / `compile_fn.rs`**: trivial -- `main` added a
  `struct_array_vars` field to `SavedFbScope` (top-level `ARRAY OF
  <struct>`, #1415, unrelated to OOP) that our snapshot/restore code
  didn't know about yet; wired it through. Also a stray constant-pool
  population block that `main`'s optimizer refactor had relocated
  elsewhere in the same file -- dropped our copy at the old location.
- **`opcode.rs`** (whole-file rewrite conflict): `main` replaced the
  old per-opcode `pub const` declarations with a macro-generated table
  (from the #1446 container-viewer work), and it already carries
  `METHOD_CALL` fully wired through the new system. Took `main`'s
  version wholesale.
- **`end_to_end_methods.rs`** (add/add): no real conflict, just two
  extra upstream tests appended after ours (own-name assignment,
  method-local shadowing a field) -- kept both, all 7 tests unique.
- Deleted `specs/plans/2026-08-12-oop-method-declarations-static-dispatch.md`
  per `main`'s new policy (adopted since our last sync) that plans are
  deleted before merge, not carried forward.

**One bug introduced by the merge itself, caught before pushing**: the
auto-merge (no conflict reported, so no manual review) left *two*
`METHOD_CALL` arms in `verify.rs`'s `effect_of` match -- our old one
from the 2026-08-24 fix below, and #1449's own version, both landing
via clean recursive merge since neither textually overlapped the
other's insertion point. Rust caught it only as an `unreachable_patterns`
warning, not a build failure. Removed the dead (ours) arm, kept #1449's
(uses a cleaner `method_return_depth` helper). Committed separately
(`f5264b44`) since it was missed in the merge commit itself -- the fix
was made in the working tree before running CI but never `git add`ed,
so the merge commit as committed still had the duplicate; caught by
`git status` showing an unstaged diff afterward, not by CI.

Full `just` CI clean after both commits (compile, coverage ≥85%,
clippy, fmt, dupes, plan-citations).

Checked issue #1199 and open TwinCAT/OOP issues while here: no new
comment since the 2026-08-24 one quoted below. Garretfick has opened
~15 new parsing-defect issues since then (#1418-#1433 range) plus
#1467 (STRING/WSTRING method-return `Diagnostic::todo`, formalizing a
known limitation) -- all his own, none assigned to us, consistent with
"refuse codegen until parsing is correct." Nothing of ours pending
review; no open PRs.

## 2026-08-24: void-METHOD RETURN stack leak fixed; synced to `main` again

garretfick flagged a real bug on PR #1362 (posted 2026-08-21, via Claude
Code on his end): `RETURN;` inside a void `METHOD` compiled to a
value-pushing `RET` instead of `RET_VOID`, because
`compile_method.rs` set `CurrentFunctionReturn::Scalar` unconditionally
regardless of whether the method had a return type. The call site only
pops the return slot `if has_return_value`, so the leaked value
(`fb_ref`) accumulates on the VM's never-reset operand stack across scan
rounds and eventually traps `StackOverflow` far from the real cause.
Fixed with a one-liner (`has_return_value.then_some(...)`); added a
regression test that calls a void method with an early `RETURN;` in a
loop within one scan round, and confirmed it reproduces the trap on the
unfixed code. Pushed to both `twincat-dev` and PR #1362's branch; full
CI clean.

Also on issue #1199, garretfick said he's deliberately not reviewing
any codegen PRs (including #1362) until parsing defects he's found are
fixed first -- "better to refuse codegen than generate the wrong code."
So #1362 is parked on his end for now; don't keep re-poking it.

Separately pulled `main` into `twincat-dev` (15 commits, incl.
THIS^/SUPER^ parsing under the same ADR-0041, and a new
compile-time operand-stack-balance verifier in
`container/src/verify.rs`, #1394). One real merge conflict in
`compile_stmt.rs`: main had stubbed `MethodCall` codegen as
`Diagnostic::todo_with_span` (declarations-only slice); kept our real
`compile_method_call` implementation. Two follow-up fixes needed after
resolving it:
- `MethodCall.instance: Id` was renamed to `receiver: MethodReceiver`
  upstream (to support THIS^/SUPER^; the analyzer already rejects
  `SelfRef` receivers pre-codegen, tracked in #1406), and
  `Diagnostic::todo_with_span` dropped its `file!()`/`line!()` args for
  `#[track_caller]`. Updated all affected call sites.
- The new verifier's exhaustive `effect_of` match in
  `container/src/verify.rs` didn't know our `METHOD_CALL` opcode, so it
  fell into the same `UnknownOpcode` error a call to an undefined
  function would produce -- a confusing "not an assigned opcode" report
  even though the opcode *is* registered (`is_assigned` returned true
  when checked directly). Added a `METHOD_CALL` arm mirroring `CALL`,
  but since a method (unlike a `FUNCTION`) can be void, the push count
  can't use `CALL`'s fixed `RET_DEPTH` -- it's derived from whether the
  callee's bytecode ends in `RET` vs `RET_VOID`.

Note for whoever next rebases PR #1362 onto a fresh `main`: it will hit
this exact same `effect_of`/`METHOD_CALL` gap again, since the fix so
far only lives on `twincat-dev`'s own merge commit, not as something
upstream is aware needs adding when method codegen eventually lands
there.

Not rebasing/force-pushing #1362 itself right now, per garretfick's
"not reviewing codegen yet" note above -- would just be repeated churn.

## 2026-08-20: `twincat-dev` synced to `main` (v0.239.0)

Routine sync, no PR changes. Local `main` had fallen 26 commits behind;
fast-forwarded `57819df8 -> d8af5b80` (v0.239.0). Upstream had advanced
by exactly one commit since the last entry (`d8af5b80`, a CI version
bump touching only `Cargo.toml`/`Cargo.lock`/`package.json`/`docs/VERSION`
-- no source changes missed).

`twincat-dev` rebased onto the new tip per the standing playbook (old
tip archived, branch rebuilt on fresh `main`): the two twincat commits
(`a677c849` codegen, `d059fcbc` status doc) reapplied cleanly, zero
conflicts. Verified the codegen patch is byte-identical after rebase
(`git diff 82e17eb5 1ea861d0` == `git diff d8af5b80 a677c849`); only
version-bump files differ in the tree, as expected. Old tip preserved
as **`twincat-dev-archive-20260820`** (`23aac7c7`).

**Correction to an earlier session's audit**: the archive refs the
2026-08-16/17 entries mention *do* exist -- they're **tags**, not
branches (`refs/tags/twincat-dev-archive-20260816` -> `803c3865`,
`refs/tags/twincat-dev-archive-20260817` -> `f3526146`). The doc was
accurate; the earlier check had only looked at `git branch`, not
`git tag`.

Re-verified PR state against upstream while here: #1361 `CLOSED`,
#1386/#1378 `MERGED`, #1362 still `OPEN` + `MERGEABLE` with no review
decision yet. Fork `main` (thusser/ironplc) remains 133 commits behind
upstream -- expected, since the fork only hosts `twincat-dev` and opens
PRs upstream.

## 2026-08-20: per-file corpus re-check -- 48/166 pass (~29%)

Re-ran the standing per-file corpus check (`ironplcc check --dialect
twincat`, one file at a time) against all 8 real solutions under
`/home/husser/code/brotlib`, built from fresh `main` v0.239.0 + our
codegen commit (`feature/twincat-oop-method-codegen`).

**48/166 files pass clean (~29%)**, down from 57/176 (~32%) at the
2026-08-12 checkpoint. Caveat: the denominator changed (176 -> 166
files; brotlib is not a git repo, so the file-set drift can't be
diffed). First error code per failed file, vs 08-12:

| Code | 08-12 | Now | Trend |
|---|---|---|---|
| P0002 syntax | 49 | 35 | down -- parser accepts more |
| P2008 cross-file resolution | 27 | 41 | up |
| P9999 not-implemented-in-codegen | 19 | 18 | flat |
| P4038 non-constant initializer | 11 | 11 | flat |
| P4017 undeclared function | 8 | 8 primary / 36 occurrences | flat as primary, up as secondary |

Secondary codes also rose on the same files (not counted in the first
code per file): P4012 FB-not-in-scope 34 occurrences, P4007 undefined
var 29, P4008 const-without-init 18, P4017 36. This is exactly the mix
shift the 08-13 entry predicted -- more `instance.Method(args)` now
parses, but a chunk of it doesn't resolve against `EXTENDS`-inherited
members yet. Spot-checked representative failures; all genuine (e.g.
`FB_NUTATE.TcPOU` P0002 on `1/189474` in an array initializer,
`FB_CO_ABERRATION.TcPOU` P2008 on `FB_SUNPOS`/`FB_IAU2000B` types).

Per-solution pass: IAG50cm 22/50, BROTLib 20/57, AstroBROT 3/22, MONETN
1/10, HalfBROT 1/10, MONETS 1/4, MONETRoof 0/5, MONETcommon 0/8.

**Gap re-triage** (the six "Remaining gaps" items) -- **corrected
2026-08-20 after source-level verification** (the initial version of
this entry said items 1 and 2 were still present; that was wrong):

- **Item 1** (function-call case-sensitivity) -- **already fixed, long
  before this work started**: `FunctionEnvironment` stores lowercase
  keys with a dedicated test
  (`function_environment_get_when_case_insensitive_then_finds_function`,
  added in #436, 2026-02-06). The "not yet confirmed" caveat in the
  Remaining gaps section is stale and can be removed.
- **Item 2** (`^.` inside a structured/call-style initializer) --
  **already fixed** via `allow_struct_initializer_expressions`, which is
  enabled in the `twincat` dialect (`options.rs`; flag introduced in
  #1276). Verified with an isolated repro of the exact corpus pattern
  (`tonDelta : TON := (PT:= pCover^.Delta);` in an EXTENDS FB): checks
  clean, exit 0. The corpus file's failure on this line is a
  **per-file-check artifact**, not a gap: `pCover` is declared in the
  *base* class `FB_CoverState` (separate file), so single-file checking
  can't resolve it -- that's the known cross-file P2008 family, not
  initializer grammar.
- **Item 3** (`THIS^.Method()`) -- **genuinely still open, confirmed
  live in the corpus** (`FB_MonetCoverControl.TcPOU:116`:
  `THIS^._SendTelemetry();`). Isolated repro: `THIS^.field := x` parses
  but fails semantic (P4007, THIS undefined); `THIS^._CallMe()` fails
  to *parse* -- after `THIS^._Method` the grammar accepts
  `.`/`:=`/`REF`/`[`/`^`/newline but **not `(`**. This is a parse-level
  grammar + symbol-resolution gap, independent of the METHOD-call
  codegen in #1362 -- the one genuinely unblocked, corpus-confirmed
  item left. Candidate for its own small PR (parse-level only, no
  codegen, per the maintainer's no-stacking guidance).
- **Item 4** (external Beckhoff types) confirmed still present --
  `AXIS_REF`/`MC_Home` in IAG50cm and MONETN.
- **Item 6** (namespace-qualified identifiers): no real hits outside
  string literals (the `AUXILIARY.SENSOR[1].NAME`-style matches are
  quoted strings, not identifiers) -- still not in the private corpus.
- Item 5 unchanged (blocked on #1362's codegen landing).

Bottom line: nothing here changes the "wait on the maintainer" status
for #1362, but the gap list shrinks -- items 1 and 2 are closed, and
the remaining corpus-confirmed gaps are cross-file resolution
(P2008/P4012), external Beckhoff types (item 4), and the parse-level
`THIS^.Method()` (item 3).

## 2026-08-17: #1361 closed too -- superseded by garretfick's own #1386

garretfick closed [#1361](https://github.com/ironplc/ironplc/pull/1361)
himself: *"This was built on top of a change for project discovery which
I've taken a different direction. I merged something equivalent."*
Merged his own **[#1386](https://github.com/ironplc/ironplc/pull/1386)**
("Add METHOD declarations and static dispatch (ADR-0041 Phase 1)")
instead -- structurally and even textually identical to our #1361 (same
file list, same shared `call_assignment_check.rs` extraction, same
`MethodDeclaration` struct including our exact doc comments), codegen
explicitly deferred there too ("stub in compile_stmt.rs ... deferred to
follow-up slice") -- so #1362 (our codegen slice) is still the right next
piece, just needed rebasing onto his version instead of ours.

**Rebuild**: from fresh `origin/main` (now including #1386), cherry-picked
only the one real codegen commit from the old
`feature/twincat-oop-method-codegen` -- applied clean (two files
auto-merged, no manual conflict resolution). The pre-existing
`compile_stmt.rs` `MethodCall` stub #1386 added was correctly replaced by
our real implementation, not left duplicated. Full CI clean, all 4
`end_to_end_methods.rs` VM-execution tests pass unchanged. Force-pushed
over `feature/twincat-oop-method-codegen`; #1362 now `MERGEABLE`, PR
description updated to point at #1386 instead of the closed #1361.
`twincat-dev` reset to `main` + fast-forwarded again; old tip preserved
locally as `twincat-dev-archive-20260817`.

**#1361 itself needs no further action** -- fully superseded, nothing to
carry forward from it that isn't already in #1386.

## 2026-08-16: branch rebuilt from `main` again -- #1342 superseded

garretfick closed [#1342](https://github.com/ironplc/ironplc/pull/1342)
himself (not merged), superseded by his own
[#1378](https://github.com/ironplc/ironplc/pull/1378) -- rebased onto
`main` and went further than his review comments asked: the
`.plcproj` recursive-walk fallback is gone entirely, replaced by strict
manifest-chain resolution (`.sln` -> `.tsproj` -> `.plcproj`, or a bare
`.plcproj`; ambiguous/unreadable manifests are now a diagnostic, never a
silent heuristic). Merged to `main` 2026-08-16.

17 other commits also landed on `main` since the last sync (not audited
individually; notable ones: `#1332` codegen emit-macro refactor touching
`emit.rs`, `#1377` FB member-access type resolution, `#1381` compile
pipeline unification). This made #1361
(`feature/twincat-oop-method-declarations`) show a real merge conflict
against `main` for the first time (`mergeable: CONFLICTING`), since its
branch still carried the now-obsolete `.sln`/`.plcproj` split from the
old `twincat-dev`.

**Rebuild, same playbook as 2026-08-10**: identified the 7 commits on
`feature/twincat-oop-method-declarations` that are actually METHOD-work
(not the superseded `.sln` discovery commits underneath them), created
`feature/twincat-oop-method-declarations-v2` from fresh `origin/main`,
cherry-picked all 7 -- every one applied clean or auto-merged, zero
manual conflict resolution needed. Same for
`feature/twincat-oop-method-codegen` (1 commit on top). Full CI clean on
both. Force-pushed (`--force-with-lease`) over the original branch names
so PRs #1361 and #1362 updated in place rather than needing new PR
numbers -- both now show `mergeable: MERGEABLE`. Old `twincat-dev` tip
preserved locally as `twincat-dev-archive-20260816` (not pushed
anywhere). `twincat-dev` itself reset to `main` + fast-forwarded in the
rebuilt `feature/twincat-oop-method-codegen` (which already contains the
declarations work).

## 2026-08-13: duplication audit on #1361, per garretfick's general feedback

garretfick's follow-up comment on #1199 went beyond the specific
plc2plc test file he'd already flagged (fixed earlier today): *"I want
the tests to follow existing patterns to minimize duplicate code.
Claude is producing too much similar code which then becomes a
maintenance issue."* Audited the rest of the METHOD work:

- `parser/tests/methods.rs` and the analyzer rule's own tests already
  matched their closest sibling files' existing conventions (plain
  `#[test]` functions like `fb_inheritance.rs`; the `rule_ok_with!`/
  `rule_err1_with!` macros like every other rule test) -- no change
  needed there.
- Real duplication found: `rule_method_call_declared.rs`'s
  `check_assignments` and four small owner-lookup helpers were verbatim
  copies of `rule_function_block_invocation.rs`'s, with a comment
  explicitly justifying the copy as intentional ("duplicated rather than
  shared"). Extracted both into a new shared
  `analyzer/src/call_assignment_check.rs`; each rule now calls it with
  its own diagnostic label strings. Incidentally fixed an inconsistency
  in the FB-invocation rule's own mixed-args diagnostic (had different
  label text than its sibling branches; no test depended on the exact
  old text). Full CI clean, all 741 analyzer tests unchanged.

## 2026-08-13: pulled main (picks up #1360's discovery-abort fix)

A peer session working against a private TwinCAT corpus flagged that
`twincat-dev` was missing #1360 (merged to `origin/main` 2026-08-12
22:26 UTC) — confirmed directly (`278e1450` wasn't an ancestor). Effect
while missing: every whole-project check against a real solution
referencing a non-bundled vendor library (i.e. every real TwinCAT
solution) silently returned zero real diagnostics. Merged `origin/main`
into `twincat-dev` (also picks up #1339 cross-crate test-dedup and two
unrelated plan docs); no conflicts, full CI clean.

Same session's corpus re-check (with #1360 unmasking real diagnostics):
pass-rate headline unchanged at 69/173 (~40%) after today's METHOD/
EXTENDS work, but the error mix shifted -- fewer flat parse failures
(P0002 50→36), more EXTENDS-chain resolution failures (P2008 77→161)
and undeclared-function (P4017 45→65). Reads as: the parser now accepts
more `instance.Method(args)` syntax that used to be a flat parse
failure, but a chunk of it doesn't resolve against `EXTENDS`-inherited
members yet -- consistent with the known gap already noted below (derived
FB types don't get runtime storage for inherited fields, so codegen
can't support inherited-method calls yet either). Not diffed to
per-file/per-construct level.

## 2026-08-13: review feedback on #1342 and #1361

garretfick reviewed both open PRs. Addressed:

- **#1342** (`.sln` discovery): `discovery/mod.rs` had grown past the
  project's 1000-line module limit. Split into `discovery/sln.rs`
  (`.sln`/`.tsproj` resolution) and `discovery/plcproj.rs` (`.plcproj`
  parsing/merging, including the `Tc2_BuiltIns` implicit-library logic
  merged separately on `twincat-dev` in the meantime — required a real
  three-way merge, not just a rename, to avoid losing that). `mod.rs` now
  979 lines. Pure refactor, all 43 discovery tests pass unchanged.
- **#1361** (METHOD declarations): three real comments fixed — P4046.rst
  wrongly called OOP method syntax "the CODESYS/TwinCAT dialect
  extension" (it's IEC 61131-3 Edition 3, and "dialect extension" is a
  banned phrase per the glossary); `MethodDeclaration.edge_variables` got
  a doc comment explaining it's inherited for free from reusing the
  standard variable-declaration grammar (IEC 61131-3 §2.4.3), not a
  fabricated TwinCAT-specific capability; `plc2plc/src/tests/methods.rs`
  collapsed into one `#[rstest]` table matching `corpus.rs`'s existing
  shorthand. A fourth comment (on `discovery/mod.rs`) was #1342's diff
  surfacing through the PR stack, not something to fix in #1361 directly
  — already covered by the #1342 fix above.

No review yet on #1362 (codegen).

## 2026-08-12: OOP method declarations + codegen, slice 1 (ADR-0041 Phase 1)

Started ADR-0041 Phase 1 (static method/property dispatch), scoped as
two stacked PR-sized slices:

- [#1361](https://github.com/ironplc/ironplc/pull/1361) (open):
  `METHOD ... END_METHOD` declarations, `instance.Method(args)` call
  statements, and static-dispatch resolution across the `EXTENDS` chain
  (own methods first, then base, then base's base, ...), with a new
  diagnostic `P4046 MethodNotFound`.
- [#1362](https://github.com/ironplc/ironplc/pull/1362) (open, stacks on
  #1361): codegen. A method call now actually executes and mutates the
  FB instance's own persistent field — proven end-to-end via real VM
  execution (`codegen/tests/it/end_to_end_methods.rs`), not just
  opcode-level unit tests. New `METHOD_CALL` opcode reuses `FB_CALL`'s
  existing copy-in/copy-out machinery (confirmed by reading the VM:
  ADR-0021's flat variable table has no heap/pointers at all — each FB
  type shares one scratch region across instances).

Together: `ironplcc check` against real TwinCAT code using methods now
gets real diagnostics instead of a parse error, and `ironplcc compile` +
run actually executes method calls correctly.

**Not in either slice**: `THIS^`/`SUPER^`, `PROPERTY`, method calls in
expression position (statement-only for now), `.TcPOU` XML method wiring
(TwinCAT stores each method as a separate `<Method>` XML element; not
yet read), and — discovered while implementing codegen — **calling a
method reached only via `EXTENDS`** hits `Diagnostic::todo`: derived FB
types don't currently get runtime storage for inherited fields at all (a
separate, pre-existing gap in `EXTENDS` support, confirmed by checking
that `inherited_fields.rs` is used only for semantic name-duplication
checks, never to flatten storage onto the derived type). Full design and
remaining task list:
`specs/plans/2026-08-12-oop-method-declarations-static-dispatch.md`.

## 2026-08-12: pass-rate re-measured; found and fixed a discovery-abort bug

**Re-ran the per-file corpus check** (`ironplcc check --dialect twincat`
against every `.TcPOU`/`.TcGVL`/`.TcDUT`/`.TcIO` file across the 8 real
solutions, 176 files found vs. 173 at the last checkpoint): **57/176 pass
clean (~32%)**, up from 49/173 (~28%). Failure breakdown: `P0002` syntax
errors 49 (no single dominant new pattern; spot-checking 20 found a
recurring "bare identifier followed by `(` where `.`/`:=`/`REF`/`[` is
expected" shape in ~6 of them, plus qualified-enum-value initializers
like `E_TestState.IDLE` -- not triaged further), `P2008` cross-file
resolution 27 (structural, as before), `P9999` not-implemented-in-codegen
19, `P4038` non-constant initializer 11, `P4017` undeclared function 8,
small tail 5.

**Found and fixed a real regression while validating garretfick's
catch-up work** (separate from the above; affects whole-*project*
checking, not the per-file corpus numbers above, which don't hit
discovery/library resolution at all): `create_project` in
`ironplc-cli/src/cli.rs` dropped the entire built project on any
discovery-time diagnostic -- an unresolvable `.plcproj` entry, or (since
#1320) a `P6011` referenced-but-unbundled compatibility library -- before
ever running `project.semantic()`. Since IronPLC bundles only four
libraries so far, any real solution referencing a vendor library outside
that set (most of them -- visualization, motion control, IoT, ...) got
**zero analysis output**, just library-not-found noise, regardless of
real bugs in its own files. Verified directly against all 8 real
solutions here -- all 8 hit this. Fixed in
[#1360](https://github.com/ironplc/ironplc/pull/1360) (open, not yet
merged as of 2026-08-12): `create_project` now always runs the caller's
real work against whatever resolved, folding the discovery diagnostic
into the final result afterward instead of short-circuiting before it.
Verified before/after against `MONETN`: went from "28 `P6011`s, nothing
else" to "28 `P6011`s plus 22 real `P2008`/`P4012`/`P4007` diagnostics in
its own POUs."

Also closed [#1246](https://github.com/ironplc/ironplc/pull/1246)
(BOOL_TO_STRING/LREAL_TO_FMTSTR/ADR) -- all three now covered by the
library mechanism and the new `ADR()`/`POINTER TO` language feature,
both merged into `main`.

## 2026-08-11: Tc2_Math and Tc2_BuiltIns landed; MODABS PR closed

The maintainer landed the VM-intrinsics + bindings work he'd said he would
after library work landed, unblocking most of what was still open the day
before:

- **ADR-0042** ("library functions over compiler intrinsics", merged in
  #1340) formalizes the rule: library functions are the default; VM
  intrinsics (`BUILTIN` func_ids) are reserved for operations genuinely
  inexpressible in ST source.
- **`TRUNC_F64`/`MOD_F64`** VM builtins (#1345, merged) -- LREAL-preserving
  truncation/fmod, the primitives `TRUNC`/`MOD` can't express in source.
- **`Tc2_Math`** compatibility library (spec #1350, implementation #1351,
  both merged) -- `LTRUNC`, `LMOD`, `MODABS`, `FRAC`, implemented in ST,
  delegating to the two new intrinsics.
- **`Tc2_BuiltIns`** compatibility library (#1347, merged) -- `BOOL_TO_STRING`,
  **auto-activated** whenever a `.plcproj` is discovered (`REQ-CL-sources-008`,
  no manual `--library` flag needed) -- see `TWINCAT_IMPLICIT_LIBRARIES` /
  `append_implicit_references` in `discovery/mod.rs`.
- Merging `origin/main` into `twincat-dev` conflicted exactly where
  expected: `append_implicit_references` (new on `main`) needed wiring into
  the refactored `merge_plcproj_projects` (new on this branch, from the
  `.sln` discovery work) rather than the old inline `detect_twincat` body
  it was written against. Resolved by calling it at the same point (right
  before constructing the final `DiscoveredProject`) inside the refactored
  function. All 43 discovery tests pass post-merge; full CI passes.

**Verified locally**: `MODABS(-400.56, 360.0)` via `--library Tc2_Math`
matches #1218's own worked example (`319.44`), correctly gated (clean
`P4017` undeclared-function diagnostic without the flag). **Closed #1218**
as obsolete, same disposition as #1219 before it.

Per garretfick on #1199 (2026-08-11): *"I merged in Tc2_Math functions.
Remaining work is one string format and ADR. I have plans for both."*
`LREAL_TO_FMTSTR` and `ADR` (address-of operator) are still open --
`ADR`'s design doc (#1352) is up but not yet merged; plan (#1349) merged.

**Updated disposition, replacing the 2026-08-10 table below:**
- #1218 (MODABS) -- **closed** by us, superseded by `Tc2_Math`.
- #1246 (BOOL_TO_STRING/LREAL_TO_FMTSTR/ADR) -- still open. `BOOL_TO_STRING`
  now redundant (superseded by `Tc2_BuiltIns`, auto-activated). `LREAL_TO_FMTSTR`
  and `ADR` await the maintainer's in-progress work (#1352 design doc for ADR).
- #1342 (`.sln`/`.tsproj` discovery) -- still open, `MERGEABLE`, unreviewed.

## 2026-08-10: branch rebuilt from `main`

The previous `twincat-dev` had an entirely unrelated git history from
`main` (no common ancestor -- likely predates a history rewrite upstream)
and had fallen a full generation behind on some files: notably
`compiler/sources/src/discovery/mod.rs` there still predated the
multi-`.plcproj` sub-project merge (#1279) and the compatibility-library
mechanism (#1307), both long since merged into `main`.

**Reconciled against the issue tracker**: nearly everything from the old
stacked-branch list below is already in `main`, just merged under
different PR numbers than originally opened (some got closed as
superseded when their content landed through a different PR):

| Landed in `main` | | |
|---|---|---|
| #1207 pragma-skipping | #1208 recursive discovery | #1216 LSP multi-workspace merge |
| #1224 AND_THEN | #1239 multi-file merge determinism | #1241 reserved keywords as enum values |
| #1279 multi-`.plcproj` merge | #1280 UDINT<->DWORD widening | #1285 partial-resolution revert fix |
| #1288 DAP loop | #1301 OOP foundation (superseding #1247/#1287) | #1307 compatibility-library mechanism |

**Still genuinely open, unlanded:**
- [#1218](https://github.com/ironplc/ironplc/pull/1218) (MODABS) and
  [#1246](https://github.com/ironplc/ironplc/pull/1246)
  (BOOL_TO_STRING/LREAL_TO_FMTSTR/ADR) -- both blocked on the same
  VM-intrinsics design question asked on
  [#1199](https://github.com/ironplc/ironplc/issues/1199), unanswered as
  of 2026-08-10. See the architecture-change section below.
- [#1342](https://github.com/ironplc/ironplc/pull/1342) (`.sln` ->
  `.tsproj` -> `PrjFilePath` discovery, closes #1292) -- open, merged
  into `twincat-dev` directly since it's this session's own work.

So this rebuild is cheap: reset `twincat-dev` to `main`, then fast-forward
in the one branch with real unlanded code
(`feature/twincat-sln-tsproj-discovery`). The old `twincat-dev` tip is
preserved locally as `old-twincat-dev-archive` if anything from its
history needs to be dug up later (it is **not** pushed anywhere).

## Context

- Filed as [ironplc/ironplc#1199](https://github.com/ironplc/ironplc/issues/1199)
  ("TwinCAT vendor dialect support").
- Motivation: use IronPLC as a diagnostics backend for (1) an IntelliJ
  plugin for TwinCAT Structured Text, and (2) linting TwinCAT projects in CI
  without a Windows/TcXaeShell build agent.
- Baseline measurement from the issue: of 158 real `.TcPOU`/`.TcGVL`/`.TcDUT`
  files across 8 real TwinCAT projects, only 17 (~11%) parsed clean with
  `ironplcc check --dialect codesys` before this work started. Last
  measured checkpoint (2026-08-02, against a fork build with all PRs of
  the time applied): 49/173 (~28%), with the OOP `EXTENDS`/`IMPLEMENTS`
  gate (`P9004`, 46 files) as the single largest remaining bucket at that
  point -- since resolved by #1301's OOP foundation landing. Re-measured
  on 2026-08-20: 48/166 (~29%) per-file against fresh `main` v0.239.0 --
  see the 2026-08-20 corpus re-check entry above. Re-measured again
  2026-09-23 against `main` @ `4223ec06`: 117/174 (67.2%) parse with no
  `P0002` -- the dependency-independent measure -- while only 41/174
  (23.6%) are clean of all diagnostics, a figure dominated by unbundled
  sibling/vendor library interfaces rather than by compiler defects (see
  the 2026-09-23 entry).

## Architecture change: compiler-builtin registration rejected, replaced by compatibility libraries

Registering vendor constants/stdlib functions as compiler built-ins behind
a dialect flag (`allow_math_constants`, `allow_extended_math_functions`)
was rejected by the maintainer during review of PI (#1219) and
LTRUNC/LMOD/MODABS (#1217/#1218), on architectural grounds: dialect
(syntax) and library availability (which constants/functions exist) are
orthogonal, and a per-constant compiler flag doesn't scale.

The maintainer instead built a **compatibility library** mechanism, merged
as [#1307](https://github.com/ironplc/ironplc/pull/1307) (2026-08-04):
vendor libraries are reproduced as `.st` files shipped with the compiler
(`compiler/sources/resources/libs/<Name>/<version>/...`) and brought into
a compilation via a new `--library` flag, independent of `--dialect`.
`Tc2_System` (containing `PI`) is the first library shipped this way.

**Verified locally against `main` on 2026-08-10:**

```sh
ironplcc compile --dialect twincat --library Tc2_System \
  --output prog.iplc uses_pi.st
ironplcvm run prog.iplc --scans 1 --dump-vars -
```

- `PI` resolves in statement context (`circumference := 2.0 * PI * 10.0` ->
  `62.83185307179586`, matching the `tests/e2e/library/uses_pi.st` fixture).
- `PI` also resolves as a `VAR` initializer now (`d2r : LREAL := PI/180.0;`
  -> `0.017453292519943295`) -- this was the specific gap the old
  `allow_math_constants` approach never closed.
- Omitting `--library` produces a clean `P4038` diagnostic, not a bare
  undeclared-identifier error or silent misresolution.

**Disposition of the built-in-registration PRs, as of 2026-08-10:**
- #1219 (PI) -- **closed**, superseded by #1307.
- #1217 (LTRUNC/LMOD) -- **closed by the maintainer** (not merged), same
  objection.
- #1218 (MODABS) -- **open, CHANGES_REQUESTED.** Blocked on VM-intrinsic
  work the maintainer said would start after the library mechanism landed
  (LTRUNC/LMOD/MODABS need byte-code-level truncation, not just an
  ST-body library function). Asked on #1199 whether that intrinsic work
  is in progress and whether there's a tracking issue -- **unanswered as
  of 2026-08-10.**
- #1246 (BOOL_TO_STRING/LREAL_TO_FMTSTR/ADR) -- **open, not yet
  reviewed.** `BOOL_TO_STRING` is framed as core IEC 61131-3, likely
  unaffected. `LREAL_TO_FMTSTR` should migrate to the library mechanism
  like PI did. `ADR` doesn't fit the library-as-ST-body model at all
  (it's an address-of operator) -- asked on #1199 whether it should be a
  VM intrinsic or stay a `__`-prefixed compiler intrinsic like the
  existing `__SYSTEM_UP_TIME` -- **also unanswered as of 2026-08-10.**

**Implication for any remaining/future work**: before adding a new
`--allow-x` flag that registers a specific vendor constant or stdlib
function as a compiler built-in, check whether it should instead be a
`.st` compatibility library file under the `--library` mechanism. Pure
grammar/syntax additions (new keywords, new expression shapes) are
unaffected by this change.

## Remaining gaps (from the 2026-07-20 re-scan; items 1 and 2 re-verified 2026-08-20)

These were identified during the original private-corpus + 5-external-repo
survey and had not been re-triaged as of the last rebuild. Re-verify each
directly against real files before estimating cost -- the standing lesson
from this project (see "Key design decisions" below) is that file-count
rankings and construct names are not reliable cost estimates on their own.

1. **Undeclared function call, actually a case-sensitivity bug** (e.g.
   declared `SOME_FUNCTION`, called `some_function`) -- function-call
   resolution (`FunctionEnvironment`) not yet confirmed case-insensitive,
   unlike `TypeName`/`Id` lookups which already are.
   **CLOSED 2026-08-20**: `FunctionEnvironment` stores lowercase keys
   with a dedicated case-insensitive test since #436 (2026-02-06); the
   "not yet confirmed" caveat was stale.
2. **`^.` (deref + member access) inside a structured/call-style `VAR`
   initializer** -- e.g. `tonDelta : TON := (PT := pDevice^.Delta);`.
   Plain `:=` initializers already handle `^.` fine via `expression()`;
   this is specifically the structured/call-style initializer position.
   **CLOSED 2026-08-20**: supported via
   `allow_struct_initializer_expressions` (#1276), enabled in the
   `twincat` dialect; verified with an isolated repro of the exact
   corpus pattern (checks clean). Corpus failures on this line were a
   per-file-check artifact (base-class var in another file -> P2008
   cross-file family, see item 4), not initializer grammar.
3. **`THIS^.Method()`** -- calling a method via an explicit `THIS^`
   pointer-dereference. Unclear whether it needs its own grammar support
   or composes with the existing qualified-call-parsing work.
   **PARSING CLOSED 2026-08-24** by upstream #1403 (garretfick's own
   "THIS^ and SUPER^ parsing", ADR-0041 Phase 1), picked up here via
   today's `main` sync. Verified directly: `THIS^._SendTelemetry();`
   inside a FUNCTION_BLOCK now parses clean (no `P0002`), stopping only
   at semantic resolution (`P9999` "not yet resolved by IronPLC", from
   `rule_method_call_declared.rs`). What remains is not a separate
   parse fix: it is the OOP wall below (interfaces, dispatch, codegen).

   **Ownership corrected 2026-09-23.** The "mid-flight under him, don't
   start it" guidance this bullet used to carry is stale. As of
   2026-09-23 every open #1434 sub-issue is unassigned, has zero
   comments, and has seen no activity since filing (2026-08-23), and
   upstream has shipped no OOP commit since 2026-09-13. What he actually
   said -- 2026-08-24 ("I'm continuing on this work") and 2026-09-08
   ("I'd like to handle remaining issues one-by-one") -- is a statement
   of intent, not a live workstream. The "too much similar code" comment
   he made on 2026-08-13 was about test duplication on the METHOD PRs,
   and is now backed by the repo's own `dupes` check: a style constraint
   (match existing patterns, share helpers), not a ban on this area.
   Coordinate before starting -- a comment naming the piece costs one
   message -- but do not treat the area as off-limits.
4. **`P2008` remaining pieces**: genuinely external Beckhoff-library types
   with no source in the corpus (`MC_Home`, `AXIS_REF`, etc. --
   Motion/System libraries, not fixable without stub/declaration-only
   registration -- a much larger effort) and one same-project resolution
   gap that only reproduces in a private corpus not available here.
   **Re-confirmed present 2026-08-20** (`AXIS_REF`/`MC_Home` in IAG50cm
   and MONETN).
5. **Full OOP dispatch** (`METHOD`/`PROPERTY` bodies, access modifiers,
   inheritance *dispatch*, `THIS^`/`SUPER^`) -- #1301 landed the
   `EXTENDS`/`IMPLEMENTS`/`INTERFACE` foundation and field-inheritance
   resolution; what's still missing is real `METHOD` body
   parsing/dispatch/codegen. Big, multi-PR effort.
6. **Namespace-qualified identifiers** (`SysFile.ACCESS_MODE`,
   `EXTENDS TcUnit.FB_TestSuite`, `GVL.MaxCount` as an array bound) --
   not in the private test corpus at all (single-namespace project), but
   the single biggest gap found across 5 external public TwinCAT repos
   checked (82/491 files, ~17%). Worth revisiting for any future
   multi-namespace/library-style project.
   **Re-checked 2026-08-20**: still no real hits in the private corpus
   (matches were quoted strings, not identifiers).

## Key design decisions (apply to future work in this area too)

- **Dialect placement**: CODESYS/TwinCAT-shared vendor extensions go on the
  existing `Rusty`/`Codesys` dialects, not a new `BeckhoffTwinCAT` dialect --
  unless/until a construct is found that's genuinely TwinCAT-only and
  wouldn't make sense on plain CODESYS. So far nothing has required that split.
- **Keyword gating**: use the codebase's actual **demotion** pattern
  (`xform_demote_*.rs` -- always lex as the specific token, demote to
  `Identifier` when the flag is off), not a "promotion" pattern.
- **`VendorExtension` trait usage**: implement it unconditionally on a type
  even when that type isn't *always* an extension (e.g.
  `FunctionBlockDeclaration`); let `rule_unsupported_extension`'s visitor
  decide *when* to flag it (e.g. only when `extends`/`implements` is
  present). Reserve unconditional flagging for types that only exist when
  the extension is used (e.g. `InterfaceDeclaration`).
- **New `LibraryElementKind` variants are a bigger deal than new tokens.**
  Adding a token (like `Pragma`) only touches 1-2 exhaustive matches (LSP
  semantic highlighting). Adding a declaration variant (like
  `InterfaceDeclaration`) ripples through toposort, type/symbol
  registration, and needs a deliberate decision for codegen/renderer/MCP
  tools -- though it's usually smaller than it looks, since most of those
  sites use `if let`/wildcards, not exhaustive matches. `cargo build`
  surfaces the real exhaustive-match list precisely; don't try to
  enumerate it by hand in a plan.
- **Verify against real files before implementing**, not just before
  finishing. Checking a private local checkout of a real TwinCAT codebase
  *during* plan-writing, before any code is written, is cheaper than
  finding a gap after implementation -- this is how the `.sln`/`.tsproj`
  stale-duplicate bug (#1292/#1342) was confirmed real before writing any
  code, and how the `.TcIO` interface-file discovery was originally found.
- **A survey's file-count ranking is not a cost estimate.** `PI` looked
  like the cheapest, highest-leverage item on paper (18 files, "pure
  registration"). Testing the actual real-file *pattern* against the
  parser -- not just grepping for the construct's name -- revealed the
  true blocker (and eventual full redesign) was something else entirely.
- **"Normalize away early" for AST changes with a wide blast radius.** When
  a change would otherwise touch a type used in many places, check whether
  the codebase already has a "parsed-but-unresolved placeholder,
  normalized by a dedicated early pass" precedent to follow instead of
  changing the shared type directly.
- **Check ADRs before assuming a runtime-evaluated fix is viable.**
  ADR-0024 forced the initializer-expression design into "must fully
  constant-fold at compile time" rather than "defer to runtime" -- only
  discoverable from the ADR, not from the parser/AST alone.
- **In this `peg`-based grammar, "try A, fall back to B" only works if A
  *fails outright* on the fallback cases.** If A can *partially* match and
  return successfully, PEG's ordered choice locks in that match and never
  tries B. Parse via the more general rule unconditionally and dispatch on
  the *shape* of the result instead. Always run the full workspace test
  suite after such a change, not just tests for the new construct.
- **When a grammar rule silently fails to match and it's not obvious why,
  use `cargo build -p ironplc-cli --features trace`** (the `peg` crate's
  built-in tracing) before guessing -- it prints every rule attempt/match/
  fail to stderr with source position.
- **Dependency-graph edge direction conventions must be checked against a
  working example, not assumed from one arm's code.** Compare a new
  toposort visitor arm's edge direction against an existing,
  actually-exercised arm for the same relationship, not an
  existing-but-rarely-exercised one.

## How to resume from another computer

```sh
git clone git@github.com:thusser/ironplc.git
cd ironplc
git checkout twincat-dev
cd compiler && just   # should pass end-to-end
```

Read this file, then any linked plan docs in `specs/plans/` for full
design detail on specific pieces of work.
