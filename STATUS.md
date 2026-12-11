---
state: active
updated: 2026-12-11
updatedBy: claude
---

## Left off

- **Roadmap (2026-12-11, draft for owner approval):** [specs/roadmap.md](specs/roadmap.md) lists every open item from launch to done, in parallel lanes with owners, gates, and done criteria. No lane starts until the owner approves it (CP-R) and answers D1–D9.
- **Active feature: [spec 007, Launch](specs/007-launch/spec.md).** The owner approved CP7a on 2026-11-07 with the default answers to LQ1–LQ5.
- The site is live on `work.ethayer.design` (T602, T603). Production is on `d214e29` (latest tag `v1.6.1`), which includes the refined Swiss artwork (#33) and the approved Swiss overview homepage (#34).
- Open PRs: #28 (T609, the CP7b deploy preview, built 2026-11-19 before #33 and #34, so it needs `main` merged in before review), #32 (spec 008, homepage v15, draft for CP8a), and #35 (an earlier STATUS refresh, superseded by the roadmap PR).
- Done for launch: drafts hidden, static `/resume`, the 404 page and cache headers (T604–T606), the rollback runbook (T611), the production `curl` list (T613), and Lighthouse on production (T614: Performance 99–100 on all four routes, CLS 0; the skip-link fix shipped in #26).
- T607 decided 2026-11-08 (owner): the five large cards keep placeholders at launch, and real media comes through `/admin` once the CMS works. The Swiss share is accepted at about 33 %.
- Merged earlier: specs 001–003 and 006, spec 004 `content-json`, `admin-auth`, `github-publish`, and `edit-layer` through T395 (#17), and the Ask pure core and draft content (#18, #19). Releases are tag-on-merge (`.github/workflows/release.yml`).

## Next step

- Owner: approve [the roadmap](specs/roadmap.md) (CP-R) and answer D1–D9.
- Then wave 1 runs in parallel. On the launch path, R-01 = T609 (Claude): refresh PR #28 against current `main`, re-run the checks at 390, 1280, and 1920 px, and hand it to the owner for CP7b.
- T608 is deferred (owner, 2026-11-19) until a new portrait image is ready. The footer keeps the placeholder portrait until then.

## Blockers

- `/admin` uploads (T389) wait for CP4b. This doesn't block launch: media can be committed to `media-src/<slug>/`.
- Netlify posts no commit statuses on production deploys, so T396's badge can't reach Live until this is solved. This is also after launch.

## Waiting on

- Owner, for launch: CP7b on PR #28, T610 (uptime monitor and failed-deploy email) and T615 (device, VoiceOver, and link-preview checks). Then T616 (Claude) and CP7c.
- Owner, for spec 008 (PR #32): CP8a and DQ1–DQ4 (Career art, copy strings, the new checkpoint, art bleed). The owner makes the banner and hero art by hand.
- Deferred by the owner (2026-12-06): refining the Experience and Projects walls comes after launch.

## Open decisions

- Launch with the placeholder portrait, or hold CP7c until T608's new portrait arrives? FR-640 and FR-642 stay open until then. · since 2026-11-19

- Should a licensed face like Neue Haas Unica replace Hanken Grotesk later? It stays for launch (007 §5). Switching would be an owner-approved design change. · since 2026-10-23
- Should the Swiss artwork stay fixed, or should the cards that get one rotate? It stays fixed for launch (007 §5). · since 2026-10-23
- How should production get deploy status for `/admin`? Netlify's commit statuses, or something else? Needed before T396. Found in PR #11. · since 2026-10-25
- Should `main` get branch protection? `/admin` publishes directly to it, so a rule would need a bypass (007 §5). · since 2026-11-07

Resolved: a static `/resume` page is part of spec 007 (FR-615).

## After launch

[specs/roadmap.md](specs/roadmap.md) replaces the single queue in [007 tasks](specs/007-launch/tasks.md#after-launch) with parallel lanes: quality gates (T072, new spec 009), admin media and publish (T329, CP4b, T389, T394, deploy status, T396, CP4e), CSP and embeds (T077), Ask Phase 1, homepage v15 (spec 008), the walls (new spec 010, with T075), content, and manual accessibility (T073). Gaps with no spec yet are listed in roadmap §8.

Other notes:

- T327's code is shipped, and production deploy `6aefed03` reports `plugin_state: success`, so Netlify loads the plugin. The cache-restore and `encoded: 0` lines are in the deploy log, which only the owner's Netlify dashboard shows (T329). T352's acceptance still needs confirming.
- Open from CP4d: an image read-back in the smoke script, on the first real publish.
- Owner, for spec 005: check the T399 wording, and add any personal topics to `about.json`. Phase 2 needs a dedicated Anthropic workspace with the $20 limit (T427).
- Owner assets: the Unity capture of the VR design system, the motion-reel source for an 8-second loop, and CoBank and Threecolts screenshots if cleared.
- `check-budgets` warns that initial JS is +2,205 B over its old baseline (FR-358 allows +307 B). The baseline is stale. Initial JS is 21.2 of 25 KB.
- Lint and format hooks: content and code come from several parallel branches.

## CP4d smoke publish

Done 2026-11-01 and approved. Kept so the run can be repeated against the scratch repo.

`scripts/smoke-publish.ts` (PR #11) calls the real `github-publish` module against a scratch repo, because `/admin` only signs in to the site repo. It refuses the site repo and classic `ghp_` tokens, and never prints the token.

1. Create a **private** repo `ericthayer/admin-sandbox` with a README, so `main` exists. No rulesets or branch protection.
2. Create a fine-grained token for that repo only: Contents **Read and write**, Commit statuses **Read-only**, 7-day expiry.
3. With Node 22.18 or later and no install needed:
   ```bash
   ADMIN_SANDBOX_TOKEN=github_pat_… node scripts/smoke-publish.ts
   ```
4. Expect, in order, each with a commit URL: `readHead`, a create commit (`src/content/data/projects/smoke-test.json` plus `media-src/smoke-test/cover.png`), a `readFile` round-trip with "é", an update and read-back, a delete of the JSON and folder ending in `not-found`, then `watchDeploy` for about 12 s ending `queued → unknown: timeout` (there is no Netlify on the scratch repo).
5. If it fails: `unauthorized` means a wrong or expired token, `no-access` on the deploy step means Commit statuses isn't Read-only. `SMOKE_REPO=owner/name` points it at another scratch repo.
6. Paste the output into the project, then revoke the token. The repo can stay for later runs or be deleted.
