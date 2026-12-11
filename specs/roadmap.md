# Roadmap and backlog: launch to done

| Field | Value |
| --- | --- |
| Status | **Draft, awaiting owner approval (CP-R)**. No lane starts until the owner approves this file |
| Written | 2026-12-11, against `main` at `d214e29` (`v1.6.1`, production) |
| Owner | Eric Thayer |
| Scope | Every open task in specs 001–008, plus the gaps that have no spec yet |

This file is an index, not a spec. It adds no requirements. Each item points to the spec and task that own it, and the spec-driven rules in [CLAUDE.md](../CLAUDE.md) and the [constitution](./constitution.md) still apply to every lane. Items marked **gap** have no spec yet, so their first task is to write one.

## 1. Where we are

- **Live, not launched.** The site serves on `work.ethayer.design` with the Swiss overview homepage (#33, #34), drafts hidden, static `/resume`, the 404 page, and cache headers. Launch means CP7c plus T617 (sharing the link).
- **Stale goals.** Two of the project's stated goals are already met: CP1 was approved on 2026-10-24, and the subdomain, static `/resume`, and cache headers shipped in spec 007. The edit layer is done through T395, except T389 (uploads) and T394 (their e2e).
- **Blocked since 2026-12-06.** The last status check asked whether to refresh PR #28 (the CP7b preview, built before the homepage changed) before the owner reviews it. Nobody answered, so T609 has been stalled. This roadmap assumes yes (R-01).
- **Open PRs.** #28 (CP7b preview, stale), #32 (spec 008 draft, awaiting CP8a), #35 (STATUS refresh, superseded by this PR's `STATUS.md`).

## 2. Definition of done

From the project goal, made testable:

1. **Launched.** CP7c is a go and T617 is done.
2. **Editable.** The owner can create, edit, upload media to, and delete any project from `/admin`, and see the deploy reach Live (CP4e approved).
3. **Locked.** Every approved surface has visual baselines at 390, 1280, and 1920 px in `tests/visual/`, and CI fails on drift.
4. **Accessible.** Zero axe violations on every route and state the e2e suite reaches, in Chromium, Firefox, and WebKit. VoiceOver and NVDA passes find no blocker.
5. **Within budget.** `npm run budgets` and Lighthouse CI enforce constitution V on every PR.
6. **Content complete.** No published card uses a placeholder, and each of the 7 drafts is either published or left hidden on purpose.

Ask Phase 2 (the live model) and WebMCP tools are **not** in done unless the owner adds them (D4).

## 3. Critical path

```
R-01 refresh #28 ─► CP7b (owner) ─► T612 restore drill ─┐
T610 monitor + alert (owner) ───────────────────────────┤
T615 devices, VoiceOver, previews (owner) ─► T616 ──────┴─► CP7c ─► T617 share ─► T618
```

Everything in the agent lanes below can run in parallel with this path, because none of it touches what CP7b reviews except through new PRs that merge **after** CP7c (rule L-3).

## 4. Owner decisions needed before lanes start

| # | Decision | Recommendation | Unblocks |
| --- | --- | --- | --- |
| D1 | Launch on the current homepage and do the v15 layout (spec 008) after? | **Yes.** 008 needs your artwork anyway, and holding launch for it adds weeks for no hiring-manager benefit | Launch path |
| D2 | Answer spec 008 DQ1–DQ4 and approve CP8a (PR #32) | Accept the spec's defaults, but first have Claude rebase 008 on what #34 shipped (R-60) | Lane F |
| D3 | Take baselines in stages: stable surfaces now, the homepage after CP8b, the walls after their own checkpoint | **Yes.** Baselining surfaces that are about to change means re-approving them twice | Lane B baselines |
| D4 | Is Ask Phase 2 (live model, $20 cap) part of done? | **No.** Ship Phase 1 (chips only), decide Phase 2 after a month of traffic | Lane E scope |
| D5 | Keep 005's rule that Ask Phase 1 waits for CP4e? | **Relax it.** Phase 1 shares no files with `/admin`; the gate only serializes work. Needs a one-line amendment to 005 tasks | Lane E start |
| D6 | Gate production deploys on tests (007 §2 finding: #17 went live before CI finished) | **Add `npm run check` to the Netlify build command.** No new infra, catches type, lint, and unit failures; e2e stays in CI | R-23 |
| D7 | Branch protection on `main` (open since 2026-11-07) | **No rule for now.** `/admin` publishes to `main` directly; D6 gives most of the safety | Nothing blocked |
| D8 | What does "refine the Experience and Projects walls" mean? | Give Claude 3–5 bullet points or a screenshot markup; Claude writes spec 010 from it | Lane G |
| D9 | The 7 drafts: finish each, or leave some hidden for good? | Decide per draft in R-82's table | Content done |

## 5. Lane rules

- **L-1 File ownership.** Each lane owns the paths listed for it. A lane that must touch another lane's path waits for that lane's open PR to merge, then rebases.
- **L-2 Shared files.** `src/index.ts`, `src/main.ts`, `src/views.ts`, `netlify.toml`, `package.json`, and `package-lock.json` take one-line, additive edits only, and the second PR to touch one rebases on the first. `STATUS.md` is edited only by Lane A; other lanes report in their PR body.
- **L-3 Launch freeze.** Between R-01 and CP7c, only Lane A and docs-only PRs merge to `main`. Other lanes keep PRs open and green. This keeps the CP7b preview and the T612 drill honest.
- **L-4 Checkpoints.** A lane stops at its next unapproved `CP*` and reports. It doesn't start the following task.
- **L-5 Evidence.** Every PR runs `npm run check`, and UI PRs also run `npm run budgets` and `npm run e2e`, with results in the PR body. No PR updates a file under `tests/visual/` without the owner's written approval on that PR.
- **L-6 One task per commit**, citing its `T###` or `R-##` ID.

## 6. Lanes

Legend: **Who** is `agent`, `owner`, or `both`. **Gate** is the checkpoint that must be approved before the item starts.

### Lane A · Launch (spec 007)

Owns `specs/007-launch/**`, `STATUS.md`, PR #28.

| ID | Item | Who | Gate | Depends on | Done when |
| --- | --- | --- | --- | --- | --- |
| R-01 | T609: refresh #28 on current `main` and re-report drafts, `/resume`, 404, the wall and homepage at 390/1280/1920 | agent | CP7a ✓ | — | #28's preview builds `d214e29` or later and the report table is re-run |
| — | CP7b: review the preview, which locks the 404 page | owner | — | R-01 | Approved in #28 |
| — | T610: uptime monitor, failed-deploy email, one test alert | owner | — | — | The test alert reached your inbox |
| R-02 | T612: merge #28, then one real restore and roll-forward per the runbook | both | CP7b | CP7b | Time to restore recorded, production back on latest |
| — | T615: iPhone Safari, desktop Safari, Firefox, VoiceOver, link previews | owner | — | R-01 | Results pasted in the thread |
| R-03 | T616: report every SC-L result as pass, fix, or accept | agent | — | T610, R-02, T615 | Table in 007 tasks |
| — | CP7c: go or no-go | owner | — | R-03 | — |
| — | T617: link from ethayer.design and LinkedIn | owner | CP7c | — | Link is public |
| R-04 | T618: first-hour and one-week checks; tick T074, note VoiceOver on T073 | agent | CP7c | T617 | `STATUS.md` updated |

### Lane B · Quality gates (001 T072, plus gaps)

Owns `.github/workflows/**`, `playwright.config.ts`, `tests/visual/**`, `lighthouserc.*`, `scripts/check-budgets.ts`, and the Netlify build command in `netlify.toml`.

T072 is one line with no plan, so R-20 writes one first.

| ID | Item | Who | Gate | Depends on | Done when |
| --- | --- | --- | --- | --- | --- |
| R-20 | **Gap.** Spec and plan 009 "Quality gates": browsers, Lighthouse CI thresholds, baseline surfaces and states, diff threshold, font and animation determinism in CI | agent | CP-R | — | 009 spec, plan, tasks merged; owner approves CP9a |
| R-21 | Firefox and WebKit projects in Playwright and CI | agent | CP9a | R-20 | All e2e and axe pass in three engines |
| R-22 | Lighthouse CI on the four 007 routes, failing below constitution V | agent | CP9a | R-20 | A PR that adds 30 KB of JS fails CI |
| R-23 | Production build runs `npm run check` (D6) | agent | D6 | — | A failing unit test stops a Netlify build |
| R-24 | Refresh the stale initial-JS baseline in `check-budgets` (STATUS note: +2,205 B warning) | agent | CP-R | — | No warning on `main`; the new baseline is recorded |
| R-25 | Baselines, stage 1: dialog, `/resume`, 404, footer, poster cards | both | CP9a, CP7b | R-21 | Owner approves the images in writing on the PR (constitution I.2) |
| R-26 | Baselines, stage 2: homepage | both | CP8b | R-25, Lane F | Same as R-25 |
| R-27 | Baselines, stage 3: Experience and Projects walls | both | CP10b | R-25, Lane G | Same as R-25 |
| R-28 | Lint and format pre-commit hooks (STATUS follow-up) | agent | CP-R | — | Hook runs on staged files; documented in README |

### Lane C · Admin media and publish (spec 004)

Owns `src/admin/**`, `src/components/admin-*/**` (including the new `admin-gallery`), `tests/e2e/admin-*`, `tests/e2e/github-*`, `netlify/plugins/**`, `scripts/smoke-publish.ts`, `scripts/media-cache.ts`.

| ID | Item | Who | Gate | Depends on | Done when |
| --- | --- | --- | --- | --- | --- |
| R-30 | T329 (agent half): a preview with a hand-dropped `media-src/<slug>/<name>.png`, and cold and warm build timings | agent | CP-R | — | The image renders on the preview; timings in the PR |
| — | T329 (owner half) and T327: paste the cache-restore and `encoded: 0` lines from the Netlify deploy log | owner | — | R-30 | Lines in the PR. Closes T327 |
| — | T352: admin-auth deploy-preview check | owner | — | — | Ticked in 004 tasks |
| — | CP4b: review the media-pipeline preview, answer MQ1–MQ4 | owner | — | R-30 | Approved |
| R-31 | T389: `<admin-gallery>` | agent | CP4b | — | 004 T389 acceptance |
| R-32 | T394: create, delete, gallery e2e and axe | agent | CP4b | R-31 | 004 T394 acceptance |
| R-33 | **Gap.** Spec and spike: production deploy status for `/admin`. Netlify's docs say commit statuses cover commit lists, but `b38ea3a` got none. Test the Netlify setting first, then fall back to polling the Netlify deploy API from `/admin` | agent | CP-R | — | Short spec in `specs/004-admin-editing/` naming the source; owner approves |
| R-34 | Implement R-33 | agent | R-33 approved | R-33 | A production publish on a scratch repo or preview reaches Live |
| R-35 | Smoke script image read-back (open from CP4d) | agent | CP-R | — | `smoke-publish.ts` reads back the PNG bytes |
| — | T396: real-token smoke test, one text edit and one upload to `main` | owner | — | R-32, R-34 | Both edits live, badge reaches Live |
| — | CP4e: review the full editor, answer EQ1–EQ7 and spec §12 | owner | — | T396 | 004 complete |

### Lane D · CSP and embeds (001 T077, code half)

Owns `scripts/csp.ts`, `scripts/check-frameable.ts` (new), the CSP header line in `netlify.toml`.

| ID | Item | Who | Gate | Depends on | Done when |
| --- | --- | --- | --- | --- | --- |
| R-40 | `check-frameable.ts`: each iframe source in content sends headers that allow framing | agent | CP-R | — | Runs in `content:check`; unit tested |
| R-41 | Generate `frame-src` from content data instead of the hand-written list (constitution VII) | agent | CP-R | R-40 | Adding an iframe project updates the CSP with no hand edit |

### Lane E · Ask Phase 1 (spec 005, T404–T410)

Owns `src/components/ask-*/**`, `src/core/ask/**`, `src/content/ask.ts`, `tests/unit/ask/**`, `tests/e2e/ask*`. Touches the header nav (`src/styles/header.css` and the nav builder) under L-2.

| ID | Item | Who | Gate | Depends on | Done when |
| --- | --- | --- | --- | --- | --- |
| R-50 | Amend 005 tasks per D5 | agent | D5 | — | Gate line changed |
| R-51 | T404–T408 | agent | D5 or CP4e | R-50 | 005 acceptance per task |
| — | CP5a: header item and dialog at 390/1280/1920 | owner | — | R-51 | Approved |
| R-52 | T409–T410 | agent | CP5a | — | 005 acceptance |
| — | CP5b: Phase 1 ships | owner | — | R-52 | Live |
| — | Personal topics for `about.json` (optional) | owner | — | — | — |

Phase 2 (T420–T428, CP5c) and WebMCP (T430–T432, CP5d) wait for D4.

### Lane F · Homepage v15 (spec 008)

Owns `src/components/site-home/**`, `src/components/site-hero/**`, `scripts/lib/overview-page.ts`, `tests/e2e/homepage.spec.ts`, `specs/008-homepage-v15/**`.

| ID | Item | Who | Gate | Depends on | Done when |
| --- | --- | --- | --- | --- | --- |
| R-60 | Rebase spec 008 on production. It says CP1, CP3, and CP6b lock the home design, but #34 already shipped the Swiss overview under 003 art-direction FR-235–237. List what v15 changes from what's live | agent | CP-R | — | #32 updated; the diff vs. live is a table |
| — | CP8a and DQ1–DQ4 | owner | — | R-60 | Approved in #32 |
| R-61 | 008 plan and tasks | agent | CP8a | — | Merged |
| R-62 | Implement 008 with the placeholder Career art (DQ1) | agent | CP8a, CP7c (L-3) | R-61 | 008 AC1–AC5 pass |
| — | Hero and banner artwork | owner | — | — | Files in `media-src/site/` |
| R-63 | Swap in the owner's artwork | agent | — | artwork | No placeholder art on `/` |
| — | CP8b: review the preview at 390/1280/1920 | owner | — | R-63 | Approved, then R-26 |

### Lane G · Experience and Projects walls (gap, plus 001 T075)

Owns `src/components/timeline-wall/**`, `src/components/wall-tiles/**`, `src/components/view-switch/**`, `scripts/lib/projects-page.ts`, `tests/e2e/wall.spec.ts`, `tests/e2e/projects.spec.ts`.

| ID | Item | Who | Gate | Depends on | Done when |
| --- | --- | --- | --- | --- | --- |
| R-70 | **Gap.** Spec 010 from the owner's direction (D8), folding in T075 (era rail) and the empty area right of the Education card at 1280 px (#28 note) | agent | D8 | — | Spec merged |
| — | CP10a: approve spec 010 | owner | — | R-70 | — |
| R-71 | Plan, tasks, and implementation | agent | CP10a, CP7c | — | Spec 010 acceptance |
| — | CP10b: review the preview | owner | — | R-71 | Approved, then R-27 |

### Lane H · Content

Owns `src/content/data/**`, `media-src/**`. After CP4e, the owner should make these edits in `/admin` instead of through Claude; that's the point of spec 004.

| ID | Item | Who | Gate | Depends on | Done when |
| --- | --- | --- | --- | --- | --- |
| — | T608: final portrait, alt text, and `HOME_TITLE`, `HOME_DESCRIPTION`, footer, and résumé copy | owner | — | — | FR-640 and FR-642 closed |
| R-80 | Commit T608 assets and copy | agent | — | T608 | `content:check` passes |
| — | Media for 9 placeholder cards: `cobank-design-system` (feature), `figma-token-pipeline`, `kyamedia-frameworks` (wide), `dli-mobile-learning`, `vr-design-system` (tall), and `accessible-components`, `dli-training-media`, `kentico-framework`, `responsive-modernization` (sm). CoBank items need clearance | owner | — | — | 0 published placeholders |
| R-81 | Process supplied media: encode, focal points, `content:check`, wall balance check | agent | — | owner media | Per card |
| R-82 | Draft triage table for the 7 drafts (`curiteva`, `madramps`, `map-course-launcher`, `motion-reel`, `qr-landing`, `safetyhive`, `workbench`): what each has, what it lacks, and proposed copy built only from facts in `resume.json` and project files | agent | CP-R | — | Table posted for D9 |
| — | D9 per draft, plus facts and media for the ones you publish | owner | — | R-82 | — |
| R-83 | Publish the chosen drafts (or the owner does it in `/admin`) | both | — | D9 | Each chosen draft published |

### Lane I · Manual accessibility (001 T073)

| ID | Item | Who | Gate | Depends on | Done when |
| --- | --- | --- | --- | --- | --- |
| — | VoiceOver (from T615) and NVDA passes over the core path and `/admin` | owner | — | — | Findings logged |
| R-90 | Fix findings, one task each, in the lane that owns the file | agent | — | findings | No blocker remains |

## 7. Parallel waves

| Wave | Starts when | Runs in parallel |
| --- | --- | --- |
| 1 | CP-R approved | A (R-01), B (R-20, R-23, R-24, R-28), C (R-30, R-33, R-35), D (R-40, R-41), F (R-60), H (R-82) |
| 2 | CP7b, CP9a, CP4b, D5 | A (R-02), B (R-21, R-22, R-25), C (R-31, R-32, R-34), E (R-50, R-51) |
| 3 | CP7c | Merges from waves 1–2 land. F (R-61, R-62), G (R-70, R-71) if D8 is answered, E (R-52) |
| 4 | Owner artwork, media, CP4e | F (R-63), H (R-81, R-83), B (R-26, R-27), I (R-90) |

Most of the elapsed time sits in owner items, not agent work. The owner queue, in the order that unblocks the most:

1. Approve this roadmap (CP-R) and answer D1–D9.
2. CP7b on #28 after R-01, then T610 and T615.
3. T329 log lines, T352, and CP4b.
4. CP8a on #32 after R-60.
5. Artwork, portrait, and card media, as they're ready.

## 8. Gaps found

| Gap | Where it should live | Item |
| --- | --- | --- |
| T072 has no plan: which surfaces, browsers, thresholds | New spec 009 | R-20 |
| Production deploy status for `/admin` (blocks T396) has no spec | 004 addendum | R-33 |
| Production deploys aren't gated on tests (007 §2 finding with no FR) | 009 | R-23 |
| The live homepage was specified inside 003 `art-direction.md`, and spec 008 misstates the current lock | 008 rebase | R-60 |
| "Refine the walls" has no spec or direction | New spec 010 | R-70 |
| `CLAUDE.md` doesn't point agents at this roadmap | One line in `CLAUDE.md`, if the owner wants it | — |
| Neue Haas Unica and rotating Swiss artwork | Parked; not in done | — |
