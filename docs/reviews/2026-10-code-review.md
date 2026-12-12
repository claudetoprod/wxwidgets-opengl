# Compass review

Repository: `compass` at `d49e6d0` (main, 79 commits, 2026-02-22 to 2026-07-16). Read-only review on 2026-10-23. Paths below are relative to the repository root unless they start with `/`. Caliper paths are under `caliper`.

## Verdict in one paragraph

Compass has two products in one tree and ships neither. The governing spec (`PLATFORM.md` v2.1, 2026-07-05) describes a family of static-binary desktop instruments that do no ML. The code that actually builds is the opposite: a macOS-only wx shell that embeds `libcaliper` in-process, links libtorch by rpath into a developer's checkout, loads applet dylibs from a compile-time path, seeds fake runs into the user's store on every launch, and compares those fake runs. The earlier instrument layer (Plot Workbench, Signal Workbench, the `compass_add_instrument()` SDK: about 3.6k lines and 57 test cases) sits in the tree unbuilt. CI builds the shell and four demos on two platforms and runs zero tests. The repo has been idle for three months while Caliper moved 30 commits; the Caliper build directory Compass links against (`cmake-build-debug`) no longer exists, so the product does not configure on this machine today. The one piece worth keeping without argument is `compass_core`: about 950 lines of wx-free logic (document model, SQL builders, Arrow decode, HTML report) with 13 real tests, one of them against a real DuckDB store.

## 1. Objectives as stated, and where the code is

### What the documents say

| Objective | Source | Status in the tree |
|---|---|---|
| A family of desktop instruments; each ships as a static binary that runs on a fresh OS install (CD1, CD11) | `PLATFORM.md:10`, `:259`, `:269` | Contradicted. The only product target links `libtorch.dylib`, `libtorch_cpu.dylib`, `libc10.dylib` with an absolute rpath into the Caliper checkout (`cmake/External/caliper.cmake:56-60,69`). The wiki's own release audit calls any `@rpath` line a release blocker (`docs/wiki/explanation/static-binary.md:23-28`). |
| Compass does no ML; data tooling around ML is in scope (CD8) | `PLATFORM.md:28`, `:93`, `:266` | Half honoured. Comparing scalar metrics of runs (C2) fits the carve-out. Embedding Caliper's Metal canvas and loading applets (C1) does not. |
| No plugin ABI, no `dlopen`; everything compiles into the binary | `PLATFORM.md:95` | Contradicted. libcaliper loads applet dylibs from `COMPASS_APPLETS_DIR_DEFAULT`, a path into Caliper's build tree (`CMakeLists.txt:62-63`, `app/workspace_frame.cpp:47-51`). |
| Independent of Caliper; coupling only through shared file formats | `PLATFORM.md:9`, `:58` | Contradicted by the C1/C2 pivot. The decision that reversed it (D13) exists only in the wiki mirror (`docs/wiki/decisions/index.md:22`), not in the spec's own decision log (`PLATFORM.md:255-270`), which the mirror names as source of truth (`docs/wiki/decisions/index.md:5-6`). The actual C1/C2 design lives in the other repo: `caliper/docs/superpowers/specs/2026-07-12-compass-consumer-design.md`. |
| Source-level SDK: `libcompass` + `compass_add_instrument()` + template (CD5') | `PLATFORM.md` §5 | Parked. `cmake/catalog.cmake` (which defines `compass_add_instrument`) is never included; `templates/instrument/` and `instruments/signal_workbench/` are not in the build. |
| Per-instrument release trains, tag-triggered CI (CD10) | `PLATFORM.md:207`, `:268` | Not started. No release workflow, no tags, no `MACOSX_BUNDLE` on the executable (`CMakeLists.txt:50`), so CD11's `.dmg` is not producible as built. |
| C1 acceptance: "process links no torch" | `caliper/docs/superpowers/specs/2026-07-12-compass-consumer-design.md:77,185,200` | Not met. `caliper.cmake:66-68` redefines the gate as "met in Compass's own objects"; the process still carries the torch dylib closure. The wiki's "C1 shipped" (`docs/wiki/index.md:19`) rests on that redefinition. |
| C2: compare real Caliper training runs | `docs/wiki/index.md:20` | Works only against runs Compass fabricates. Every launch writes "baseline", "tweak" and a live-streamed run into the session store (`app/workspace_frame.cpp:257,276-310`). A document can record a foreign store root, but the picker still lists the session store (`app/run_picker.cpp:62-64`) and stores session run ids against the foreign root (`app/workspace_frame.cpp:351-361`). The only way to point Compass at Caliper's real store is `COMPASS_DATA_DIR` (`:79-80`), which then seeds demo runs into it. |

The viewport, when it works, shows `dev.caliper.instance-scope`, a procedural gems demo (`caliper/cmake-build-release/applets/instance_scope.caliper.toml:5`). It proves the embed and has nothing to do with the comparison workflow.

### Directory inventory

C++ lines only; 8,187 total.

| Directory | LOC | Default build | CI build | Verdict |
|---|---|---|---|---|
| `app/` (the `compass` exe) | 2,169 | yes, macOS only | no | The live product. Zero tests. |
| `libcompass/` compass_core | ~950 | yes | no | Keep. Can be made Caliper-free (one 97-line header). |
| `libcompass/` shell + framework | ~680 | yes | compiled, linked only by GL demos | Keep `App`, `DocumentFrame`, `Document`. `Canvas2D` is unused by the app. |
| `tests/c2` | 361 (13 cases) | yes | no | Keep. Four of five suites can run without Caliper. |
| `tests/compass` | 101 (5 cases) | no (never `add_subdirectory`'d) | no | Caliper-free; wire it in. |
| `demos/` | 448 | yes | yes | Keep `hello_world` as the static-binary canary. Archive the GL demos and `sound_test`. |
| `src/` (Plot Workbench UI, `compass_plot`, `compass_signal`) | 2,028 | no | no | Archive. |
| `instruments/signal_workbench/` | 443 | no | no | Archive. |
| `templates/instrument/` | 219 | no | no | Archive. |
| `tests/plot`, `tests/signal` | 553 + 233 (57 cases) | no | no | Archive with `src/`. |
| `cmake/Dependencies.cmake`, `cmake/catalog.cmake`, `cmake/README.md` | ~190 | never included | no | Delete. |

56% of the C++ is in the default build, 14% in CI, 44% never compiled. Of 75 test cases in the tree, 13 are registered by default and none run in CI.

## 2. Architecture map

### Targets

- `compass_framework`: INTERFACE, header-only `compass::Document` / `UndoableDocument` (memento undo) (`libcompass/CMakeLists.txt:12-14`).
- `compass_core`: STATIC; `comparison_state`, `comparison_document`, `metrics_sql`, `arrow_decode`, `store_root`, `report`. Links `compass::json` (vendored nlohmann 3.11.3) and, privately, Caliper's `sdk/include` for `arrow_c.h` only (`libcompass/CMakeLists.txt:23-37`). Built only when `COMPASS_WITH_CALIPER=ON`.
- `compass_shell`: STATIC; `app.cpp`, `document_frame.cpp`, `canvas2d.cpp`; links static wxWidgets and `compass::gl` (vendored GLAD 2.0.8) (`libcompass/CMakeLists.txt:45-52`). The GL dependency rides into the app's link interface through `Canvas2D` even though the app never uses it.
- `compass`: executable; links `compass_shell`, `compass_core`, `caliper::embed` (`CMakeLists.txt:49-66`).
- `caliper::embed`: INTERFACE IMPORTED; a 22-entry static closure copied by hand from Caliper's `build.ninja` (`caliper.cmake:40-76`): `libcaliper.a`, GLEW static (retired at I3, back through this route), GLFW, ImGui, ImPlot, ImPlot3D, imgui-node-editor, imgui-color-text-edit, ImGuiFileDialog, DuckDB with parquet and core_functions, four libtorch libraries, three Caliper host archives, seven Apple frameworks, one rpath. Apple-only by `FATAL_ERROR` (`caliper.cmake:23-25`).
- Demos: `hello_world` (wx only), `gl_smoke`, `hello_gl` (compass_shell), `sound_test`.
- Tests: five doctest executables under `tests/c2`; `test_metrics_values` links the entire Caliper closure including torch (`tests/c2/CMakeLists.txt:23-26`).

### Runtime data flow (C2)

1. `InitCaliper` runs on first show via `CallAfter`: `caliper_core_create` with `data_dir` = `$COMPASS_DATA_DIR` or `~/Library/Application Support/Compass/c2` (`app/workspace_frame.cpp:76-88,205-219`). One core per process means one store per process.
2. `caliper_core_attach_canvas(NSView*)`, then `caliper_core_load_applet($COMPASS_APPLET or instance-scope)` (`:227-248`).
3. `caliper_core_get_service` for `caliper.metrics.v1_1` and `caliper.jobs.v1` (`:250-253`); `StartMetricsDemo()` seeds three runs (`:257`).
4. A 16 ms wxTimer pumps `caliper_core_frame`; a 500 ms wxTimer re-queries and rebuilds every table and plot (`:494-505`).
5. Queries are SELECT-only SQL over Caliper's `runs` and `scalars` tables (`libcompass/src/metrics_sql.cpp:30-53`), returned as Arrow C streams through `metrics.v1_1.query()`, decoded by `arrow_decode.cpp` (and a second, inline decoder in `app/metrics_table.cpp:17-60`).

### Persistence

- `.compass`: JSON `{version:1, store_root, runs[], annotations[]}` via nlohmann (`libcompass/src/comparison_state.cpp:43-49`); newer versions refused (`:59-61`).
- HTML report: one self-contained file with inline SVG (`libcompass/src/report.cpp:86`).
- AUI layout: global wxConfig (`libcompass/src/document_frame.cpp:237-250`); the per-document `layout` field in `comparison_state.h:3-5` is dead.
- Metrics: DuckDB, owned by libcaliper.
- Self-test (`COMPASS_C2_SELFTEST`): writes `/tmp/compass_c2_*`, logs only, no exit code, not registered with CTest (`app/workspace_frame.cpp:451,471`).

### Dependencies and how they arrive

| Dependency | Mechanism | Pin |
|---|---|---|
| wxWidgets | submodule, built at configure time by `execute_process` with a hardcoded `make -j8` (`cmake/External/wxwidgets.cmake:39-43,113-153,136,225`) | SHA `56366aa`, unchanged since 2026-03-05; version stated as 3.2.9 (`README.md:88`), 3.3.2 (`PLATFORM.md:68`, `WXWIDGETS.md:3`) and 3.3.3 (`docs/wiki/reference/build-system.md:17`) |
| GLAD | vendored | 2.0.8, generated with the full extension list despite `glad.cmake:3-4` claiming "only the fixed 3.3-core entry points" |
| nlohmann/json | vendored | 3.11.3 |
| doctest | vendored | 2.4.11 |
| GLM | absent; the dead `Dependencies.cmake:57-58` would `git clone` it at configure time | n/a |
| libcaliper | hardcoded `caliper` + `cmake-build-debug` (`caliper.cmake:16-21`) | unpinned: whatever the dirty Caliper working tree holds. `cmake-build-debug` does not exist on this machine (only `cmake-build-release`), so configure fails today. `embed.h`, `metrics_v1_1.h` and `arrow_c.h` are unchanged since 2026-07-16, so the seam itself is stable. |

### Platforms

- macOS: the only platform where the product can configure, and only with a local Caliper build at the expected path.
- Windows: CI builds the shell and demos with `/MT` static CRT; the product is excluded by `caliper.cmake:23-25`. The Windows wx build runs in-source (`wxwidgets.cmake:21`) but the CI cache path is `build/third_party` (`ci.yml:42`), so Windows rebuilds wx on every run.
- Linux: the wx branch configures `--enable-monolithic` (`wxwidgets.cmake:215`) but links per-library names (`:192,245-248`) and omits gl/aui/propgrid. Unbuilt, almost certainly broken.

### CI (`.github/workflows/ci.yml`)

macos-latest and windows-latest, `-DCOMPASS_WITH_CALIPER=OFF`, Release, `ctest --no-tests=ignore`, then `scripts/catalog-lint.sh`. It proves static wx compiles on both OSes and that four demos link. It does not build the product, run any test, launch anything, run the static-binary audit, or build the docs. The lint scans only the parked directories `src instruments templates` (`scripts/catalog-lint.sh:31`); run over `app/` it would fail on `<caliper/...>` includes. Commit `5f86779` admits CI was red on every push from C1 until it was gated off.

## 3. Quality review

### Correctness

High:
- **A cancelled close leaves a dead core behind live widgets.** `WorkspaceFrame::OnCloseFrame` (bound at `app/workspace_frame.cpp:99`, after `DocumentFrame`'s bind at `libcompass/src/document_frame.cpp:59`) runs first because wx dispatches later-bound dynamic handlers first. It calls `ShutdownCaliper()` (`:521-524`) before `DocumentFrame::OnClose` asks "Save changes?" (`document_frame.cpp:227-231`). Cancel vetoes the close; the window stays up with `m_core == nullptr`, and `ShutdownCaliper` never clears the service pointers held by `m_table` and `m_comparison` (`:526-539`), which are invalid after shutdown per `embed.h:257-260`.
- **Foreign store roots show the wrong data under a false caveat.** The picker lists the session store but records a foreign root (`app/run_picker.cpp:57-69,71-102`); the views and report keep querying the live session store while the banner says the rows reflect "the writer's checkpoint" (`app/comparison_panel.cpp:71-81`, `libcompass/src/report.cpp:162-166`); live polling is disabled for exactly these documents (`workspace_frame.cpp:503`); the report labels the store as `SessionRoot()` not the document's root (`:379`). Since `runs.id` is a per-store counter, reopening such a document in a Compass rooted at the foreign store maps the ids onto different runs.
- **The plot can hang the app.** The tick loops `for (gy = ceil(ymin/ys)*ys; gy <= ymax; gy += ys)` (`app/plot_series_canvas.cpp:113,117`; same code in `libcompass/src/report.cpp:60-107`) never advance when `ys` is below half an ulp of `gy`: a near-constant series at magnitude 1e3 to 1e10 (a frozen norm, a constant learning rate with float noise) spins forever inside `OnPaint`, and the 500 ms rebuild re-triggers it. The parked `src/plot_canvas.cpp:40` had a `kMinSpan` guard; this copy dropped it.

Medium:
- Non-finite values blank the plot for every run of that tag: bounds are not filtered to finite values (`plot_series_canvas.cpp:86-97`), `NiceStep` returns inf, every Y is NaN, polylines are not broken at NaN (`:134-142`). A diverged run is exactly what a comparison tool must show.
- The report's "Done" column is `last_step >= 0 ? "yes"` (`report.cpp:175`); `RunMeta::done` is declared and never filled (`app/report_builder.cpp:16,62-70`); `ReportRun` has no `done` field (`libcompass/include/compass/report.h:19-27`). Crashed and live runs report "Done: yes". The golden (`tests/c2/report_golden.html`) locks the bug in.
- Demo data is written into the real store on every launch (`workspace_frame.cpp:257,276-310`).
- Open Runs produces two undo steps and wipes labels and `visible_tags` (`workspace_frame.cpp:360-361`; `SetStoreRoot` commits even when unchanged, `libcompass/src/comparison_document.cpp:9-13`). Edit annotation is delete-then-add: two undo steps, a new id, moved to the end (`app/annotations_panel.cpp:161-162`); `ComparisonDocument::EditAnnotation` exists and is unused by the app.
- Viewport input is incomplete: `CALIPER_EVENT_KEY` and modifiers are never sent; only `EVT_CHAR` is forwarded as TEXT (`app/viewport_panel.cpp:112-120`), so Backspace, Enter, Esc, arrows and shift-click never reach applets, and DEL (0x7F) slips through the `< 0x20` filter as text. No `*_DCLICK` binds (`:19-26`), so the second press of a double-click is dropped. No `wxEVT_DPI_CHANGED` handler, so moving between Retina and 1x keeps a stale scale (the reference embedder handles `windowDidChangeBackingProperties`, `caliper/examples/embed_host/main.mm:152`). `CaptureMouse` without a capture-lost handler (`:96-97`).
- Arrow decoding: unhandled formats become `"<?>"` strings (`libcompass/src/arrow_decode.cpp:54-57`) and `as_int()`/`as_double()` then return 0 silently (`arrow_decode.h:30-35`); unsigned ints, HUGEINT/decimal, timestamps, large strings and string views all read as zero. The top-level struct's `offset` and validity are ignored and `n_children` is not checked against `formats.size()` (`:112-117`). Release discipline is correct (`:90-124`).
- Panels hold raw `ComparisonDocument*` (`app/comparison_panel.h:46`, `app/annotations_panel.h:34`) and can outlive `m_doc` during teardown; a queued `CallAfter(SyncViews)` (`document_frame.cpp:100-107`) can fire after shutdown.
- `wxFFile::Write(std::string)` in text mode goes through an implicit `wxString` conversion (`document_frame.cpp:140-141`, `workspace_frame.cpp:382-383`): not guaranteed UTF-8 on Windows, empty write on conversion failure, non-atomic save.

Low: `SessionRoot()` hardcodes the macOS path and a `/tmp` fallback (`workspace_frame.cpp:77-88`); `g_frame` written never read (`:33,91,104`); `PostLog` drops the level (`:512`); `NewDocument` hardcodes `{"version":1}` (`:393`); step parsed into `long` (32-bit on Windows, `annotations_panel.cpp:75-76`); `comparison_state.cpp` never checks the `"format"` key (`:57`), accepts non-integer versions (`:60`), and does not reconcile `next_annotation_id` with existing ids (`:67`); `store_root.cpp:10-20` compares literal strings (case and symlinks flip a root to foreign; no traversal risk since the root is only displayed).

### Security

- **Report colour injection.** The run colour is written unescaped into `style="background:…"` and `stroke="…"` (`report.cpp:35-41,112-113,134,173`) straight from the `.compass` file with no validation (`comparison_state.cpp:75`). A crafted document breaks out of the attribute into script, or uses CSS `url()` to make a "self-contained" shared report fetch remote content. Every other user string goes through `Escape()`, which is correct. Fix: validate `#rrggbb` on read and on render.
- SQL building is sound: run ids are `int64` rendered with `to_string`; the tag is the only string and is quote-doubled (`metrics_sql.cpp:18-26,52-55`); no identifiers are interpolated; Caliper's v1_1 SELECT-only gate is defence in depth (`caliper/sdk/include/caliper/services/metrics_v1_1.h:15-21`). Worth asking Caliper whether that gate also blocks `read_csv`/`read_text` table functions.
- The binary loads native applet code from a compiled-in developer path (`CMakeLists.txt:62-63`).

### Performance

- The 500 ms poll (`workspace_frame.cpp:499-505`) runs `SELECT run, tag, step, value FROM scalars ORDER BY run, tag, step` with no limit (`app/metrics_table.cpp:68`), turns every cell into a `std::string` then a `wxVariant` in a materialised `wxDataViewListCtrl` cleared with `DeleteAllItems` (`:113-151`), then runs four more queries and rebuilds the comparison table and `wxChoice` (`comparison_panel.cpp:93-94,100,110-111,139`). It runs whether anything changed or any run is live, discards column widths, selection and scroll twice a second, and takes the metrics store's single mutex that applet writers share (`embed.h:269-274`). On a real store (1e5 to 1e6 scalar rows) this freezes the UI. The headers claiming the dump is "superseded" (`metrics_sql.h:10-11`, `comparison_panel.h:7-8`) are false.
- No decimation anywhere: full-point `wxGraphicsPath` per paint (`plot_series_canvas.cpp:137-141`); one full series query per tag for the report (`report_builder.cpp:130-152`). `src/signal/waveform_decimator.cpp` already implements min/max-per-pixel decimation and is the one parked file worth rescuing.
- Row-major `vector<vector<Cell>>` with a `std::string` per cell (`arrow_decode.h:23-42`): one heap allocation per row, twice a second.

### Maintainability

- Both C1 and C2 landed in two commits on 2026-07-12 (`3d7019e`, `398c36b`) and the duplication shows: two Arrow decoders (`arrow_decode.cpp:12-59`, `metrics_table.cpp:17-60`); `NiceStep` three times (`report.cpp:44-51`, `plot_series_canvas.cpp:16-23`, `src/plot_canvas.cpp:21-28`); `Blend` twice; the palette in two encodings (`comparison_panel.cpp:25-29`, `report.cpp:38-39`); bounds/ticks/mapping with the same bugs in `report.cpp:60-107` and `plot_series_canvas.cpp:86-120`; the stats/series fetch-and-align logic in `comparison_panel.cpp:121-213` and `report_builder.cpp:73-152`. The claim that the report "matches the screen" (`report_builder.h:6-7`) holds only because the code is copied, and the labels already differ ("run N" on screen, experiment/name in the report).
- Five comments are now false: `arrow_decode.h:7-8`, `metrics_sql.h:10-11`, `comparison_panel.h:7-8`, `comparison_document.cpp:22-23` ("coalesces" but calls `Commit`), and the "GL deleted/GONE" lines in `CMakeLists.txt:7-11` and `libcompass/CMakeLists.txt:3-5` directly above the lines that build it.
- `report_builder.cpp` is wx-free but lives in `app/`, where it cannot be tested.

### Tests

Five suites, 13 cases, all requiring `COMPASS_WITH_CALIPER` and therefore Apple-only and machine-bound. `test_metrics_values` runs against a real DuckDB through a headless libcaliper core (good) but uses POSIX `mkdtemp` and `/tmp`, needs the torch rpath, never cleans up, and a failing `REQUIRE` skips `caliper_core_shutdown` so every later subcase fails on the one-core lock (`tests/c2/test_metrics_values.cpp:122`). Only the a/loss stats row is asserted (`:90-96`). The golden is a 5 KB single line with no `.gitattributes` rule for `*.html`, so a Windows autocrlf checkout breaks the byte compare.

Untested: the Arrow decoder with nulls, offsets, multiple batches or unknown types; report escaping (no `<script>` or quote in any label, annotation or colour); NaN, inf, empty, single-point or 1-ulp series; `BuildReportData`/`MetricsQuery`; the entire wx layer (save/open encoding, input translation, undo granularity, panels, plot). `tests/compass` (5 cases, Caliper-free) is never added to the build.

### Dead code

`g_frame`; `MetricsTable::SetQuery` (`metrics_table.h:37`); `ComparisonState::layout`, `SetLayout`, `layout()`; `RunMeta::done`; `EditAnnotation` and `NeedsCheckpointCaveat` (test-only); `CommitCoalesced` and `Canvas2D` (demo/parked-only); `cmake/Dependencies.cmake`, `cmake/catalog.cmake`, `cmake/README.md` (never included); all of `src/`, `instruments/`, `templates/`, `tests/plot`, `tests/signal`, `samples/`.

### Documentation accuracy

145 KB of markdown (2,313 lines) against 285 KB of C++, with the decision log stated in four places that have drifted apart (`PLATFORM.md` §8, the wiki decisions page, the roadmap plan, the ledger) and the documents that actually govern the current product sitting in the Caliper repo. Roughly a third of the prose describes the tree as it is. Specific false or stale statements:

- `README.md:3,15,80,88-90`: wx + GLEW + GLM submodules, wx 3.2.9, `src/main.cpp` is the app, `src/sound_test.cpp`. Only wx is a submodule; GLEW was deleted (`b1f9407`); GLM is absent; the app is `app/`; `README.md:64-70` says `./build/compass` runs, with no mention of macOS or a Caliper build.
- `cmake/README.md:9,19-22,28,34,40,53,137`: `repos/`, `glew.cmake`, `FindCompassDeps.cmake`, "CMakeLists includes Dependencies.cmake", "no hardcoded platform paths". All false.
- `PLATFORM.md:71,73-75`: quaternion demo in `src/main.cpp`, GLM submodule, Windows unimplemented. All false (Windows was run per `8eb58e3`). `PLATFORM.md:186-187,199-203,207`: CI builds the template, the lint covers instrument code, `instruments/plot_workbench/` exists, tag-triggered releases. None true.
- `docs/wiki/index.md:9,18-19`: I3 shipped on both platforms (yet `libcompass/src/canvas2d.cpp:17`, `ci.yml:11-12`, `PLATFORM.md:278` still say UNVERIFIED); C1 shipped (criterion redefined). `docs/wiki/index.md:37-41`: mkdocs `--strict` keeps the wiki true; no CI job runs mkdocs.
- `docs/wiki/decisions/index.md:26-30`: "unmerged" `origin/i3-windows-port` and two `worktree-agent-*` branches, and a `DISTRIBUTION.md`. Both remote branches are merged into main, the worktree branches do not exist, and there is no `DISTRIBUTION.md` in this repo.
- `docs/wiki/reference/build-system.md:7-8,20-21`, `docs/wiki/tutorials/development-basics.md:36`, `docs/wiki/tutorials/building-from-source.md:44-50,75-78`, `docs/wiki/reference/library-catalog.md:10-11`: GLM from Dependencies.cmake, `third_party/glm` vendored, `compass` is the Plot Workbench, 8 test suites, `otool -L` prints nothing, `compass::glm` admitted. All false. The whole `caliper::embed` closure (DuckDB, ImGui, GLFW, GLEW, libtorch) bypasses the admission policy and fails rules 2, 3 and 5 at `docs/wiki/howto/admit-a-library.md:8-11`; `:24` ("no vendored snippets") contradicts the three vendored single-file libraries.
- `caliper.cmake:8` cites `.superpowers/sdd/compass/task-c1-report.md` (absent); `:31` names Caliper branch `feat/embed-v1_1` (absent). `init-submodules.sh:6-8` and `.gitignore:27-29` reference `glew.cmake`. The ledger `.superpowers/sdd/progress.md:50-54` stops mid-I3.
- Caliper side, for the record: `caliper/docs/wiki/reference/embedding.md:86-91` still says `data_dir` is ignored and applet logs bypass `log_fn`, contradicting `embed.h:76-81`.

## 4. Keep / improve / replace, ranked by value per effort

Effort: S under a day, M a few days, L a week or more plus a decision.

| Rank | Action | Effort | Why |
|---|---|---|---|
| 1 | **Decide the product shape** (owner decision). Option (b), recommended: drop the in-process embed from the shipped app; admit DuckDB statically through the catalog and read Caliper's metrics store read-only by schema, as `PLATFORM.md:42,148,251` already planned for the I4 Run Browser. Keep the embed behind an option for dev builds. Option (a): keep the embed, conditional on Caliper shipping a torch-free `libcaliper` with an installed CMake package per its own spec, and accept that Compass becomes a `.app` bundle, not one file. | L | Restores CD1, CD8, CD11 and the no-dlopen rule; removes libtorch and the hardcoded paths; makes "compare real runs" actually work; builds on Windows and in CI. The live viewport is lost, and in the C2 workflow it shows a gem demo anyway. Every other item below is worth doing under either option. |
| 2 | **Make `compass_core` Caliper-free** by vendoring `arrow_c.h` (97 lines, the standard Apache ABI) or adopting nanoarrow; build `compass_core`, `tests/compass` and four C2 suites unconditionally; move `report_builder.cpp` into `compass_core`. | S | CI goes from 0 to about 17 test cases on two OSes. |
| 3 | **Archive the parked layer**: tag `archive/instrument-sdk-i3` at `d49e6d0`, then delete `src/`, `instruments/`, `templates/`, `tests/plot`, `tests/signal`, `samples/`, `cmake/catalog.cmake`, `cmake/Dependencies.cmake`, `cmake/README.md`, `demos/sound_test`, `.superpowers/sdd/progress.md`, `docs/superpowers/plans/*`, the plot-workbench spec, `WXWIDGETS.md`. Delete the two merged remote branches. Keep `src/signal/waveform_decimator.cpp` by moving it into `compass_core`. | S | Removes about 3.6k LOC and 75 KB of docs that nothing builds. Owner's call on also cutting `Canvas2D`, `gl_smoke`, `hello_gl`, GLAD and the first-app tutorial (deleted at C1, restored four days later as teaching material for the parked SDK); I would cut them. |
| 4 | **Fix close/shutdown ordering** and null the panels' service pointers. | S | High-severity correctness bug on every cancelled close. |
| 5 | **Shared, hardened plot math** in a wx-free `libcompass/include/compass/plot_math.h` used by both the canvas and the report: finite-only bounds, index-based tick generation with a cap, a minimum span relative to magnitude, polylines broken at non-finite values, one palette, min/max decimation. | S-M | Removes the paint hang, the blank-on-inf plot and three copies of the same code. |
| 6 | **Validate colours as `#rrggbb`** on read and render; carry `done` into `ReportRun`; regenerate the golden; add escaping and edge-case tests. | S | Closes the injection and the wrong "Done" column. |
| 7 | **Honest foreign stores**: when the root is foreign, do not query the session store; say "relaunch with `COMPASS_DATA_DIR=X`"; block picking session runs into a foreign root; label the report with the document's root. | S-M | Today it exports the wrong runs under a false caveat. |
| 8 | **Redesign the poll**: retire or `LIMIT` the all-scalars dump behind a `wxDataViewVirtualListModel`; add a cheap change probe (`COUNT(*)`/`MAX(step)` over the document's runs); rebuild only on change and only while a run is live; keep selection and columns. | M | UI freezes and writer contention scale with store size. |
| 9 | **Gate demo seeding** behind `COMPASS_DEMO=1`; register `COMPASS_C2_SELFTEST` with CTest for Caliper builds and give it an exit code. | S | Stops polluting the user's store. |
| 10 | **Complete viewport input**: a WXK-to-ImGuiKey map with modifiers, `*_DCLICK` binds, capture-lost and `DPI_CHANGED` handlers, `wxStandardPaths` for the session root. | S | Applet text fields cannot delete text today. |
| 11 | **Make the Caliper dependency reproducible**: `find_package(caliper CONFIG)` against an exported target, no machine-path defaults, an ABI version check, the consumed Caliper SHA recorded; at minimum fix the default build directory so configure works. Needs Caliper-side work. | M | Only matters under option (a); under (b) it disappears. |
| 12 | **Replace both Arrow decoders with nanoarrow** (`ArrowArrayView`): Apache-licensed C amalgamation, static-friendly, handles every format, offsets, validity and columnar access. | S-M | Removes silent zeros and a duplicate. |
| 13 | **Single-commit Open Runs; real `EditAnnotation(id, Annotation)`.** | S | Undo granularity. |
| 14 | **Docs cut**: a two-to-four-page `PLATFORM.md` v3 that records D13 in §8 and states whether CD1, CD8, CD11 and the no-dlopen rule are suspended or binding; rewrite the README for the real product; delete `cmake/README.md`, `WXWIDGETS.md`, the ledger and the executed plans; add `mkdocs build --strict` to CI or drop mkdocs. | S | The volume is the cause of the staleness, not a defence against it. |
| 15 | Fix or delete the Linux branch of `wxwidgets.cmake`; fix the Windows wx cache path (`third_party/wxWidgets/lib`) or build out of source. | S | Linux is "a dev platform" in the docs and builds nowhere; Windows CI pays a full wx build every run for a platform the product excludes. |

Not adopting: DuckDB's C API directly while the embed exists (duplicates the static DuckDB already in the closure and bypasses the one-connection live-read design; under option (b) it becomes the plan); ImPlot (native chrome is the stated rule); wxCharts (stale); a templating library for a 230-line report; CLI11 or toml (nothing needs them). `wxCmdLineParser` should replace the env-var knobs.

## 5. The first five changes

1. **Vendor `arrow_c.h`, build `compass_core` and the Caliper-free tests unconditionally, move `report_builder.cpp` into `compass_core`** (`libcompass/CMakeLists.txt:23-37`, `CMakeLists.txt:88-90`, `tests/c2/CMakeLists.txt`, add `tests/compass`). CI starts testing the product's logic on two OSes. Effort S.
2. **Archive and delete the parked layer** as listed in rank 3, after tagging. Rescue `waveform_decimator.cpp`. Effort S.
3. **Close/shutdown ordering** (`libcompass/src/document_frame.cpp:227-234`, `app/workspace_frame.cpp:99,521-539`): add a virtual `OnCloseConfirmed()` that `DocumentFrame::OnClose` calls after `MaybeDiscardChanges` succeeds; remove `WorkspaceFrame`'s own close bind; call `SetService(nullptr)` on the table and comparison panel in `ShutdownCaliper`. Effort S.
4. **Shared plot math plus colour validation and `done`** (new `libcompass/include/compass/plot_math.h`; `app/plot_series_canvas.cpp:86-120`; `libcompass/src/report.cpp:35-41,60-107,175`; `comparison_state.cpp:75`; `report.h:19-27`); regenerate the golden; add tests for escaping, NaN/inf/1-ulp/single-point, and fabricated Arrow batches with nulls, offsets, two batches and unknown formats. Effort S-M.
5. **Write `PLATFORM.md` v3 and the real README**, recording D13 and the status of CD1/CD8/CD11, and put the product-shape decision (rank 1) in front of the founder before any further feature work. Effort S for the writing; the decision is the real cost.

## 6. Open questions

1. Did the owner intend D13 to suspend CD1, CD8 and CD11? No document says so; the wiki mirror records D13 while the spec it mirrors does not.
2. Is a torch-free `libcaliper` planned on the Caliper side? Caliper's consumer spec requires one and Compass's C1 depends on it to meet its own acceptance criterion.
3. Has `compass` been built against the current Caliper tree since 2026-07-16? The default build directory is gone and the Caliper working tree is dirty.
4. Can a second process open Caliper's DuckDB store while Caliper holds it? DuckDB's file locking decides whether a read-only Run Browser (option b) can run beside a live Caliper, or must read a snapshot.
5. Is CI green at `d49e6d0`? `gh` is not installed here; `5f86779` and `d49e6d0` suggest green after two fixes.
6. Which wx version is SHA `56366aa`: 3.3.2 or 3.3.3?
7. Is the Windows shell build a product commitment? The C2 app is Apple-only by construction.
8. For Caliper: should `metrics.v1_1`'s SELECT-only gate also block DuckDB file and network table functions (`read_csv`, `read_text`)? The header calls the service "READ-ONLY, ENFORCED".
