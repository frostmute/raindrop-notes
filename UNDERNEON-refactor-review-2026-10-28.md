# UNDERNEON-refactor-review-2026-10-28
# UNDERNEON refactor: independent review rollup

**Repo:** `frostmute/underneon` (Godot 4.7.2) · **Written:** 28 Oct 2026 · **Reviewer:** independent, read-only

**Verified baseline:** `d0c3baa` (end of P2). #79 (P3.3) and #80 (P3.4a) merged after that, at 08:32Z and 09:31Z today. I have **not** checked them independently; notes on them below come from their PR bodies.

Labels: **[run]** means I ran it or read it in the code myself. **[inferred]** means reasoning I haven't run. **[PR body]** means the author's claim, not checked by me.

## 1. Where things stand

- **P2 is complete at `d0c3baa`.** main.gd is **18,911 lines / 1,054 funcs** (target ≤ 900). P3 has started: after #79 and #80, main.gd is about 17,765 by the PR line stats **[inferred]**.
- **Gate at `d0c3baa` [run]:** 30/30 suites, **691 checks, 0 failed, 14 known**. Leak check 389 compared / 0 leaked. `--check-data` 39 files ok. Warnings 0. Economy and opening smoke pass.
- **Digests at `d0c3baa`, fresh profile [run]:**
  - replay NEO-777 seed 7: `a5aa794f…`, ending turn 178, hp [27,9,7], dug 6, kills 7.
  - procgen-off seed 7: `b761af14…`
  - motion: `f5efdc870953`
  - I re-ran the replay digest today and it matched.
- **Next:** finish P3 (presentation), then P4 (feature/content systems), **P5 (sim core, the riskiest, 2–3 weeks)** and P6 (docs and budgets). Since 27 Oct, features wait until after P6.

## 2. Open findings, ranked by impact

### 1. CI pins no digest (High; fix before more P3 moves and before P5 starts)

- **What:** the only workflow, `.github/workflows/deploy-web.yml`, runs check-data, the web export, `run_tests.py` and the opening smoke, then deploys. It compares no digest: grep for `digest` or `XDG` finds 0 hits **[run]**.
- **Evidence:** two intentional digest changes went through with only the authors' hand checks:
  - `efbcfab→c91982bf` (#68);
  - `c91982bf→a5aa794f` (#76, which changed 3 of the 8 autoplay digests).

  PROGRESS already lists **13 digests** to pin: 8 autoplay worlds, `--lab` and 4 `--explore`. own PR body shows the authors already produce this table by hand for every PR.
- **Why it matters:** P3 and P5 are long runs of "move-only" PRs. Today the only check that a move really is a move is the author's own table. In P5, a one-line behaviour slip in the turn loop would pass CI green.
- **Fix (small, about 40–60 lines plus a JSON file):**
  - Add `tests/golden.json` holding the 13 digests plus `b761af14` (procgen off).
  - Add a CI step that runs each one **with fresh `XDG_DATA_HOME`/`XDG_CONFIG_HOME`** (see #2) and fails on any mismatch.
  - A PR that changes behaviour on purpose updates the file in its own diff, so the change is visible in review.
  - Optional: a second, gameplay-only hash. author built one by hand (the digest minus log text, the voice RNG and the bark-only stats). With it, dialogue tweaks don't churn the gate.

### 2. The replay digest depends on the profile, and the replay suite depends on suite order (High; a trap inside #1)

- **Evidence [run, re-run today on `d0c3baa`]:**
  - `--autoplay=2000 --world=NEO-777 --seed=7` from an empty profile gives `a5aa794f…`.
  - The same command again, on the same profile, gives `926150e0…`. The end state is identical; only `settings.cfg` and `codex.cfg` changed between the two runs.
  - `--test=replay` run **alone** from an empty profile fails: `TEST GATE checks=8 failed=3`, with leaks in `TU`, `intro_skip_rect` and `ui_panels`.
  - It passes in `run_tests.py` only because earlier suites leave a profile behind.
- **History:** this predates #71. #76 fixed 2 of the original 5 failures (the same-game checks, through a bestiary reset inside `t_replay`). The CLI digest still drifts.
- **Why it matters:**
  - A golden-digest step that reuses a profile pins the wrong value, or flakes.
  - The replay suite can't be run alone or reordered, which is exactly what someone debugging a P5 regression will do.
- **Fix:**
  - Now: set fresh XDG dirs in the CI step.
  - Proper fix (small–medium): autoplay and `--test=replay` ignore the user profile, or reset codex/tutorial state at start. Also initialise `TU`, `intro_skip_rect` and `ui_panels` deterministically.
  - The cause (log lines tied to codex/tutorial state) is **[inferred]**.

### 3. The leak check is blind to module objects, and P3 is shrinking what it covers (Medium-high for P5)

- **What:** the in-process replay leak check compares Main's script variables. Module handles (`lay`, `panels`, `stagings`, `autopilot`, `bridge`, and now `motion`, `audio`, `overlays`) are on the keep-list as handles, so nothing inside them is compared.
- **Evidence:** PR body says compared vars fell from **389 to 380**, and the 9 dropped vars are no longer covered at all: `amb_os_players`, `snd_rng`, `mo_base`, `mo_flash0`, `mo_seg`, `mo_lng`, `mo_hide`, `mo_carry`, `cam_vis` **[PR body]**.
- **Why it matters:** P5 moves the sim state itself into modules. Then state carrying over between in-process games (New world, retries) would go unseen exactly where it does damage.
- **Fix (small–medium, about 30–50 lines):** have the harness walk `get_property_list()` on each module handle (or have each module expose `state_dump()`), and compare those too. Land it before P4/P5.

### 4. The digest skips terrain, gas and liquid (Medium for P1.5/P5)

- **Evidence [run]:** `state_digest()` at `main.gd:13660` hashes state, depth, turn, party (pos/hp/energy), enemies, corpse keys, items, stats, **log text**, light radius, fire keys and the RNG fingerprint. It hashes no tile grid, gas or liquid.
- **Why it matters:**
  - A map or sim change that alters terrain or fluids without moving any creature passes.
  - Because log text is hashed, every dialogue tweak churns the digest (that's what happened with #68).
- **Fix (small):** add hashes of the tile, gas and liquid arrays, and split out a gameplay digest that leaves out log text and the voice RNG. This changes the digest once, so do it in the same PR as #1.

### 5. CI exports the web build but never boots it (Medium)

- **Evidence [run]:** the workflow runs `--export-release "Web"` and deploys to surge. No step opens the build.
  - My own check: release and debug web exports of `d0c3baa` and of pre-#78 `4c3de0b`, served locally and opened in headless Chromium.
  - Results: both boot to the title screen with 0 page/script errors, and the debug `__ugcmd` round trip behaves the same on both.
- **Why it matters:** the web-only paths in main.gd never run in the headless suites: localStorage save, URL params, the seed prompt, reduced-motion. A web-only error there deploys straight to the public demo.
- **Fix (small, about 30 lines):** a Playwright step that loads the release export, presses through the title screen and fails on any console error. `tools/web_touch_smoke.js` already exists, so the step just needs the Node `playwright` package.
- **Not exercised by me:** touch input, the localStorage save, Safari/WebKit.

### 6. Dev code ships in the release build and can't be excluded (Medium; blocks a clean P2.12-style export)

- **Evidence [run]:**
  - `main.gd:16/18/20` `preload()` `scripts/dev/stagings.gd`, `autopilot.gd` and `bridge.gd`. All three ship in the release pack.
  - Tested at `863325a`: adding `scripts/dev/*` to `exclude_filter` exports fine (exit 0), then launch fails with `Preload file res://scripts/dev/stagings.gd does not exist`.
  - Also: `--autoplay`, `--explore`, `--test`, `--lab`, `--rangedemo` and `--ptdemo` are parsed at `main.gd:325–349` with **no `dev_hooks` check**. `dev_hooks` (`:324`) only gates the web `?lab` query and F9.
- **Why it matters:** release desktop builds accept dev and test flags. Dev code can't be stripped, and its size grows with every dev module.
- **Fix (small, about 20 lines):**
  - Turn the three preload consts into `load()` calls inside the existing lazy getters (`dev_stagings()` etc.), behind `dev_hooks`.
  - Gate the CLI flags the same way.
  - Then add `scripts/dev/*` to `exclude_filter`, and check that a release export launches.

### 7. Player bug: Halloran's letters and the appraisal slip can name the wrong depth (Medium for players; 1-line fix)

- **Evidence [run]:**
  - At `main.gd:16663`, `legend_get()` writes the depth into `R.items[id]["text"]` from `WPN.items[id].text`.
  - `R.items[id]` is the **same Dictionary** as `WPN.items[id]`, because the weapons loader shares the object instead of copying it. So the first world deletes the `{DEPTH}` placeholder from the source text.
  - Repro: `title_do("seed_new")` ×6 gave 3 of 6 worlds wrong (legend depth 2, slip says "depth 3").
  - Present on `c7003b5`, `4b94a1b` and `d0c3baa`.
- **Fix:** build the text from a pristine copy, e.g. `Data.dict("weapons")`, or `duplicate(true)` at load. I patched it locally and the slips were correct.
  - It does **not** explain finding #2 (tested).
  - Re-run the digests after the fix; whether any of them moves is **unverified**.
- **Why it matters beyond the bug:** data tables that share objects with runtime state are a trap for the remaining data moves.

### 8. Maps 1–3 are only exercised with procgen off, and check-data misses a deleted map (Low-medium)

- **Evidence [run]:**
  - Procgen is on by default, so the suite and the default digests never load `data/levels/1–3.txt`. Only the lab map 9 gets used, by the sim suite.
  - `Data.check_levels()` (`scripts/core/data.gd:150`) validates whichever maps exist. It only errors when there are none: with 9.txt deleted, check-data still says ok (38 files).
  - A missing 1, 2 or 3 is caught by nothing. Per the code it crashes only with procgen off **[inferred from code plus a reproduced missing-key error]**.
- **Fix (tiny):** `check_levels` requires 1, 2, 3 and 9. Pin the procgen-off digest `b761af14` in #1.

### 9. Test accounting hides changes (Low)

- **The 14 known failures sit under one label with no cap.** `tools/run_tests.py:78` collects `KNOWN` lines but never limits them, so a 15th known failure passes CI. Per the Oct 25 run, they're 3 underlying bugs at 320×320.
- **The check count no longer tracks coverage.** New tests fold into existing single checks (held-key test sits inside `anim`'s one check).
- **Fix (tiny):** fail CI if known > 14, or store the exact known lines and diff them.

### 10. #66: a held move key doesn't stop when an enemy comes into view (Low-medium for gameplay; needs a policy call)

- **Evidence [run]:**
  - `hold_tick()` (touch, `main.gd:2716`) stops auto-walking when `threats()` is non-empty.
  - `key_hold_tick()` (`main.gd:10400`) has no threat check, so a held arrow walks at 10 steps/s into a fight.
  - It isn't a regression, since the old OS key repeat didn't stop either.
- **Ambiguity:** the 27 Oct timeline (PROGRESS line 60) defers "the touch fixes" until after P6. Decide whether this keyboard safety fix counts as one of those. It's 2 lines mirroring `hold_tick`.
- I haven't checked whether #79 moved `key_hold_tick`; it did move `key_move_t` into `motion.gd`.

### 11. Smaller items (Low)

- **#68 fallback defaults don't match the data.** `bk_pace()` falls back to after_any 6, shared 30 and per_speaker 90 (`main.gd:17167–17169`). `barks.json` `pace` says 1, 20 and 60. There's no effect while the data is present, but the defaults should match it or log loudly.
- **No PR review on record.** GitHub shows 0 reviews on 80 (checked today); the only feedback is an automated Codex bot comment. Worth a human pass at least on P5 PRs.
- **Repo weight.** #63 put about 31 MB of art (`docs/art/`) into history permanently. Move future art to Git LFS or a separate repo; getting the space back would need a history rewrite.
- **Stale branches (checked today).**
  - `feat/playtest-fixes` at `abeadf46` (24 Oct): about 11.5k wiki lines that aren't on main.
  - `fix/deploy-workflow-yaml` at `c2d3e01` (22 Oct).
  - Merge or delete each.
- **Docs drift.**
  - `REFACTOR-STATUS.md` is frozen: it still says "P2 complete? Not yet" and quotes `efbcfab` 6 times.
  - Other `efbcfab` mentions: AUDIT ×1, PROGRESS ×1, `refactor/P2-finish-and-P3-brief.md` ×2.
  - Each PR writes its own PROGRESS row as "in review", so the table is always one PR behind (#78 was fixed by #79).
  - Suggestion: retire STATUS, or point it at PROGRESS.
- **Features landing mid-refactor (mostly resolved).** #65, #66 and #68 added code in regions that P3 later moved. The 27 Oct "features wait until after P6" rule addresses that; since then only fixes have landed (#76, #77).

## 3. Verified clean (per PR)

| PR | What | Verdict and evidence |
|---|---|---|
| #62 | P3.2 panels → `ui/panels.gd` | Pure move; suite, digests, leak 388/0 |
| #63, #67, #69 | Art and design docs | Docs only (#63 kept out of Godot by `.gdignore`) |
| #64 | P2.11a stagings → `dev/stagings.gd` | Pure move: all 477 removed lines are in the new file once `g.` is stripped |
| #65 | Single redraw + log-wrap cache | Intentional perf change; cache invalidation read; digests same. The draw path is untested **[inferred]** |
| #66 | Held key 10 steps/s | Intentional; values in `rules.json`; see finding #10 |
| #68 | Fewer barks | Intentional; digest moved exactly as claimed, same game end (turn 184) |
| #70 | P2.11b autopilot → `dev/` | Pure move: 174 lines verbatim apart from `g.`; sits cleanly on #68 |
| #71 | P2.10b replay helpers → `tests/` | Pure move; `state_digest` byte-identical (same hashed fields) |
| #72 | P2.12 dead vars, exclude `tests/` | Pack 4.90 → 4.65 MB, 0 test paths; the exported pack plays the same digest |
| #73 | P1.5a levels → `data/levels/` | Every row of maps 1/2/3/9 identical; procgen-off game identical (`b761af14`) |
| #74, #75 | P1.5b loaders → Data | My own dump of 35 tables is byte-identical (values, key order, int/float); load order unchanged |
| #76, #77 | `y` tile fix, pre-join weapons | Intentional; replay `a5aa794f` as claimed; procgen-off unchanged |
| #78 | P2.11c web bridge → `dev/bridge.gd` | Pure move (287 lines); browser-booted release and debug builds; test hooks same as pre-#78 |
| #79, #80 | P3.3 audio/motion, P3.4a overlays | **Not verified by me.** PR bodies claim identical gate, 13 digests and a browser run |

No direct pushes to main turned up in any check of 78. Every merge went through a PR, and where I compared them (75), the merged tree equals the PR head.

## 4. Recommended next actions

1. **Golden-digest CI step** (#1 + #2 + #9): pin the 13 PROGRESS digests plus procgen-off `b761af14`, run with fresh XDG dirs, and cap known at 14. Do it before the next P3 slice.
2. **Leak check into modules, and tiles/gas/liquid in the digest** (#3, #4). Do it before P4/P5 start moving sim state; it re-pins the digests once.
3. **Fix the `legend_get` aliasing** (#7). It's 1 line; re-run the digests after it.
4. **Make dev code loadable on demand and gate the dev flags** (#6), then exclude `scripts/dev/`. Add the **browser boot check** (#5) to CI in the same pass.
5. **Housekeeping:** decide on #10, add `check_levels` for required maps, retire REFACTOR-STATUS, and handle the stale branches and LFS.

## 5. Method (to reproduce)

- Every check ran on a fresh copy of main, verified file-by-file against GitHub's tree, then `--import`.
- Each check was the full `tools/run_tests.py` plus `--check-data`, `check_warnings.py`, the economy and opening checks, and the motion test.
- Digests: `--autoplay=2000 --world=NEO-777 --seed=7` with **fresh `XDG_DATA_HOME`/`XDG_CONFIG_HOME`**, run twice on the same profile to show the drift. For procgen off, set `rules.json` `procgen.enabled=false`.
- Move checks were mechanical: every removed main.gd line is matched in the new file once the `g.` prefixes are stripped.
- Web: official 4.7.2 templates, release and debug exports served locally, opened in headless Chromium.
