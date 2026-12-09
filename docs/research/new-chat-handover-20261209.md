# Continue after reviewed calibration setup boundaries

Continue my chess research project in `C:\Projects\chess-bot`. Read this entire
file as my continuation request, including the required earlier context.
Protocol v1 remains authoritative for science. Do not reopen the research
direction or resolved evaluation cadence. This handover updates implementation
state after commit `d42266d`; it does not approve calibration measurements.

## Usage FIRST, authority and working method

Check fresh account usage BEFORE repository work. Stop BEFORE either window
reaches 10% remaining. Begin checkpointing at 35%, earlier on rapid consumption,
and reserve substantial headroom for fixes, independent review, full checks,
documentation, commit and push. Do not use reset credits or buy credits.
Account usage is shared across agents; a new chat does not reset it.

The 8 December session breached the reserve: remaining readings were 91/93,
80/91, 61/88, 42/85, 33/84, 21/82, then 0/79 (five-hour/weekly). Luna was
interrupted at 21%, but subsequent review and verification still exhausted the
window. This was a breach, not a safe stop. Do not repeat that finalization
strategy. The 9 December resume began at 83/75; after verification it read
68/73, and VERIFIED post-push it read 58/71. This documentation request began
at 53/71. All are historical on resume. No reset credits were used.
Preserve earlier October/November/December usage corrections in checkpoint.md.

I explicitly authorize normal reviewed commits and pushes to the existing
project remote, including this handover. No force pushes, destructive history,
indiscriminate staging, binary dumps, new production dependencies or paid cloud
without corresponding authorization. Historical automatic-review rejection was
resolved by direct user authorization; it is not an outstanding approval gate.
Use command-scoped `git -c safe.directory=C:/Projects/chess-bot`; do not change
global Git security settings.

Use actual `gpt-6-luna` for bounded implementation and actual `gpt-6-astra` for
narrow scientific planning/review where supported. Select those actual models;
never claim an unavailable model was used. Keep delegation narrow and SEQUENTIAL.
Root reads broad context once, then supplies precise files, invariants and
acceptance criteria. Root independently checks regression completeness before
review. Require real runner regressions, not mocks hiding the control flow being
tested. Save logs so verification outcomes survive a chat interruption.

## Required context and precedence

Read checkpoint.md newest entries first, then this file and
`docs/research/new-chat-handover-20261202-continuation.md` IN FULL, including its
retained request. Read every earlier handover/context file it requires:

- docs/research/new-chat-handover-20261202.md
- docs/research/new-chat-handover-20261113.md
- docs/research/new-chat-handover-20261110.md
- docs/research/new-chat-handover-20261109.md
- docs/research/new-chat-handover-20261108.md
- docs/research/new-chat-handover-20261107.md
- docs/research/new-chat-handover-20261106.md
- docs/research/new-chat-handover-20261104.md
- docs/research/new-chat-handover-20261024.md
- docs/research/new-chat-handover-20261020-evaluation.md
- docs/research/new-chat-handover-20261020-continuation.md
- docs/research/new-chat-handover-20261020.md
- docs/research/new-chat-handover-20261019.md (historical pilot-unrun state)
- AGENTS.md; CHESS_PROJECT_CODEX_IMPLEMENTATION_GUIDE.md; docs/status.md; README.md
- docs/research/opponent-dependence-protocol-v1.md
- docs/research/opponent-dependence-implementation.md
- docs/research/opponent-dependence-literature.md
- experiments/summaries/endgame-pilot-9001-v1.md and companion JSON

Read without truncated output. Protocol v1 governs science; newer checkpoints
and handovers govern implementation state. Historical infrastructure-only,
pilot-unrun and setup-unimplemented statements are superseded. Inspect actual
source, tests, Git, artifacts and processes. Do not repeat broad ingestion across
subagents. Today at handover is 9 December 2026, Europe/London; check on resume.

## Verified repository and protected artifacts

Branch: `codex/opponent-dependence`.
Existing origin: `https://github.com/Mamunur02/chess-bot.git`.
Latest implementation `d42266d` was committed and pushed successfully and matches
local origin tracking. It follows handover `3a876e9`. This documentation commit
follows d42266d; inspect actual log/status for its hash and push state.

Preserve and EXCLUDE these FIVE preexisting document changes:

- modified README.md
- modified docs/research/practical-project-scope.md
- untracked docs/research/opponent-dependence-decisions.md
- untracked docs/research/opponent-dependence-protocol-draft.md
- untracked docs/research/opponent-dependence-scope.md

Baseline: artifacts/calibration-repair-20261104/preserved-document-hashes.json.
All five matched after the implementation push; only these changes remained.
Backups: artifacts/calibration-repair-20261208/runner.before.py.txt,
tests.before.py.txt and tests.interrupted.py.txt.

The development seed9001 pilot is COMPLETE. NEVER restart or overwrite
`artifacts/opponent-dependence-v1/pilot-9001-v1/`.
pilot.json SHA256:
`3b4ae6defd8b0fad6b3c66380ab8c6681990deb7f8309ed3dc2142a109b3186c`.
Development: artifacts/opponent-dependence-v1/development/.
Tables: data/syzygy/protocol-v1/.
Acquisition: experiments/manifests/syzygy-protocol-v1-acquisition.json.

On 9 December, all 15 research artifact hashes matched
artifacts/calibration-repair-20261109/artifact-audit.json: pilot manifest, four
model checkpoints, KRvKR development JSONL, acquisition manifest and eight tables.
The development loader was NOT rerun. Hash integrity does not establish rejection
test coverage. Final labels remain outside calibration and tuning.

Both interpreters launched as Python 3.12.14 on 8 December. Runtime restoration
details are in the 13 November handover. Optional Torch remains in ignored
artifacts/neural-env; no dependency changed. Ignored runtimes, environments,
data, tables and models need separate restoration in a fresh clone. No Python/uv
process appeared after verification/push or at this documentation inspection.
No active subagents remained at the 9 December resume. Inspect anew on resume.

## What d42266d completes, and its boundaries

Changed scripts/run_endgame_calibration.py, tests/test_endgame_calibration.py
and checkpoint.md. Both runners now have cooperative pre/post checks around
monolithic setup operations: manifest read/existing validation, development
load/matching validation, acquisition/hash checks, table opening and board
construction. Evaluation also wraps checkpoint loading as one operation.

Additive setup_progress counts attempted/completed operation BATCHES, each with
total=1; these are not row counts or individual model counts. The stage and
zero counters are installed before precheck. Attempts increment before work;
completion increments only after successful work and before postcheck. Successful
setup clears active_stage. An operation's own exception bypasses postcheck.
Opened resources are assigned to original_table BEFORE postcheck, so existing
finalization closes the original exactly once even when opening exhausts time.

Operation order, scientific settings/results, exclusive phase attribution,
original-error authority and existing write cadence are preserved. Imports,
configuration and provenance work remain outside these setup checks. Loader
internals remain monolithic; in-flight operations can overshoot. In-memory
progress is not crash recovery. No per-row durable persistence was introduced.
Pretraining still needs the separate complete-pilot-status provenance requirement.

Preserve all earlier contracts: schema-v2 exclusive phase ledger; attempted work
and isolated per-game deltas; full active-game snapshots before I/O; original
errors through cleanup/write failures. Saved timing excludes its own write;
returned/attached final timing includes the final attempted write. Legacy and
nested probe/predictor times overlap the ledger and must NOT be added to it.
exception.partial_manifest is in-memory only. These runners save NO model
checkpoints; model-save overhead is still needed for a complete projection.

Actual Luna implemented; root corrected count units, zero-attempt entries and
an invalid cleanup regression, then interrupted Luna for usage. Actual Astra's
read-only review found no blockers and approved ONLY this slice subject to
checks, without running tests. Root replaced two old check-count-dependent
deadline fixtures with operation-triggered expiry and added exact successful
stage/persisted-progress assertions on 9 December. No whole-runner approval.

## Verification and failures

Observed on 9 December, exit 0 for each:

- Full default: 538 passed, 10 skipped, 20.34s; elevated Windows UCI tests.
  Basetemp artifacts/pytest-setup-full-20261209;
  log artifacts/setup-full-20261209.log.
- Optional neural/interaction/targets/pilot/evaluation/calibration:
  180 passed, 28.21s; artifacts/pytest-setup-neural-20261209;
  log artifacts/setup-neural-20261209.log.
- Ruff check . passed; combined mypy src plus pilot/calibration passed 50 files.
- Protected/artifact hash checks and diff/staged whitespace/scope checks passed.

Tests overlapped for verification; durations are NOT calibration measurements.
On 8 December focused tests initially had 2 failed, 87 passed, 5 skipped in
11.30s because old fixtures counted deadline calls; repaired. Path:
artifacts/pytest-setup-root-20261208. Ruff found one overlong line; repaired.
The initial full default and optional runs lost their session handles across
the interruption; final outcomes are UNKNOWN, not passing evidence. Fresh
9 December runs above establish the final checks. No code tests were rerun for
this documentation-only handover.

## Next bounded implementation BEFORE measurements

1. Loader-internal cooperative deadlines/progress. Likely files:
   scripts/run_endgame_pilot.py, scripts/run_endgame_calibration.py,
   tests/test_endgame_pilot.py, tests/test_endgame_calibration.py.
   Add keyword-only optional callbacks defaulting to None; preserve exact
   2,000-row validation, canonical ownership, duplicates, stable sorting and
   returned hash. A completed row passed all checks and was indexed. Preserve
   original validation/errors; never check expiry in finally and mask them.
   Keep batch setup counts distinct from row progress; no new per-row durable
   write cadence. Never invoke run_pilot or write its completed output.
2. Test the ACTUAL loader through real runners: first/final-row expiry, truthful
   attempted/completed counts, no downstream acquisition, callback-disabled
   equivalence and validation-error authority. Retain setup, labeling/encoding,
   timing, cleanup and persistence regressions. Root checks completeness, then
   narrow actual Astra review and required verification before commit.
3. Trainer tensor/batch boundaries and partial progress, preserving scientific
   defaults and callback-disabled results; disclose cooperative overshoot.
4. Complete provenance: resolved configuration, complete pilot status required
   in pretraining, development/pilot/model/table hashes, copied sources,
   command-scoped safe.directory for Git/diff, packages, actual hardware/threads/
   determinism, seeds and surrogate limitations. Account for model save/load
   overhead needed by the complete resource projection.
5. Remaining rejection/pairing/timing regressions: all FOUR model hashes,
   development/acquisition mismatches, truly paired model-independent RNG streams,
   balanced learner colours and deterministic per-game timing/deadline/interruption
   deltas. Required checks and independent WHOLE-RUNNER review before measurements.

## Gated roadmap and honest current position

1. COMPLETE: classical infrastructure/baselines and earlier bounded studies;
   approved protocol; exact reference/rules, generated partitions, encoder,
   opponent, replay/targets, optional neural/interaction foundations and seed9001
   development pilot. Earlier studies remain separate evidence.
2. CURRENT: calibration runner engineering. Setup batches and labeling/encoding
   boundaries are implemented; loader internals, trainer boundaries, complete
   provenance, remaining regressions and whole-runner review remain.
3. NEXT AFTER REVIEW: isolated DEVELOPMENT-ONLY evaluation: 100 boards/model for
   choice/MSE; latency 10 warmup + 3 passes of 30 boards, rotating model order;
   10 TOTAL paired starts/model/p, balanced colours; p=0/.25/.5; 400-ply cap.
   Fresh outputs, explicit limits/seeds/streams and partial failure records.
4. Then full-size pretraining timing surrogate: repeat development 1600/400 to
   20000/2500; existing trainer, all 30 epochs, patience31 ONLY for timing.
   Scientific patience remains5. Repeated examples are not independent data
   or evidence of real full-data stopping. No concurrent project work/tests
   during timing; disclose uncontrolled host activity and retain usage headroom.
5. GATE: complete resource projection, then freeze largest qualifying common
   decision budget from {2000,5000,10000,20000}. Include FIVE full-size pretraining
   blocks, 45 main runs, five frozen controls, 15 matched-time runs, ALL evaluation
   and overhead. Require 1.3*complete_projected_hours<=36 and GBP60 core.
   GBP100 total=60core+20extensions+20contingency; cash spent0, electricity
   unestimated. No paid cloud without separate concrete approval.
6. THEN implement/review core orchestration BEFORE execution: seeds101/202/303/
   404/505; all45 randomized within-block conditions; shared pretrained state
   per seed, saved checkpoints and15 p=.5 equal-wall-time comparisons. Never
   drop seeds for runtime or calendar pressure.
7. THEN paired analysis, uncertainty, missing-run coverage, trajectory-overlap
   sensitivity, core report and reproducible summaries.
8. OPTIONAL AFTER CORE REPORT: specialist/general-engine and relative-Elo demo,
   ensemble exploration, then oracle/noisy/ChessGPT advice under their gates.

Resolved cadence stays static quality/MSE at main0/25/50/75/100%; actual play/
latency at final main/matched and frozen controls. Exact zero-step reuse only
within seed with matching configuration/provenance. 200 static bundles = 600000
choices + 600000 predictions. 65 full bundles = 39000 games + 201500 latency/
warmup choices. The400-ply cap bounds15.6million plies, NOT expected runtime.

For fully recorded transitions U(B)=floor(B/8)-31 and
T_m(B)=residual_m*B/512+(target_m+optimizer_m)*U(B)/33;
main=15*sum_m T_m; matched=15*T_0. Account for unrecorded decisions and p=.5
transfer assumptions. Prior training-only estimates with matched+30% contingency
were9.252/24.842/50.826/102.793h at2000/5000/10000/20000; they exclude remaining
costs and approve NO budget. If2000 fails, only semantics-preserving batching/
caching and remeasurement before declaring infeasibility; NEVER drop seed blocks.

NO calibration measurements, complete projection, frozen budget, core execution
or core conclusions exist yet. The runner remains UNFINISHED and UNAPPROVED for
measurements. November schedule targets were missed. No replacement external
deadline or supported completion date exists. Preserve TWO FULL reporting/
reproducibility days AFTER execution AND analysis; move completion as needed.

## Commands and durable handoff

Use workspace uv cache, explicit interpreters and NEW unique basetemps. Save
command outputs and observe exit status independently:

```powershell
git -c safe.directory=C:/Projects/chess-bot status -sb
uv --cache-dir artifacts/uv-cache run --no-sync --python .venv/Scripts/python.exe pytest --basetemp artifacts/pytest-NEW-UNIQUE
uv --cache-dir artifacts/uv-cache run --no-sync --python .venv/Scripts/python.exe ruff check .
uv --cache-dir artifacts/uv-cache run --no-sync --python .venv/Scripts/python.exe mypy src scripts/run_endgame_pilot.py scripts/run_endgame_calibration.py
artifacts/neural-env/Scripts/python.exe -m pytest tests/test_endgame_neural.py tests/test_endgame_interaction.py tests/test_endgame_targets.py tests/test_endgame_pilot.py tests/test_endgame_evaluation.py tests/test_endgame_calibration.py -q --basetemp artifacts/pytest-neural-NEW-UNIQUE
```

Windows UCI tests may require escalation. Do not retry identical sandbox failures
blindly. Keep checkpoint.md exact: changes, checks/failures, review scope,
Git/process/artifact state, usage and concrete resume instructions. No automatic
background continuation is implied. Start with fresh usage and the bounded
loader slice, preserving all scientific invariants in protocol v1.
