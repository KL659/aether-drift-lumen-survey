# Aether Drift — The Lumen Survey: make.fun submission package

- Competition: Make the best space exploration game (`best-space-exploration-game-20261204-1200`), $175, 50 places.
- Deadline: **2026-12-07 20:00 CST**. Packaged 2026-12-07 ~12:30 CST.
- Kit: `best-space-exploration-game-20261204-1200-kit` (downloaded and extracted 2026-12-07; kit files were read, never modified).
- Package directory: `~/workspace/goals/jeay-6-muse-side-hustle-methods/files/aether-drift-submission/`
- Target repo (already created by the user, public): https://github.com/KL659/aether-drift-lumen-survey

## What was built

The exact repo layout the competition expects:

| Path | What it is |
|---|---|
| `main.ts` | Hand-in program (Node 22, stdlib only). Written fresh in the packaging session: own header comments describing Aether Drift, own top-level logic; the `dossierRefusals`/`refusalReport` block is kept verbatim from the starter (it is the same block in every make.fun kit). Copies `game/` + `screenshots/` to the output dir and writes `dossier.json` with the vendored library, same caps as the starter. |
| `vendor/makefun-game.ts` | Kit copy, byte-for-byte, never modified. sha256 verified (see below). |
| `serve.ts` | Kit copy. Dev static server for `game/` on http://localhost:8080. |
| `LICENSE` | Kit copy (MIT, OSI-approved). |
| `game/index.html` | The game, verbatim (772,035 bytes). Single-file offline HTML, Three.js r149 inlined. |
| `screenshots/` | 4 real gameplay captures (see below). First by name is the cover. |
| `transcripts/` | 13 harness-recorded build sessions + the packaging session (added last) + `makefun-run.json`. See "Transcript status". |

Not included, deliberately: the kit starter's own `game/`, its screenshots and `shots.json` (our game has no `?shot=` support and our screenshots are real captures).

## File list (sizes + sha256)

```
LICENSE                                            1,095 babfa6d8ce941605e507993e42790165d6c98c48365eedbdcdd5350ed6e0ed55
main.ts                                           10,357 d6e6cfa50a8ba17bc8ed0638e4775ba0861ccc0339f2641bd1b923491172044c
serve.ts                                           2,612 f792cf3350c9b1789b2e576584b6db14000d20ab00cf05569fb4fe474b45522f
vendor/makefun-game.ts                            56,282 dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129
game/index.html                                  772,035 3bf49f8c640fd55e948ffd2884c23624160cd49bb83d7c3902ec1bfb0af9165b
screenshots/01-start-screen.png                 240,498 5feb1d0925013e09b2848e2824361b8a3261450e5599ba34ee5766bf631295c3
screenshots/51-flow-mine.png                    205,338 f96c1154d2c9b597f7d0632ce4e650573573286ef70e11bdfa2fe670d6c1af00
screenshots/59-zoom-in.png                      113,037 ea2b5f8e17f8897ed8a9c97dd3b798598b4f8010eb4d2dcce986cbbcb54e9d4b
screenshots/65-sparkles-strong-a.png            126,666 634b1ec4d6e587a87b7dfa8f410202716c3589b41318d16a86e3d40ca80f4619
transcripts/065f8968-a0fc-406c-a741-44170e334c3c.jsonl  399,054 61a96c96dffbf9d1297939f36f7f7fe84b6de8423af6eb09f5033c0a6862648c
transcripts/15595b61-142f-4e01-9794-0469f1ab3e0b.jsonl  208,681 a2214dea20027b1d33ede9725b8b6bfaf51d7a24875d135a26fce8771c2f6917
transcripts/26a4457d-a6bd-4e5e-a1fc-5da0eefd1dc6.jsonl  350,019 0386546f6db6a45fbd15d32f97c59ccbb4ac526ef510e9faeef56cfe4033581f
transcripts/3f979a06-f817-4569-8d60-3d4134707cff.jsonl  622,375 4c2fef78e323f610f112bec7df1f8fe2ad40c41f251d6f09a083cf511255cb93
transcripts/4bce5b42-be8e-4c18-bd2d-9238b407e0b3.jsonl  401,852 1dd91c19dae79e2d21971551688f85987da47e627914724f80e8f7cc9f65bc19
transcripts/54dfd869-c00d-46c1-8284-40d3d1fd1504.jsonl  495,983 eaa9541e9740bfd719a9dede4f6e6bcc94a8aa3c5207b5e542607f5b9896c950
transcripts/7ed5a694-27c2-4553-a98a-568b86773b13.jsonl   79,918 8c1cd315f58191946a565f82614267ae28c430f2fb302ec284358c918af3b6c0
transcripts/8b9f43a2-87ff-4a11-b265-92b4fa74baea.jsonl  358,532 d0ac03ed18e5af96f8d1eea7726a4e9c8f6a124c1c2b5ed60aae5e6bdf7fa355
transcripts/980304d0-f34e-4ff2-9546-45a3f8211ed5.jsonl  709,417 619f9b96656f05d95fa7d47b3b0bb11e279d1eaad93a8f97fdce3f7421733a9f
transcripts/a12369f1-2fa2-4dbc-a506-9ed355ed805c.jsonl  687,839 8ed2189e693be8e14d8fe823aa88238e5147f30b9ff581ace7185d1ff3c680f5
transcripts/a6eeb21c-61d2-48d0-a127-8ccbc5378fcf.jsonl  352,091 8d53dec95ba097af1bc980f9c31689bb461798f6bfbbc9a942b7b2ffdd4f3950
transcripts/c34d274b-491b-4c42-a118-ef6f0f1159c8.jsonl  361,601 8520d3c782406c013ab2ad23ab63bd147fab9e190199499985600cd7361772b2
transcripts/d7aa8a0f-a5ed-4ccd-baa1-c00d6ecf87cc.jsonl  406,549 5d30c5e36d585fb6c0db850344d2c5c224c8046fddf764c859e6d112cafd4a2e
transcripts/8a346dce-510e-4c76-8e4a-303278dc01ac.jsonl  704,926 7346052d45d031db378b0d32a6c5e69d749caa3e1e9f5b9f8594c2be4beacace
transcripts/makefun-run.json                      5,551 (run record; covers all 14 sessions)
```

Total package: 25 files, 7,685,600 bytes (~7.3 MiB). Well under every cap.

## Verification results (all run locally, 2026-12-07)

- Node: v24.22.1 (needs 22.18+ — pass).
- Local hand-in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` in a copy of the package — **exit 0, no refusals, `dossier.json` written (937,829 bytes, under the 1.5 MiB cap)**.
- Dossier byte-identical on re-run: two runs compared with `cmp` — **identical**.
- Dossier content: 4 images (cover = first screenshot by name), text 22,428 bytes; Game block: "Source files: 1 (772035 bytes)", "Vendored files: 0", "Totals: 1 files and directories (772035 bytes)"; source listed as `game/index.html (2878 lines, 772035 bytes)`.
- `game/index.html`: 772,035 bytes (≤1 MiB — pass); `game/` total 772,035 bytes (≤48 MiB — pass); 1 file (≤993 — pass).
- External references: the only URL string in the game is `http://www.w3.org/1999/xhtml` (the SVG/XML namespace inside the inlined Three.js, line 339) — **no `src`/`href`/import points at the network, no `fetch`/`Worker`/`importScripts` outside the Three.js library line, and the game never invokes the loaders that contain those calls**. The game loads nothing at runtime.
- Serve smoke test: `node serve.ts --port 8901` → `GET /` returns **200, 772,035 bytes, `text/html; charset=utf-8`**; path traversal (`/../main.ts`) does not leak files.
- `vendor/makefun-game.ts` sha256 matches the kit's value exactly (`dc671875…`).
- Screenshots: **no resize was needed**. All 4 are 1280×800 (long side 1280 ≤ 1280, short side 800 ≥ 480) and under 256 KiB each (240,498 / 205,338 / 113,037 / 126,666 bytes). First by name (`01-start-screen.png`) is the cover.

## Transcript status — read this before submitting

Transcripts are the one part of this package that is **not verified to pass the gate**. What is in `transcripts/` is the best honest option, not a bundle the kit produced:

- **What is included:** 13 genuine Muse harness-recorded session logs (`~/agents/<id>/sessions/<id>.jsonl`), copied byte-for-byte unchanged, covering the work that produced the final game file — optimization rounds 1–2, particle fix, steering fix, full 3D rebuild (coordinator + workers), effects/physics/zoom, planet/ground textures, dynamic stars, zoom + sparkles — plus the packaging session (8a346dce) that authored `main.ts`. All 14 sessions were created inside the competition window (2026-12-04 12:00 UTC → 2026-12-07 12:00 UTC). No MCP servers were used (no `mcp__` tool calls in any carried session). `makefun-run.json` declares all of this, including the gaps below.
- **What is NOT included, and why:**
  - **No token usage rows.** Muse session files record no usage. The usage rows live in Muse's internal database and were not extracted (that extraction was not part of this task). A bundle built from these sessions would carry no usage.
  - **No system prompt.** The user's standing privacy rule forbids sharing the system prompt / persona settings with anyone.
  - **No instruction files** (AGENTS.md, SOUL.md, MEMORY.md, …). Same privacy rule — they hold the user's private persona settings and personal facts.
  - **No parent chain.** The top-level session that started these subagents began 2026-12-03, before the competition opened, so it cannot be carried as evidence; it also holds unrelated personal content.
  - **No session for the original 2D authorship.** The original 2D game was built by the artifact builder (per the game's README); no Muse harness session for that original authorship was found. The carried sessions evidence everything after it: the two optimization rounds rewrote much of the 2D code (16 + 60 edits), the 3D rebuild regenerated the file through a build script the workers wrote, and the later fix rounds rewrote the starfield, textures and camera.
  - **Prompt text is empty in `makefun-run.json`.** The person's opening words for the game build live in the pre-window top-level session and cannot be quoted verbatim here; the subagent briefs that directed the work are the first messages of the carried sessions.
- **What this means:** the gate's transcript checks could not be run locally (that needs the site's `check` on a bundle + repo). The entry may be rejected on the transcript gate — most plausibly on the missing usage rows and the original-2D authorship gap — or it may pass on the strength of the 13 recorded sessions. **Do not treat the transcript part as verified.** If the site's submission check reports transcript failures, it will name each one with its fix; fix and resubmit before the deadline (up to 10 submissions per UTC day). The one fix that would need the top-level agent (not this packaging session) is attaching Muse usage rows to the sessions before bundling.
- **No transcripts were fabricated.** Nothing was written, rebuilt or summarized from memory to fill a gap; every file in `transcripts/` is a harness record as it was written.

## Upload steps (user's browser work — do this before 20:00 CST)

Repo: https://github.com/KL659/aether-drift-lumen-survey (public, created 2026-12-06; currently holds nothing, or the earlier game file + screenshots if you already uploaded them — replace with these).

1. Get this package onto your computer (download the folder or copy its contents).
2. On the repo page: **Add file → Upload files**. Drag in the whole package **preserving the folder structure**: `main.ts`, `LICENSE`, `serve.ts` at the root; `vendor/makefun-game.ts`; `game/index.html`; the 4 files in `screenshots/`; the files in `transcripts/`. (Dragging folders keeps their paths; if you upload files one by one, move them into the right folders afterwards.) Then **Commit changes**. If the repo already has an older `game/index.html` or screenshots, this overwrites them.
3. **README (required by the submission check):** create `README.md` at the repo root carrying the competition's three make.fun badges as images, linking to make.fun, with no `{owner}` placeholders left:
   - `https://make.fun/badge/best-space-exploration-game-20261204-1200.svg`
   - `https://make.fun/badge/best-space-exploration-game-20261204-1200/KL659/aether-drift-lumen-survey/rank.svg`
   - `https://make.fun/badge/best-space-exploration-game-20261204-1200/KL659/aether-drift-lumen-survey/reward.svg`
4. **GitHub About (required):** on the repo page, set the website to the competition page (`https://make.fun/bounty/best-space-exploration-game-20261204-1200`) and add the topic `makefun`.
5. **Claim file — only if needed:** if the make.fun account's linked GitHub login is **not** KL659, add `.makefun/owner.json` at the repo root holding `{"wallet": "E3no4hitepYedWmJN38auUaNhUcgV6hQAjgYxv2srJFN"}` (the verified Solana wallet). If GitHub KL659 is linked to the make.fun account, skip this.
6. Note the **commit SHA** of the upload (the commit page shows it).
7. **Submit on make.fun before 20:00 CST:** open the competition page, submit the repo URL + the commit SHA, title `Aether Drift — The Lumen Survey`, and upload the transcripts (the `transcripts/` folder contents) with the submission. Sign with the Solana wallet when asked (the wallet is already verified on-chain; the entry message is good for 10 minutes, so sign promptly).
8. Read the result: the site runs its checks (LICENSE, entrypoint, snapshot caps, transcript gate) and reports any failure with its fix. Fix and resubmit before the deadline if needed. Keep the submission receipt / submission id.
9. Tell the assistant the submission went through (or what check failed) so the goal can be closed.

## Honest caveats (summary)

- The game, dossier, screenshots and hand-in program are all verified locally and pass every cap the kit states. The serve test passes.
- The transcript gate status is **unverified** and has known gaps (no usage rows, no system prompt, no instruction files, no parent chain, no session for the original 2D authorship). The entry's paid-place eligibility depends on that gate, and only the site can judge it.
- The game file's Three.js is one 607,988-character line (line 339) — a minified library inlined as a single line. By line count it is negligible against the gate's line-based thresholds, but the gate's matching is the server's, not mine.
- Real-GPU performance was never measured (all verification ran under software rendering); the game is a single static file and plays offline.
