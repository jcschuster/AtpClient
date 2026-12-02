# Changelog

All notable changes to AtpClient are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.5] - 2026-12-02

### Changed

- The shipped SystemOnTPTP snapshot is that of 2026-11-30: E and E-SAT are
  3.5.14 (were 3.5.1), ECNF and EGround are renamed E-CNF and E-Ground — so
  `"ECNF"` and `"EGround"` are now `{:error, {:unknown_system, name}}` — and
  the axiom selector E-Select is new.

## [0.8.4] - 2026-11-19

### Added

- `AtpClient.Result.formulae/1` reads, when the output has no `ListOf…` block,
  the region the system's SystemOnTPTP record names for its `ListOf…` dataform
  (`StartSoln` to `EndSoln`), so EGround's clauses are read.

## [0.8.3] - 2026-11-06

### Changed

- `{:tptp, "~> 0.3.1"}` (was `~> 0.2`). tptp 0.3 names a non-associative
  binary formula (`<=>`, `=>`, …) `:fof_binary_pair` / `:tff_binary_pair`;
  `AtpClient.Interpretation` reads those for the `<=>` mappings of FiRoles
  models (Paradox).

## [0.8.2] - 2026-11-06

### Fixed

- `AtpClient.SystemOnTptp.Systems` no longer answers from the shipped
  snapshot while the startup refresh is still running: under
  `auto_refresh: true` reads wait for it for up to `:sotptp,
:refresh_wait_ms` (new, default 30 s), then answer from the snapshot while
  the refresh carries on in the background. An exception in the refresh is
  logged and keeps the snapshot instead of crashing the server. `Systems` is
  now a `GenServer`; its fetch runs under the new `AtpClient.TaskSupervisor`.

### Changed

- The README, `CITATION.cff` and the Hex package metadata name the concept DOI
  (`10.5281/zenodo.21839441`), which resolves to the latest release, instead of
  the DOI of 0.6.2; `scripts/check_versions.exs` checks that every DOI mention
  is the concept DOI. `CITATION.cff` links the Hex package and
  `https://hexdocs.pm/atp_client`.
- Repository: badges, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`,
  issue and pull-request templates, Dependabot, an OpenSSF Scorecard workflow,
  and every action pinned by commit.

### Removed

- `external/starexec-containerised` and `.start_claudeman.sh`: the StarExec
  used for development is the sidecar of the claude-env container (`CLAUDE.md`).

## [0.8.1] - 2026-10-15

### Fixed

- The SystemOnTPTP snapshot (`priv/system_on_tptp/systems.json`) and the
  capability overrides (`overrides.json`) are compiled into
  `AtpClient.SystemOnTptp.Systems` and `AtpClient.System` rather than read from
  `priv/` at runtime, so an escript (AtpMcp), which does not package `priv/`,
  starts with the shipped systems instead of none. `Systems.decode_snapshot/1`
  is new; `snapshot_path/0` and `read_snapshot/1` remain for the Mix tasks.

## [0.8.0] - 2026-10-14

### Breaking

- **`AtpClient.Problem` is `AtpClient.Input`** (R1): same two functions, same
  implementations, plus `Tptp.Derivation` and `AtpClient.Interpretation`.
  `AtpClient.Problem` remains for 0.8 as a deprecated protocol whose single
  implementation delegates to `AtpClient.Input`, and is removed in 0.9. A
  third-party `AtpClient.Problem` implementation is no longer read by any
  backend: implement `AtpClient.Input` instead. Every `@spec` says `Input.t()`.
- **`SystemOnTptp.Provers` is `SystemOnTptp.Systems`** (R9), holding
  `AtpClient.System` records rather than identifiers. `get_systems_list/0`,
  `refresh_systems_list/1` and the hand-written `@excluded_systems` list are
  gone: `Systems.refresh/1` is the refresh, and a system's capabilities say
  what it is for. `SystemOnTptp.list_provers/0` is deprecated in favour of
  `SystemOnTptp.systems(capability: :prove)`.
- **The agent always starts**, from the snapshot shipped in
  `priv/system_on_tptp/systems.json`, so `resolve/2` checks names against it
  even with `auto_refresh: false`; `auto_refresh` now only controls the
  background refresh. The 15 s blocking wait on the first call is gone.
- `t:AtpClient.Result.evidence/0` gains `{:tstp, key}` and `{:system_info, key}`.
- In the raw reply shape, `query_selected_systems/3` names a section by the
  `<sys>` of `% RESULT: <p> - <sys> says …`, not by a `% File :` line.
- `SystemOnTptp.verify/1` checks reachability with a `ListSystems` request and
  no longer replaces the loaded systems.
- `AtpClient.Verdict` reads the SZS status line outside output blocks only: a
  status line inside a block is the block's data (ECNF prints `SZS status
Unknown` inside its `ListOfCNF`). A `says` summary is read from the last
  `% RESULT:` line before any other `says`.
- **Prover-specific patterns are read for their own system only.**
  `AtpClient.Verdict.patterns/0` returns the table grouped by system (`%{names,
binaries, patterns}`), and `patterns/1` gives the messages for one system —
  by SystemOnTPTP identifier or name, or LocalExec binary. Alt-Ergo's
  `": Unknown"` no longer reads SystemOnTPTP's `ERROR: Unknown procedure` as a
  verdict for E. A system no group claims gets none; only output read with no
  system at all (or StarExec without `:system`) gets every group's.
  `interpret/3` takes `:system_name` for when `:system` does not name the
  system; `LocalExec`'s `:system` sets it, and `StarExec.prove/3` takes a new
  `:system` option.

### Added

- **Readings on `AtpClient.Result`** (R2): `derivation/1` (a
  `Tptp.Derivation`, from the TSTP solution region or the first proof block;
  `{:error, {:invalid_derivation, diagnostics}}` only for error diagnostics),
  `interpretation/1` (an `AtpClient.Interpretation`), `formulae/1` (the
  `ListOf…` block a transformation tool returns, `ListOfCNF` and the other
  names outside the ontology included). `proof/1` stays as the thin reading.
  `blocks` are read by `Tptp.Szs.blocks/2` with StarExec's prefix removed for
  StarExec results.
- **`AtpClient.Interpretation`** (R3): one structure for a finite model,
  Herbrand model or Nitpick counterexample, read by
  `AtpClient.Interpretation.Standard` (Mace4), `VampireFmb`, `FiRoles`
  (Paradox) or as a saturation, chosen by what the file contains.
  `to_tptp/1` prints the standard form, which `Standard` reads back into equal
  tables. Elements are named without their quotes, so every dialect names them
  alike.
- **`AtpClient.Isabelle.Nitpick`** (R4) reads Nitpick's default output; every
  Isabelle result whose verdict is Nitpick's carries the message in
  `details.nitpick`, and `Result.interpretation/1` reads it.
- **Both SystemOnTPTP reply shapes** (R5). `AtpClient.SystemOnTptp.Reply.sections/1`
  splits a reply into `[{system_id, text}]` for the TSTP shape (`X2TPTP=-S`,
  still the default) and the raw shape; `read_section/2` reads one, with the
  `Tptp.Tstp.Solution` in `details.tstp` and the header's `Result` as the
  status when the archived output holds none. `:x2tptp` is a per-call and
  configurable option.
- **Problem and solution tools** (R6): `SystemOnTptp.process_problem/3`
  (SystemB4TPTP) and `process_solution/3` (SystemOnTSTP), and
  `AtpClient.verify/2`, which sends a derivation to GDV or an interpretation to
  AGMV (`with:` picks another). Every entry point checks the system's
  interfaces first: `{:error, {:not_offered, id, interface}}`.
- **The system's own patterns** (R6): `AtpClient.Verdict.interpret/3` takes
  `solved:` and `gave_up:` — a system's SystemInfo patterns — and reads a status
  word outside the ontology (`Verified`, which AGMV's record maps
  `VerifiedGood` to) or output with no SZS line (`successfully checked`,
  Dedukti's) through them, as `{:system_info, key}`. Neither reply has been
  observed live yet; the patterns are the records' own.
  SystemOnTPTP passes them for every system it knows; `LocalExec` takes
  `system: "AGMV"`.
- **`AtpClient.System` and `SystemOnTptp.SystemInfo`** (R7): the SystemInfo
  report parsed into records — interfaces, listings, SPCs, `Solved` and
  `StartSoln` patterns — with every word outside the known sets kept as text
  in `raw`. `GaveUp` is read as `Word = pattern` pairs like `Solved`, into
  `raw.gave_up`.
- **Capabilities** (R8): `AtpClient.System.capabilities/1` derives `:prove`,
  `:find_model`, `:verify`, `:transform`, `:check`, `:import` from the
  record's fields, falls back to `UserNote` keywords (`:inspect` and
  `:verify_model` come from keywords only: a viewer, a summariser and a
  converter on SystemOnTSTP have the same record), and takes
  `priv/system_on_tptp/overrides.json` (keyed by system name, each entry with
  its `reason` and `since`) over both. The file starts with 23 entries, one
  per system the 2026-10-14 report cannot classify by its fields.
  `SystemOnTptp.systems/1` filters by `capability:`, `interface:`, `dialect:`,
  `spc:`, `name:`.
- **Dialects**: `AtpClient.System.dialects/1` reads the record's `SPCs` into
  `t:Tptp.Query.dialect/0` values, each with the other components of its SPC
  word as written: E is `[th0: ["NAR"], tx0: ["NAR"], tf0: ["NAR"], fof: [],
cnf: []]`, so TH0, TX0 and TF0 only without arithmetic (`NAR`; `ARI` is
  with). A word applies to a problem whose SPC has all of its components,
  which is how SystemOnTPTP's `RecommendSystems` matches them. `nil` when the
  record gives no SPCs (29 of the 174 systems of 2026-10-14, mostly tools).
  The families `THF`, `TFF`, `TXF` and `NTF` stand for their forms; NX0/NX1
  read as `:nxf` and NH0/NH1 as `:nhf`, as `Tptp.Query` names them.
  `systems(dialect: d)` keeps the systems whose SPCs name `d`, so a problem's
  `Tptp.Analysis.dialect/1` picks the systems that take it; the other
  components are not checked, since a problem's dialect does not say whether
  it uses arithmetic.
- **Snapshot and tasks** (R9): `mix atp_client.systems.refresh` writes
  `systems.json` and `SYSTEMS.md`; `mix atp_client.systems.audit [--strict]`
  prints what needs attention, including an SPC word of a form `dialects/1`
  does not read (`AtpClient.System.unread_spcs/1`), so a new TPTP form does not
  drop out of the systems' dialects unnoticed. `Systems.snapshot_age/0` says
  when what is loaded was generated.
- **Nightly workflow** (R10): `.github/workflows/systems.yml` refreshes the
  snapshot, opens or updates the `systems/refresh` pull request titled with
  the delta, and fails when the audit finds something.
- **CI and release workflows.** `.github/workflows/ci.yml` checks formatting,
  warnings, Credo, docs, the Hex package and Dialyzer, and runs the suite on
  the `.tool-versions` toolchain and on OTP 29 with Elixir 1.20, and the
  `:local_prover` tests against E 3.5.1 built from source. `live.yml` runs the
  `:sotptp_live` and `:isabelle_server` tests weekly and on demand.
  `release.yml`, on a `v*` tag, checks the version mentions, publishes to Hex
  through Hex's trusted publishing once a reviewer approves the `hex`
  environment, and drafts the GitHub release from this file. `scripts/check_versions.exs`
  checks that `mix.exs`, `CITATION.cff`, `.zenodo.json`, the latest section
  here and the `{:atp_client, …}` requirements in the README and examples
  agree.
- The test environment no longer refreshes the systems from tptp.org in the
  background (`config/config.exs`): the tests set the systems they need, and
  the agent holds the shipped snapshot.
- **Fixtures**: SystemOnTPTP replies in both shapes, the SystemInfo report of
  2026-10-14, models from Mace4, Paradox, Vampire, E and cvc5, GDV and ECNF
  replies, and two Nitpick payloads, under `test/fixtures/` with their
  provenance in `test/fixtures/README.md`.

- **Solver upload on StarExec.** `AtpClient.StarExec.upload_solver/4` posts
  a `.zip`/`.tar`/`.tgz` solver archive (a path, or `{file_name, bytes}`)
  to `/starexec/secure/upload/solvers` and returns the new solver's id, read
  from the redirect StarExec answers with; `:name`, `:description`,
  `:downloadable` and `:exec_type` set the form's fields.
  `solver_configurations/3` lists a solver's configurations as
  `[%{id, name}]` from the solver details page — StarExec's solver JSON
  omits them — so the `:solver_cfg_id` a job needs can be found without the
  web UI. Both endpoints are configurable (`:upload_solvers_path`,
  `:solver_details_path`).
- **Live StarExec tests.** `test/atp_client/star_exec_live_test.exs`
  (tag `:starexec_live`, excluded by default) uploads a one-script solver
  and runs a job against it on the instance named by `STAREXEC_URL`,
  `STAREXEC_USER` and `STAREXEC_PASS`.
- **Container.** `.claude/Containerfile` (from `claude-env init atpclient`)
  provides every backend locally: E 3.5.1 as `eprover` and `eprover-ho`,
  Vampire 5.1.0, Isabelle2025-2, AtpMcp, and a StarExec sidecar;
  `.claude/atp_mcp.exs` configures AtpMcp for it.

### Changed

- `{:tptp, "~> 0.2"}`. `Tptp.File`, `Tptp.Unit` and `Tptp.Szs.Ontology`
  values are part of AtpClient's API, so a project still on tptp 0.1 has to
  move with it.
- `{:isabelle_elixir, "~> 0.4"}`, relaxed from `~> 0.4.1`.

### Fixed

- **StarExec CSRF tokens.** `StarExec.login/1` now reads the session's token
  from the `csrf-token` meta tag of a secure page into `Session.csrf`, and
  `request/4` sends it as `X-CSRF-Token` on every request that is not a GET.
  Current StarExec builds answer a POST without it with a 403, which broke
  every upload, job creation and logout. `upload_benchmark/4` also accepts the
  `202` with JSON progress that these builds answer instead of the 302.
- The live tests for a bogus `:format` and `:transform` (`:sotptp_live`) record
  tptp.org as of 2026-10-14: a bogus transform still gives `ERROR: Formatter
did not create …`, now read as `{:unrecognized_output, body}` again; a bogus
  format, for a multi-line problem, runs the system on a truncated file and
  reads as `:unknown`.

## [0.7.2] - 2026-10-13

### Added

- **`:dirs` on Isabelle.** `AtpClient.Isabelle.open_session/1` (and every
  entry point that opens a session) takes `:dirs`, a list of directories
  forwarded as `dirs` to Isabelle's `session_start`, so `:session` can name a
  session defined outside the distribution. The paths are the server's view
  and are passed through verbatim; `config :atp_client, :isabelle, dirs: […]`
  sets a default, and `config_schema/0` lists it as a `:string_list` field.

## [0.7.1] - 2026-10-12

### Added

- **System names on SystemOnTPTP.** `query_system/3`,
  `query_selected_systems/3` and `:default_system` take a bare name
  (`"Vampire"`) as well as an identifier (`"Vampire---5.0.1"`); a name
  resolves to the latest version the deployment advertises, through
  `AtpClient.SystemOnTptp.Provers.resolve/2`, so callers are not tied to a
  version string that changes with the next deployment. The result's
  `system` names the version that ran. `Provers.systems/0` lists every
  advertised system, tools included; `Provers.name/1` is the name of an
  identifier.

### Changed

- `SystemOnTptp.query_selected_systems/3` and `query_all_systems/2` return
  one `{system, outcome}` per system given, in the order given, where
  `outcome` may now also be `{:error, {:unknown_system, name}}` or
  `{:error, :no_output}`.
- **`SystemOnTptp.query/2` works unconfigured:** `:default_system` has the
  library default `"E"`.
- `{:req, "~> 0.7"}`; the Finch pool is passed as `finch: [name: …]`, which
  removes the deprecation warning Req 0.7 logged for the bare pool name.

### Fixed

- `SystemOnTptp.query_selected_systems/3` lost systems. The form fields were
  collected in a map, so the systems went out sorted by name rather than in
  the order given, and SystemOnTPTP stops at the first system it does not
  know — `["E---3.5.1", "Vampire---5.0.1", "Nope---1"]` returned E alone.
  An unknown system is now reported as `{:error, {:unknown_system, name}}`
  and not submitted, the form keeps the caller's order, and a system the
  deployment returned no section for is `{:error, :no_output}` rather than
  missing from the list.

## [0.7.0] - 2026-10-11

The library now sits on [`tptp`](https://hex.pm/packages/tptp), which owns
the TPTP language — reading, linting, printing, the SZS ontology and the
status-line reader — leaving this library the transport to the provers.
Three things change for a caller: what a backend accepts, what it returns,
and where the diagnostics come from. The direct path is unchanged in cost:
a backend never parses what it sends.

Requires `{:tptp, "~> 0.1.3"}`, the first release whose SZS reader accepts
the framing systems print in practice (`#`, no `for <problem>`, StarExec's
elapsed-time prefix) and whose `Tptp.Span.offset/3` positions TPTP4X's
findings.

### Upgrading

- `{:ok, :theorem}` → `{:ok, %AtpClient.Result{status: :theorem}}`; match
  `{:ok, %{status: status}}` or read `result.status`.
- `raw: true` → read `result.output`.
- `AtpClient.ResultNormalization.interpret_result(output)` →
  `AtpClient.Verdict.interpret(output, backend)`.
- `AtpClient.Lint.analyze(source)` → `Tptp.analyze(source)` for the local
  pass, `Tptp.Analyzer.run_all(analysis, [AtpClient.Analyzer.Tptp4x])` for
  the remote one; positions are byte spans, rendered with
  `Tptp.Analysis.line_column/2`.
- `AtpClient.Isabelle.query_tptp(problem)` → `AtpClient.Isabelle.query(problem)`;
  the per-lemma list is `result.details.lemmas`, each `%{name, status}`.

### Added

- **`AtpClient.Problem`**, the protocol every `query/2` takes. A `binary()`
  is sent as it is, `iodata()` as given (a tree printed with
  `Tptp.Printer.Canonical.to_iodata/1`), a `Tptp.File` as the source it was
  read from, and a `Tptp.Unit` as its statements in textual-inclusion order,
  each a sub-binary of the file it came from. None of these copies the
  problem text. Another library can implement the protocol for its own
  representation without this one depending on it.
- **`AtpClient.Result`**, what every backend returns on `{:ok, _}`: the SZS
  `status` as a `Tptp.Szs.Ontology` value, the `evidence` it was read from
  (`:szs`, `{:pattern, text}` or `{:backend, module}`), the system's
  `output` verbatim, the delimited SZS output `blocks`, the `problem` and
  `comment` from the status line, the `backend` and `system`, and
  backend-specific `details`. `Result.proof/1` reads the first proof-family
  block as TPTP; `Result.success?/1` follows the ontology.
- **`AtpClient.Verdict`**, the reader behind every result: the SZS status
  line through `Tptp.Szs.status/1`, then SystemOnTPTP's `<system> says
<Value>` summary, then the prover-specific patterns for systems that print
  no SZS line. The pattern table is `patterns/0`.
- **`AtpClient.query/3`** and **`AtpClient.preflight/1`**. `preflight/1`
  reads and lints a problem with `Tptp.analyze/2` and rejects it on any
  error diagnostic; `query/3` runs it before a backend when passed
  `preflight: true`. No backend does this on its own.
- **`AtpClient.Analyzer.Tptp4x`**, TPTP4X on the SystemOnTPTP deployment as
  a `Tptp.Analyzer`, so an editor runs it alongside `Tptp.Lint` through
  `Tptp.Analyzer.run_all/3`. Findings are `Tptp.Diagnostic`s with byte
  spans on the analysed source, positioned by `Tptp.Span.offset/3`.
  `analyze/2` returns `[]` when the deployment cannot be reached; `check/2`
  returns the reason.
- **`AtpClient.LocalExec.query_file/2`** hands a path to the prover as it
  is: nothing is read or copied, and the prover resolves the file's
  `include` directives itself.
- **`AtpClient.Isabelle.Verdict`**, the classifier over Isabelle's messages,
  previously part of `ResultNormalization`.

### Changed

- **Every `query/2` returns `{:ok, %AtpClient.Result{}}`** in place of
  `{:ok, szs_status}`. Match `{:ok, %{status: :theorem}}` where
  `{:ok, :theorem}` was matched before. The `{:error, reason}` channel is
  unchanged in meaning: no status could be obtained.
- **Backends accept `AtpClient.Problem.t()`** in place of `String.t()`;
  `SystemOnTptp.query_system/3`, `query_selected_systems/3`,
  `query_all_systems/2`, `StarExec.prove/3`, `StarExec.upload_benchmark/4`,
  `Isabelle.prove_tptp/3` and `LocalExec.query/2` take one.
- **A status word outside the SZS ontology is `{:error,
{:unknown_szs_status, word}}`.** Previously it was converted to an atom
  with `String.to_atom/1`, creating atoms from prover output. The ontology's
  112 values cover every status a system can legitimately print.
- **The last status line in an output is the system's answer**, as
  `Tptp.Szs.status/1` reads it; previously the first match won. A system
  refining its answer prints the refinement afterwards.
- **`AtpClient.LocalExec`'s wall-clock kill** appends
  `Tptp.Szs.status_line(:timeout, nil, "wall-clock kill by
AtpClient.LocalExec")` to whatever the prover printed, so the result's
  `output` keeps the partial output and its `comment` says what happened.
  Previously the output was replaced by a line of the backend's own.
- **`AtpClient.Isabelle`** returns a `Result` from every proving call.
  `prove_theory/4` carries the `use_theories` payload in `details.payload`;
  `prove_lemmas/4`, `query_lemmas/3`, `prove_tptp/3` and `query/2` carry
  `[%{name: name, status: status}]` in `details.lemmas` and fold them into
  `status` weakest-link, as `query/2` did before. `query/2` now takes a
  problem and does what `query_tptp/2` did.
- `SystemOnTptp.query_selected_systems/3` and `query_all_systems/2` return
  `{system_id, {:ok, %Result{}} | {:error, failure}}` pairs.
- `LocalExec` is documented as invoking the prover via `Port.open/2`, which
  is what it has done since 0.3; the `System.cmd/3` wording was stale.

### Removed

- `AtpClient.ResultNormalization`. `interpret_result/1` is
  `AtpClient.Verdict.interpret/3`; `interpret_isabelle_result/1`,
  `per_lemma_results/3` and `extract_isabelle_text/1` are
  `AtpClient.Isabelle.Verdict.classify/1`, `per_lemma/3` and `text/1`.
- `AtpClient.Lint`, `AtpClient.Lint.Local`, `AtpClient.Lint.Tptp4x`,
  `AtpClient.Lint.Diagnostic`, `AtpClient.Lint.Symbol` and
  `AtpClient.Lint.Report`. The local pass is `Tptp.analyze/2`, which returns
  diagnostics, the symbol table and the dialect from one traversal; the
  remote pass is `AtpClient.Analyzer.Tptp4x`. The rule that skipped the
  remote pass when the local pass found an error is editor policy and lives
  with the editor: `Tptp.Diagnostic.any_errors?(analysis.diagnostics)`.
- The `:raw` option on every backend. The output is on every result as
  `output`.
- `AtpClient.Isabelle.query_tptp/2` (now `query/2`) and the deprecated
  three-arity `AtpClient.Isabelle.query/3` with its double-wrapped result.

## [0.6.2] - 2026-07-20

Point release that drops the compile-time `TPTP.thy` embed in favour of
`IsabelleClient.TPTP.source_text/0`, which shipped in `:isabelle_elixir`
0.4.1 and gives escript-packaged callers the same bytes without a
per-downstream workaround. No API changes.

### Changed

- **`:isabelle_elixir` constraint bumped to `~> 0.4.1`.** 0.4.1 fixed
  the escript-side `priv/` read that 0.6.1 papered over locally. The
  bump is the minimum needed for `IsabelleClient.TPTP.source_text/0`
  to exist.
- **`AtpClient.Isabelle.ensure_tptp_theory/1` now calls
  `IsabelleClient.TPTP.source_text/0`** instead of carrying the
  `TPTP.thy` bytes in an `@external_resource` module attribute. The
  upstream module reads its own bundled theory at compile time and
  exposes the string, so the bytes are still safe to read from an
  escript — atp_client no longer needs to duplicate the embed. Recompile
  behaviour on `TPTP.thy` changes now follows `:isabelle_elixir`'s
  build, not this library's.

Point release focused on making 0.6 escript-ready, adding editor-grade
option validation, and exposing the per-system flag overrides that
`SystemOnTPTPFormReply` has always accepted. Nothing about the backend
semantics, SZS ontology, or documented result shapes changes; the pieces
that could affect an existing caller are called out under **Changed**.

### Added

- **Per-system flag overrides on `AtpClient.SystemOnTptp`.**
  `query_system/3`, `query_selected_systems/3`, and (transitively)
  `query_all_systems/2` accept three new options that are emitted as the
  corresponding `Command___<sysid>`, `Format___<sysid>`, and
  `Transform___<sysid>` form fields on the SystemOnTPTPFormReply POST:

  - `:command` — override the per-system command line (e.g.
    `"run_E %s %d THM"`). **Note**: the public `tptp.org` deployment
    currently ignores this field and runs the default wrapper; the
    option is still transmitted for self-hosted SystemOnTPTP instances
    that honour it. Verified against
    `https://tptp.org/cgi-bin/SystemOnTPTPFormReply` at release time
    and locked in by `test/atp_client/system_on_tptp_live_test.exs`.
  - `:format` — override the input-format module (e.g. `"tptp:raw"`).
  - `:transform` — override the input-transformation stage (e.g.
    `"none"`).

  All three default to unset; when omitted, the SystemOnTPTP deployment
  picks its per-system default and existing behaviour is unchanged.

- **Live SystemOnTPTP smoke tests.**
  `test/atp_client/system_on_tptp_live_test.exs` (tagged `:sotptp_live`,
  excluded by default) pins the observed behaviour of the new overrides
  against `tptp.org`. Run with `mix test --include sotptp_live` when the
  wire contract needs re-verification.

### Fixed

- **Escript packaging of the bundled `TPTP.thy`.** `AtpClient.Isabelle`
  now reads `deps/isabelle_elixir/priv/isabelle/tptp/TPTP.thy` at
  atp_client compile time into a module attribute and writes those bytes
  from the beam. Mix escripts bundle only `ebin/` (the escript is a
  single zip file), so any runtime read against
  `Application.app_dir(:isabelle_elixir, "priv/...")` used to resolve
  _through_ the escript file and fail with `:enotdir` — visible as
  `{:error, {:tptp_thy_copy_failed, :enotdir}}` from every
  `prove_tptp/3` / `query_tptp/2` call in escript-packaged
  downstreams (notably `atp_mcp`). The compile-time embed removes the
  runtime filesystem dependency and requires no changes to
  `isabelle_elixir`. `@external_resource` keeps recompilation honest
  when the bundled `.thy` changes.

- **TPTP axioms are now passed to the injected proof method.**
  `AtpClient.Isabelle.inject_proof_method/2` prepends a
  `using <axiom_names>` clause when the isabellized theory contains
  `axiomatization where …` entries, so `sledgehammer` / `by auto` /
  `by metis` / … actually see the axioms of the input problem. Without
  this, TPTP problems whose conjecture depends on named axioms
  (i.e. almost all of them) surfaced as `:gave_up`.

- **`:isabelle_elixir`-independent TPTP theory loading.** As a
  consequence of the two fixes above, `AtpClient.Isabelle` no longer
  needs `isabelle_elixir` to release the pending `source_text/0`
  patch — the escript path works today against stock 0.4.0.

### Changed

- **Unknown option keys are now rejected at the entry point.** Every
  public function that takes a keyword-list `opts` argument
  (`query/2`, `query_system/3`, `query_selected_systems/3`,
  `query_all_systems/2`, `verify/1` on all four backends,
  `open_session/1`, `prove_theory/4`, `prove_lemmas/4`,
  `query_lemmas/3`, `prove_tptp/3`, `query_tptp/2` on Isabelle,
  `login/1`, `logout/2`, `get_job/3`, `get_job_output/3`,
  `create_job/3`, `upload_benchmark/4`, `list_space_benchmarks/3`,
  `wait_for_benchmark/4`, `prove/3`, `wait_for_job/3`,
  `delete_job/3` on StarExec, plus `AtpClient.Lint.analyze/2` /
  `check/2` and `AtpClient.Lint.Tptp4x.check/2`) now validates
  `opts` against a `NimbleOptions` schema before doing any work.

  Practically: a call that used to silently ignore an unknown key —
  e.g. `SystemOnTptp.query(problem, time_limit: 5)` (missing `_sec`
  suffix) — now raises `NimbleOptions.ValidationError` (an
  `ArgumentError` subclass) at the entry point. Documented option
  spellings and types are unchanged; only unknown keys and
  obviously-wrong value shapes are rejected. Two escape hatches remain:
  `AtpClient.StarExec.request/4` still passes any Req option through
  verbatim (documented escape hatch), and `AtpClient.LocalExec` only
  validates the _shape_ of `:args` (list-of-strings) — the flag
  contents are prover-specific and stay opaque.

  If you get a `NimbleOptions.ValidationError` after upgrading, check
  the option name against the current docstring; the schemas mirror
  the documented `## Options` sections.

- **`nimble_options ~> 1.1` is now a direct dependency.** It was
  already fetched transitively via Finch; it is now declared on the
  atp_client side too so the schemas above compile independently of
  the transitive graph.

### Docs

- **`AtpClient.Isabelle.query/2` — THF-only caveat.** The docstring now
  includes an admonition that the bundled `isabelle_elixir` release
  only processes THF cleanly through the isabellizer; FOF and CNF
  inputs are best routed through a different backend
  (`SystemOnTptp` / `LocalExec` / `StarExec`) until the isabellizer
  supports them.

- **`AtpClient.Isabelle.prove_tptp/3` — `:raw` option documented.** The
  Options section now explains that `:raw` is accepted for API symmetry
  with the other query-family functions but is ignored here: the
  per-lemma path returns a structured `[lemma_result()]`, not a payload
  map, and there is no useful raw body to surface.

- **Private `aggregate_lemma_results/1`** carries an inline comment
  explaining the empty-list → `{:ok, :gave_up}` collapse and the
  same THF-only caveat.

### Migration notes

For most callers 0.6.1 is a drop-in upgrade. Action is only needed if:

- **A previously-working call now raises `NimbleOptions.ValidationError`.**
  You are passing an unknown key (usually a typo). Check the current
  docstring's `## Options` section for the correct spelling; the schema
  mirrors it exactly.
- **You want to send prover flags to SystemOnTPTP.** Pass any of
  `:command`, `:format`, `:transform` on `query_system/3` /
  `query_selected_systems/3`. Note the `:command` caveat above for the
  public `tptp.org` deployment.

## [0.6.0] - 2026-07-15

Release focused on API polish and getting the surface area 1.0-ready. No
behavioural changes to the classifier or backend semantics — the SZS
ontology, cancellation contracts, and configuration layering are all
unchanged.

### Changed

- **`AtpClient.Isabelle.prove_theory/4` returns the single-wrapped
  `atp_result()` shape.** Non-raw mode used to double-wrap the classifier's
  verdict — `{:ok, {:ok, :theorem}}` — which contradicted the uniform
  `atp_result()` promise every other backend already met. Success now reads
  `{:ok, :theorem}`; failures still surface as `{:error, term()}`. Raw mode
  is unchanged (`{:ok, payload_map}`). See migration notes.
- **`AtpClient.ResultNormalization.interpret_isabelle_result/1` return
  typespec tightened from `atp_result()` to `{:ok, szs_status()}`.** The
  function never emitted `{:error, _}`; the outer failure branch was
  unreachable and forced callers to write dead code. Runtime behaviour is
  unchanged.
- **`AtpClient.StarExec.create_job/3` returns `{:ok, job_id()}`** instead
  of leaking `Req.Response.t()`. The 302 Location header is parsed for you
  and diagnostic info is preserved through
  `{:error, {:create_job_failed, %{status, message}}}` (with `message`
  carrying the StarExec `STATUS_MESSAGE_STRING` cookie when set) and
  `{:error, {:no_job_id, location}}` for the malformed-redirect case.
  Callers wanting the raw response can use `request/4` directly.
- **`AtpClient.StarExec.upload_benchmark/4` returns `{:ok, name}`** instead
  of `{:ok, %{name, status_id: nil | pos_integer}}`. Nobody used
  `:status_id`, and its nullability forced callers to nil-check on every
  path. `wait_for_benchmark/4` takes the name directly.
- **`AtpClient.StarExec.request/4` opts routing switched from a denylist
  to an allowlist.** Options passed through to `Req.request/1` are now
  drawn from an explicit `@req_pass_through_opts` allowlist derived from
  `Req.Steps.attach/1`. Adding a new StarExec-consumed option (e.g. a new
  `*_path`) no longer requires a companion edit to a deny list to prevent
  Req from rejecting it. No user-visible change for callers that pass
  documented options.
- **`AtpClient.Isabelle.Session.t/0` is now `@opaque` — dialyzer-enforced.**
  Struct fields (`:client`, `:owner`, `:config`) are internal wiring and
  not part of the public contract; their names and shapes may change
  across minor releases. Construct only via `open_session/1`, tear down
  via `close_session/1`. External callers that need the wrapped pids
  (typically for `Process.monitor/1` in a cancellation test) go through
  the newly exposed accessors on `AtpClient.Isabelle.Session`:
  `Session.client/1`, `Session.owner/1`, `Session.config/1`.

  Under the hood: opacity is achieved by routing every construction
  through `Session.new/3` and every field read through the accessors,
  so `AtpClient.Isabelle` (which lives outside the struct's defining
  module) no longer touches struct internals directly. Dialyzer now
  catches external `%Session{...}` construction handed to a
  `Session.t()`-typed function (`call_without_opaque`) and
  body-level destructuring of an opaque return
  (`%Session{client: _} = open_session(...)` → `opaque_match`).

### Deprecated

- **`AtpClient.Isabelle.query/3`** — kept working with the historical
  double-wrapped shape (`{:ok, {:ok, :theorem}}`) so callers that depend
  on it (in particular the code samples in the AtpClient paper) do not
  break. New code should use `prove_theory/4` with an open session,
  `query_lemmas/3`/`query_tptp/2` for single-shot theory/TPTP calls, or
  `query/2` (the `AtpClient.Backend` entry point).

### Removed

- **`AtpClient.LocalExec.resolve_binary/1`.** Was 100% overlap with
  `verify/1` — `verify` calls the same resolver internally. Callers that
  need the resolved path can use `System.find_executable/1` directly.
- **`AtpClient.Isabelle.lemma_specs/1` demoted to `@doc false`.** Still
  callable from tests, but no longer part of the documented API surface;
  it's an implementation detail of `prove_lemmas/4` / `prove_tptp/3`.

### Added

- **`AtpClient.Isabelle` — zero-config path documented.** When `isabelle`
  is on `$PATH` (or reachable via `ISABELLE_TOOL`), the bundled
  `:isabelle_elixir` package's `IsabelleClient.start_server/1` spins up a
  local server on demand — no manual server management needed. Reflected
  in the `AtpClient.Isabelle` moduledoc, `README.md`, and
  `examples/demo.livemd`.
- **`AtpClient.Backend` moduledoc — "Two error channels" section.**
  Explains the distinction between the classifier's `{:error, failure}`
  branch (from `atp_result()`) and transport / session errors (bare
  `{:error, term()}`), with a matching idiom.
- **Uniform `:raw` documentation across backends.** Each `query`-family
  function now documents the exact shape returned when `raw: true`
  (`{:ok, stdout_string}`, `{:ok, body_string}`, or `{:ok, payload_map}`
  depending on the backend).
- **Docs / examples audit.** `@doc` and `@spec` coverage now spans every
  public function; `Config.fetch/4`, `Config.fetch!/3`, and
  `Lint.Local.analyze/1` gained usable examples. `examples/demo.livemd`
  rewritten to cover all four backends including LocalExec (previously
  missing) and to use the zero-config Isabelle path; the redundant
  `examples/isabelle_tptp.livemd` was removed.

### Migration notes

For most callers the upgrade is a no-op — the deprecated `Isabelle.query/3`
still works, and only the following patterns need to change:

- If you match `{:ok, {:ok, status}}` against `Isabelle.prove_theory/4`
  results, drop one level of `:ok`:

      # Before
      {:ok, {:ok, :theorem}} = Isabelle.prove_theory(session, body, "T")

      # After
      {:ok, :theorem} = Isabelle.prove_theory(session, body, "T")

  Match on `{:error, _}` for both isabelle-side failures (e.g.
  `{:isabelle_failed, _, _}`) and connection errors as before.

- If you match `{:ok, %Req.Response{} = resp} = StarExec.create_job(...)`
  and pull the job id out of `resp.headers` yourself, switch to matching
  `{:ok, job_id} = StarExec.create_job(...)`. For rich failure
  diagnostics, match `{:error, {:create_job_failed, %{status: s, message: m}}}`.
- If you match `{:ok, %{name: name, status_id: _}} = StarExec.upload_benchmark(...)`,
  switch to `{:ok, name} = StarExec.upload_benchmark(...)`.
- If you call `AtpClient.LocalExec.resolve_binary/1`, switch to
  `verify/1` (returns `:ok | {:error, ...}` — drop the resolved path). If
  you need the resolved path, call `System.find_executable/1` directly.
- If you call `AtpClient.Isabelle.query/3`, either keep the call and
  accept the deprecation warning, or migrate to `prove_theory/4` with an
  open session and unwrap one level of `:ok` from the return value.

## [0.5.0] - 2026-06-30

### Changed

- **`AtpClient.ResultNormalization.atp_result()` now surfaces the full SZS
  Ontology.** `{:ok, status}` carries the SZS verdict as a downcased atom
  rather than one of six collapsed atoms that lost information. The
  recognised vocabulary covers every Success and NoSuccess atom a
  sledgehammer-targeted prover (or a contemporary TPTP-compliant
  deployment) is likely to emit:

      Success:    :theorem, :unsatisfiable, :satisfiable, :counter_satisfiable,
                  :contradictory_axioms, :equivalent, :counter_equivalent,
                  :counter_theorem, :equivalent_counter_theorem, :equi_satisfiable,
                  :tautology, :tautologous_conclusion, :weaker_conclusion,
                  :no_consequence
      NoSuccess:  :gave_up, :unknown, :incomplete, :timeout, :resource_out,
                  :memory_out, :forced, :user, :inappropriate, :error, :input_error

  The most consequential distinctions the previous shape collapsed are
  `:theorem` ("conjecture follows from the axioms", e.g. Isabelle and
  model-checker endorsement) vs `:unsatisfiable` ("the negated-conjecture
  clause set has no model", e.g. TPTP refutation provers), and
  `:satisfiable` ("a model of the premises was found") vs
  `:counter_satisfiable` ("a model of the negated conjecture was found").
  See <https://tptp.org/Seminars/SZSOntologies/Summary.html> for the full
  ontology.

- **Prover-specific patterns are reclassified to honest SZS atoms** rather
  than sledgehammer's negated-conjecture reading. SPASS "Completion found"
  becomes `:satisfiable` (was `:gave_up`); iProver "CNFRefutation" becomes
  `:unsatisfiable` (was `:theorem`); Vampire "Satisfiability detected" and
  "Termination reason: Satisfiable" become `:satisfiable` (were `:csat`);
  Alt-Ergo "Unknown" becomes `:unknown` (was `:gave_up`); Vampire SIGINT
  becomes `:forced` (was `:interrupted`). Callers running a
  negated-conjecture refutation pipeline should treat `:satisfiable` from
  these provers as a counter-model to the original goal.
- **SPASS / Waldmeister input-rejection patterns move from
  `{:error, :malformed_input}` to `{:ok, :input_error}`.** SPASS "Undefined
  symbol", "Free Variable", "No formulae and clauses found in input file",
  and Waldmeister "Unexpected end of file" are the prover's own SZS
  InputError verdict — the prover ran, read the input, and rejected it.
  SPASS "Please report this error" and Waldmeister "Unrecoverable
  Segmentation Fault" remain `{:error, :internal_error}` because those are
  prover crashes, not verdicts. The SZS `Inappropriate` status likewise
  moved from `{:error, :malformed_input}` to `{:ok, :inappropriate}`.
- **`req` bumped to `~> 0.6`.** Resolves `GHSA-655f-mp8p-96gv`
  (decompression-bomb DoS via auto-decoded archive / compressed response
  bodies, HIGH) and `GHSA-px9f-whj3-246m` (multipart form-data header
  injection, LOW). No API changes at the AtpClient surface.

### Added

- **`t:szs_status/0`, `t:szs_success/0`, `t:szs_no_success/0`** typespecs
  on `AtpClient.ResultNormalization` enumerate the SZS atoms recognised
  explicitly. `szs_status` widens to `atom()` to admit the permissive
  fallback below.
- **Permissive SZS fallback.** Any unrecognised
  `% SZS status <CamelCase>` (or `… says <CamelCase>`) line passes through
  as its snake_case atom — so SZS additions like `EquivalentTheorem`
  become `{:ok, :equivalent_theorem}` without a code change. Bounded
  length and strict CamelCase keep the atom table safe against pathological
  input.
- **Word-boundary SZS line extraction.** Replaces substring matching, so
  longer names no longer collapse onto shorter prefixes:
  `EquivalentTheorem` ≠ `Equivalent`, `CounterSatisfiable` ≠ `Satisfiable`,
  `InputError` ≠ `Error`.

### Breaking

- The collapsed `t:success_t/0` atoms (`:thm`, `:csat`, `:sat`,
  `:out_of_resources`, `:interrupted`) are gone from
  `AtpClient.ResultNormalization.atp_result()` and from
  `AtpClient.Isabelle` (which produced `:thm` / `:csat` / `:sat` /
  `:timeout` / `:out_of_resources` / `:gave_up` from the Isabelle message
  scanner). Pattern matches must be rewritten — see the migration notes.
- The `{:error, :malformed_input}` failure path is gone. SPASS /
  Waldmeister input-rejection patterns and the SZS `Inappropriate` status
  surface in the `{:ok, _}` channel as `:input_error` / `:inappropriate`
  respectively. `failure_t()` no longer lists `:malformed_input`.

### Migration notes

A given old atom can map to one of several SZS atoms depending on which
prover family produced the result. Match the disjunction to preserve
coverage:

- `:thm` → `:theorem` (Isabelle / Sledgehammer / Alt-Ergo Valid) **or**
  `:unsatisfiable` (TPTP refutation provers, iProver CNFRefutation).
- `:csat` → `:counter_satisfiable` (SZS CounterSatisfiable, Isabelle /
  Nitpick counter-example) **or** `:satisfiable` (SZS Satisfiable,
  Isabelle / Nitpick model, Vampire "Satisfiability detected", SPASS
  "Completion found").
- `:sat` → `:satisfiable` (only emitted by the Isabelle classifier for
  Nitpick / Quickcheck models).
- `:out_of_resources` → `:resource_out` (SZS ResourceOut, SPASS / Waldmeister
  resource patterns) **or** `:memory_out` (SZS MemoryOut, Isabelle "Out of
  memory").
- `:interrupted` → `:forced` (SZS Forced, Vampire SIGINT) **or** `:user`
  (SZS User).
- `:gave_up` against an Alt-Ergo verdict → `:unknown`; against SZS
  `Incomplete` → `:incomplete`; otherwise still `:gave_up`.
- `{:error, :malformed_input}` → match `{:ok, :input_error}` instead.

So a previously written TPTP triage like

```elixir
case AtpClient.SystemOnTptp.query(problem, default_system: "cvc5---1.3.0") do
  {:ok, :thm}                       -> :proved
  {:ok, :csat}                      -> :disproved
  {:ok, atom} when atom in [:timeout, :out_of_resources, :gave_up, :interrupted]
                                    -> :inconclusive
  {:error, :malformed_input}        -> :bad_input
  {:error, _}                       -> :error
end
```

becomes

```elixir
case AtpClient.SystemOnTptp.query(problem, default_system: "cvc5---1.3.0") do
  {:ok, status} when status in [:theorem, :unsatisfiable]
                                    -> :proved
  {:ok, status} when status in [:satisfiable, :counter_satisfiable]
                                    -> :disproved
  {:ok, status} when status in [:timeout, :resource_out, :memory_out,
                                :gave_up, :unknown, :incomplete,
                                :forced, :user, :inappropriate]
                                    -> :inconclusive
  {:ok, :input_error}               -> :bad_input
  {:error, _}                       -> :error
end
```

## [0.4.0] - 2026-06-29

### Changed

- **`AtpClient.ResultNormalization.per_lemma_results/2` becomes `/3`** and
  now takes `(payload, lemma_specs, opts)` instead of `(payload, opts)`. The
  caller supplies one `%{name: String.t(), range: Range.t()}` spec per
  lemma (`AtpClient.Isabelle.lemma_specs/1` builds these from the theory
  body) and the classifier buckets messages by body-line range rather than
  re-deriving structure from `pos.line` alone. Returned `lemma_result()`
  maps lose the `:line` field — line numbers referred to the generated
  theory file, not the caller's source, and were ambiguous when a bucket
  contained multiple messages.
- **Per-lemma classifier no longer scans concatenated text across
  messages.** Each message is classified individually before the bucket is
  reconciled. This fixes two regressions visible with multi-lemma Isabelle
  jobs: (a) `Nitpick found a model` + `Nitpick found no counterexample`
  surfaced as `:csat` because the `"Nitpick found a" + "counterexample"`
  substring test fired across the message join, and (b) `by <tactic>`
  failing on a False goal was reported as `:thm` because Isabelle echoes
  `theorem name: <goal>` at the `by` position alongside the
  `Failed to finish proof` error. Verdict precedence is documented on
  `per_lemma_results/3`.
- **`per_lemma_results/3` accepts `:file`** to drop messages whose
  `pos.file` does not end with a given suffix. `prove_lemmas/4` uses this
  to filter out noise from the bundled `TPTP.thy` and other transitively
  imported theories that previously produced phantom lemma rows.
- **Lemma names always come through** on the per-lemma path — the name
  comes from the body (via `lemma_specs/1`), not from parsing `theorem
name:` out of Isabelle messages. Sledgehammer / Nitpick verdicts no
  longer surface as `name: nil`.

### Added

- **`AtpClient.Isabelle.lemma_specs/1`** — extracts `[%{name, range}]` from
  a theory body. Used internally by `prove_lemmas/4` and `prove_tptp/3`;
  exposed for callers that want to pre-compute specs.

### Migration notes

- If you call `ResultNormalization.per_lemma_results(payload)` or
  `per_lemma_results(payload, line_offset: n)`, switch to
  `per_lemma_results(payload, specs, opts)` where `specs` come from
  `AtpClient.Isabelle.lemma_specs(body)`. The high-level
  `prove_lemmas/4` / `prove_tptp/3` / `query_tptp/2` entry points already
  do this for you.
- Drop reads of the `:line` field on `lemma_result` entries. Attribute by
  `:name` instead — line numbers were a generated-theory leak and have
  been removed from the returned shape.

## [0.3.0] - 2026-06-26

### Added

- **`AtpClient.LocalExec` backend.** Invokes a locally installed,
  TPTP-compliant prover binary (E, Vampire, …) via `System.cmd/3` and
  normalizes its stdout through the existing SZS classifier. Two-layered
  timeout: the prover-side CPU limit (passed via `:args`) lets provers
  emit a clean `SZS status Timeout`, and an independent BEAM-side
  wall-clock timeout (`:wall_timeout_ms`) kills wedged processes. Both
  paths fold into the same `{:ok, :timeout}` result so callers do not have
  to branch on the failure mode. Binary resolution goes through
  `System.find_executable/1`; missing binaries surface
  `{:error, {:prover_not_found, name}}` rather than raising.
- **`AtpClient.Backend` behaviour** so a UI (Smart Cell, Livebook, …) can
  enumerate and drive backends without hard-coding per-backend knowledge.
  Every backend (`SystemOnTptp`, `StarExec`, `Isabelle`, `LocalExec`) now
  implements `config_key/0`, `label/0`, `config_schema/0`, `verify/1`, and
  `query/2`. The new `query/2` is the cross-backend entry point: it takes
  a TPTP-format problem string plus a keyword list and returns a single
  `atp_result()`, hiding session login/logout, prover selection, theory
  bookkeeping, etc. Per-backend low-level entry points
  (`query_system/3`, `prove_theory/4`, `create_job/3`, `query_tptp/2`, …)
  remain available for callers that need sessions, multi-system fan-out,
  or per-lemma detail.
- **`AtpClient.Config.Field` struct** carrying the UI metadata each
  backend exposes via `config_schema/0`: logical `:type` (`:string |
:integer | :boolean | :string_list`), layout `:group` (`:connection |
:defaults | :advanced`), `:required?`, `:secret?`, `:default`, `:label`,
  and `:doc`. The library performs no coercion; values flow into
  `Application.put_env/3` and the per-call opts as-is.
- **`AtpClient.backends/0`** returns the list of behaviour-implementing
  backend modules so a UI can discover them without hard-coding.
- **TPTP-shaped entry points on `AtpClient.Isabelle`.**
  `query_tptp/2` and `prove_tptp/3` accept a TPTP/THF problem string,
  route it through `IsabelleClient.TPTP.isabellize_theory/1`, append the
  configured `:proof_method` (default `"by auto"`) to each generated
  `lemma`, and submit the resulting theory to Isabelle with
  `imports "TPTP"` and `unbundle from_TPTP` active. The bundled `TPTP.thy`
  support theory is copied into `:local_dir` on first use so Isabelle's
  loader can resolve the import. Lemma names carry over from TPTP formula
  names. Pass `proof_method: "by metis"`, `"sledgehammer"`, etc. for
  stronger or probing tactics. Smart-cell consumers can now drive Isabelle
  from the same TPTP editor they use for the SystemOnTPTP / StarExec /
  LocalExec backends; theory-text entry points (`prove_theory/4`,
  `prove_lemmas/4`, `query/3`, `query_lemmas/3`) remain unchanged.
- **`AtpClient.Isabelle.SessionOwner`** — a private GenServer that owns
  the link to `IsabelleClient.Shared`. `open_session/1` now returns
  `{:error, reason}` on a failed connection without killing
  non-trapping callers, a later Shared crash surfaces through a monitor
  rather than an `:EXIT`, and dropping the caller monitors the owner to a
  clean shutdown so server-side Isabelle sessions are no longer orphaned.
  The `Session` struct gains an opaque `:owner` field; treat it as
  internal.
- **`scripts/build_eprover.sh`** — builds the E theorem prover from source
  and installs it to `priv/bin/eprover` for use as the `:local_exec`
  backend's binary.
- **`AtpClient.ResultNormalization.failure_t/0` gains
  `{:prover_not_found, String.t()}`** for the `LocalExec` binary-resolution
  failure mode.

### Changed

- **Library defaults are merged per-key inside `AtpClient.Config.get/2`**
  instead of being seeded via `mix.exs`'s `:env` block. The previous
  arrangement let any `config :atp_client, :<backend>, …` in user
  `config.exs` silently replace the whole keyword list (the OTP
  `Application.put_env/3` semantics), dropping defaults the user had not
  explicitly re-set — most visibly causing a fresh install with partial
  SystemOnTPTP config to fail with `{:unrecognized_output, ""}` because
  `:url` had vanished. Defaults now live in `AtpClient.Config`'s
  `@defaults` (exposed via `Config.defaults/0`) and are merged underneath
  Application env on every read, so a partial user config only overrides
  the keys it actually names. No call-site changes required.
- **`AtpClient.SystemOnTptp.list_provers/0` blocks on the first call**
  until the startup refresh completes or `:sotptp, :refresh_timeout_ms`
  (default 15 s) elapses; subsequent calls return the cached list
  immediately. On timeout it returns `[]` rather than raising. Previously
  it could return `[]` immediately after application start, which the
  caller had no way to distinguish from "the SystemOnTPTP deployment is
  empty."
- **`per_lemma_results/2` now applies `check_tool_signals` per source line.**
  Sledgehammer's `"found a proof"` and Nitpick's `"found a counterexample"`/
  `"found a model"` verdicts surface as `{:ok, :thm}` / `{:ok, :csat}` /
  `{:ok, :sat}` on the per-lemma path, matching `interpret_isabelle_result/1`.
  Previously only Isabelle's `"theorem name:"` completion notification was
  recognised, so probe-style proofs (`sledgehammer nitpick oops`) collapsed
  to `:gave_up`. `{:ok, :timeout}` and `{:ok, :out_of_resources}` are now
  surfaced per lemma too. Lemma names attach to results derived from
  `theorem name:` completions; sledgehammer/nitpick verdicts carry
  `name: nil` because the underlying messages do not name the lemma.
- **`:isabelle_elixir` is now pinned to its GitHub `main` branch**
  (previously `~> 0.3` from Hex). The new TPTP entry points rely on the
  `IsabelleClient.TPTP` module, which is not in the 0.3.0 Hex release.
  Re-pin to a Hex constraint once a release containing `IsabelleClient.TPTP`
  ships.

### Breaking

- **`AtpClient.Isabelle.query/3` no longer defaults its `opts`
  argument.** Pass `[]` explicitly if you have no options to set. The
  default was removed so the three-arity `query/3` (theory text + name)
  does not collide with the `Backend` behaviour's `query/2` (TPTP problem
  string + opts), both of which now live on the same module.
- **`AtpClient.Isabelle.Session` gained an enforced `:owner` field.**
  Anyone constructing `%Session{client: …, config: …}` outside the
  library must now also pass `:owner` (the pid of an
  `AtpClient.Isabelle.SessionOwner`). Treat `Session` as opaque and
  construct it only via `open_session/1`.

### Migration notes

- If you call `Isabelle.query(theory, name)`, change it to
  `Isabelle.query(theory, name, [])`.
- If you read the `:env` block of `AtpClient.MixProject` to discover
  library defaults, call `AtpClient.Config.defaults/0` instead. The
  `:env` block has been removed since the defaults are no longer
  load-bearing there.
- If you construct `%AtpClient.Isabelle.Session{}` directly, stop —
  use `open_session/1` so the `:owner` pid is set up correctly.

## [0.2.0]

### Changed

- **Bumped `:isabelle_elixir` to `~> 0.2`.** The upstream library has moved to a
  task-based wire model; `AtpClient.Isabelle` has been rewritten on top of the
  new `IsabelleClient` (the stateful struct client) instead of
  `IsabelleClientMini`'s polling API. End users of the high-level functions
  (`open_session/1`, `prove_theory/4`, `query/3`, `close_session/1`) see the
  same surface — only the internals and a few error / raw-result shapes have
  changed.
- `AtpClient.Isabelle.Session` now wraps an `%IsabelleClient{}` rather than
  carrying `:socket` and `:session_id` directly. Code that pattern-matched
  `%Session{socket: socket, session_id: id}` must instead use
  `%Session{client: %IsabelleClient{socket: socket, session_id: id}}`.
- `:raw` mode of `prove_theory/4` and `query/3` now returns the `use_theories`
  result map directly (with top-level `"ok"`, `"errors"`, `"nodes"` keys)
  instead of the previous keyword list of poll messages.
  `AtpClient.ResultNormalization.extract_isabelle_text/1` already accepted this
  map shape, so call sites that used it continue to work unchanged.
- `AtpClient.ResultNormalization.interpret_isabelle_status/1` has been
  **renamed** to `interpret_isabelle_result/1` and now takes the `use_theories`
  result map directly. The keyword-list input form is no longer supported — the
  previous name and shape were leaks of the old polling abstraction.
- `AtpClient.ResultNormalization.extract_isabelle_text/1` no longer accepts a
  keyword list; only the result map is supported.
- `{:error, {:isabelle_failed, payload, status}}` errors now carry `payload`
  (the FAILED body) and `notes` (intermediate `NOTE` payloads accumulated by
  `IsabelleClient.Task`) instead of the old full poll-message keyword list. The
  "Cannot load theory file" annotation path continues to emit a 3-tuple
  `{:isabelle_failed, payload, [hint:, local_dir:, isabelle_dir:]}` as before.

### Removed

- The `:poll_interval_ms` Isabelle config setting is no longer used — the new
  client uses blocking `await_task` semantics rather than polling. Existing
  `config :atp_client, :isabelle, poll_interval_ms: ...` entries are removed.

### Migration notes

For most callers the upgrade is a no-op beyond updating `mix.exs`. Action is
only needed if you:

- Pattern-match on `AtpClient.Isabelle.Session` fields directly. Use
  `session.client.socket` / `session.client.session_id` instead, or treat
  `Session` as opaque.
- Call `AtpClient.ResultNormalization.interpret_isabelle_status/1`. Rename to
  `interpret_isabelle_result/1` and pass the `use_theories` payload map (or
  `task.result` of a finished `IsabelleClient.Task`) instead of the previous
  poll keyword list.
- Use `prove_theory(..., raw: true)` or `query(..., raw: true)` and consume the
  result with anything other than `extract_isabelle_text/1`. The shape is now a
  plain map; expect `payload["nodes"]`, `payload["ok"]`, etc.
- Match on the third element of `{:error, {:isabelle_failed, _, _}}` errors. It
  is now either a list of NOTE payload maps (plain failures) or a
  `[hint:, local_dir:, isabelle_dir:]` keyword list (annotated "Cannot load
  theory file" failures).

## [0.1.3]

Prior versions are not retroactively documented here. See git history for
changes before 0.2.0.

[Unreleased]: https://github.com/jcschuster/AtpClient/compare/v0.8.5...HEAD
[0.8.5]: https://github.com/jcschuster/AtpClient/compare/v0.8.4...v0.8.5
[0.8.4]: https://github.com/jcschuster/AtpClient/compare/v0.8.3...v0.8.4
[0.8.3]: https://github.com/jcschuster/AtpClient/compare/v0.8.2...v0.8.3
[0.8.2]: https://github.com/jcschuster/AtpClient/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/jcschuster/AtpClient/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/jcschuster/AtpClient/compare/v0.7.2...v0.8.0
[0.7.2]: https://github.com/jcschuster/AtpClient/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/jcschuster/AtpClient/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/jcschuster/AtpClient/compare/v0.6.2...v0.7.0
[0.6.2]: https://github.com/jcschuster/AtpClient/compare/v0.6.0...v0.6.2
[0.6.0]: https://github.com/jcschuster/AtpClient/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/jcschuster/AtpClient/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/jcschuster/AtpClient/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/jcschuster/AtpClient/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/jcschuster/AtpClient/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/jcschuster/AtpClient/releases/tag/v0.1.3
