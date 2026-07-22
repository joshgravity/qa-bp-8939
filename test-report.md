# Bobcat Pitch Page — Round 4 Hero-Fix QA Report

**Page:** `http://localhost:8080/private/bobcat` (Vite dev server, PasswordGate auto-bypassed on localhost)
**Branch:** `devin/1784667934-bobcat-pitch` · **PR:** #202 · **Commit:** `85f834c` (hero fix on top of Round 4 `cc54ec7`)
**Desktop viewport:** exact 1440px (verified `window.innerWidth === 1440`) · **Mobile:** exact 390px via Chrome DevTools emulation
**Recording:** `/home/ubuntu/screencasts/rec-e94451a6-03a9-4ad0-981b-0c2e779cd192/rec-e94451a6-03a9-4ad0-981b-0c2e779cd192-edited.mp4`

## Summary

**All focused gates passed.** The previously-failed hero gate now passes: the T66 answer intro renders in **exactly 3 lines** at 1440px (14px font, 592px measure) before the sponsored ad card. The wider hero grid (`md:grid-cols-[minmax(0,0.74fr)_minmax(0,1fr)] gap-12`) looks balanced with no overlap or squeezed copy column; no regressions found at 1440px or 390px; Dealer Moment still completes with the persistent conversion toast; console clean. The full Round 4 matrix (network tooltips, neutral report chips, engagement restructure, Custom Unit paths) was **inherited from the `cc54ec7` run**, not re-run, per instruction — the layout change does not plausibly affect those checks.

## Gate results

### ✅ PASS (was FAIL at cc54ec7) — Hero answer intro ≤3 lines at 1440px

Measured programmatically at exact 1440px viewport after the hero conversation completed:

```json
{"vw":1440,"width":592.46875,"height":67.171875,"fontSize":"14px","lineHeight":"22.4px","lines":3,"adCardBelow":true,"scrollW":1425}
```

- Intro renders in **3 lines** (67.17px / 22.4px line-height), computed font-size **14px** per the BobcatChat `text-[14px] leading-[1.6]` change.
- The sponsored ad card element follows the intro in the chat (`adCardBelow: true`).
- Visually: the wider chat mockup column is balanced against the hero copy; no overlap, no squeeze.

![Hero end-state at 1440px — 3-line intro before the ad card](https://app.devin.ai/attachments/d514be02-2180-4d2f-84d3-a5a8eda4c6c6/ss_f1576860.png)

### ✅ PASS — Desktop sanity at 1440px

- No horizontal overflow (`documentElement.scrollWidth` ≤ 1440); full-page scroll shows every section intact and visually coherent.
- Gallery overview renders; T66 tab streams the conversation with the 14px intro and renders the ad card cleanly.

| T66 product tab with 14px intro + ad card | Custom Unit recommendation (sanity) |
|---|---|
| ![T66 tab](https://app.devin.ai/attachments/4e085b14-817b-4791-997c-0483f83a665c/ss_bb8f8d6f.png) | ![CU recommendation](https://app.devin.ai/attachments/c76e5b04-5800-47a2-88f6-79fc4cbdbd7d/ss_6b7440e7.png) |

### ✅ PASS — Dealer Moment still completes with persistent toast

Full scripted sequence re-ran (auto-play + Replay): question → answer → sponsored ad → "Detected · Fargo, ND" → localized dealer line → cursor → browser frame → Request a Quote → toast **"Conversion event · quote_request ✓"**, which remained visible at rest.

![Dealer browser frame with persistent conversion toast](https://app.devin.ai/attachments/e0a8b843-8ad1-4226-b8bb-c46c1a3083ca/ss_dbca2653.png)

### ✅ PASS — Report / Network / Engagement render intact (visual sanity)

Fresh screenshots at 85f834c; content matches the Round 4 verified state (detailed checks inherited from the cc54ec7 run).

| Conversation Report | Network grid (unlabeled icons, no +20 tile) |
|---|---|
| ![Report](https://app.devin.ai/attachments/94f7a3cf-5e84-4f05-8c70-8a7ae76a03bb/ss_6d83735f.png) | ![Network](https://app.devin.ai/attachments/5a59b443-8807-4e5d-a10a-1403c0547a5b/ss_1e445e4c.png) |

![Engagement — two option cards + 2×3 grid](https://app.devin.ai/attachments/e4e3d6ee-a716-4245-b87c-4470b5d4737f/ss_1fcef59e.png)

### ✅ PASS — Mobile 390px sanity

- `document.documentElement.scrollWidth === 390` (no horizontal overflow).
- Hero chat mockup readable and not clipped; T66 product tab renders acceptably with the 14px intro and sponsored card; gallery tab bar scrolls.

| Mobile hero at 390px | Mobile T66 tab chat mockup (14px intro + ad) |
|---|---|
| ![Mobile hero](https://app.devin.ai/attachments/2606df1b-5bb4-445f-be45-7be3596cfa3c/ss_b45157aa.png) | ![Mobile T66 tab](https://app.devin.ai/attachments/835ff0ec-2c46-4f81-a931-84b60f977927/ss_94737aa4.png) |

### ✅ PASS — Console

No page errors across the desktop + mobile run. Only known noise: React Router v7 future-flag warnings, Chrome `GroupMarkerNotSet`/third-party-cookie notices, React DevTools suggestion, `[oaiq]` analytics debug logs (PostHog no-ops locally), Vite HMR debug.

## Inherited from the Round 4 run at cc54ec7 (not re-run)

Per instruction, the following passed at `cc54ec7` and were not repeated (85f834c only touches the hero grid and chat intro typography): network category-only tooltips and no-labels-at-rest checks, report neutral-chip programmatic scan and before/after copy, engagement two-option cards + 2×3 grid copy checks, Custom Unit outcome-map path coverage, mobile network/engagement stacking geometry.

## 19-angle screenshot set (85f834c state, local paths — all fresh this run)

1. Hero end-state (3-line intro + ad card): `/home/ubuntu/screenshots/ss_f1576860.png`
2. Full-page slice — hero (pre-stream): `/home/ubuntu/screenshots/ss_c22cb7d0.png`
3. Full-page slice — stats/gallery top: `/home/ubuntu/screenshots/ss_d933d487.png`
4. Full-page slice — dealer moment end/how-it-works: `/home/ubuntu/screenshots/ss_8cd54439.png`
5. Full-page slice — how-it-works/network: `/home/ubuntu/screenshots/ss_078a4da7.png`
6. Full-page slice — report/engagement: `/home/ubuntu/screenshots/ss_e6ef1125.png`
7. Full-page slice — next steps/footer: `/home/ubuntu/screenshots/ss_26d4f64d.png`
8. Gallery overview: `/home/ubuntu/screenshots/ss_7e35ab7c.png`
9. T66 product tab: `/home/ubuntu/screenshots/ss_bb8f8d6f.png`
10. Custom Unit mid-step (step 3 with picks): `/home/ubuntu/screenshots/ss_fec58eb2.png` (step 1: `/home/ubuntu/screenshots/ss_e674de61.png`)
11. Custom Unit recommendation: `/home/ubuntu/screenshots/ss_6b7440e7.png`
12. Dealer Moment question/answer: `/home/ubuntu/screenshots/ss_d4dba8c5.png`
13. Dealer Moment ad + Fargo chip + localized dealer: `/home/ubuntu/screenshots/ss_07209eff.png`
14. Dealer Moment cursor → CTA: `/home/ubuntu/screenshots/ss_fbb49041.png`
15. Dealer Moment browser frame: `/home/ubuntu/screenshots/ss_4e1b2af3.png`
16. Dealer Moment final persistent toast: `/home/ubuntu/screenshots/ss_dbca2653.png`
17. Conversation Report: `/home/ubuntu/screenshots/ss_6d83735f.png`
18. Network grid: `/home/ubuntu/screenshots/ss_1e445e4c.png`
19. Engagement block: `/home/ubuntu/screenshots/ss_1fcef59e.png`

Mobile extras: hero at 390px `/home/ubuntu/screenshots/ss_b45157aa.png`, T66 tab at 390px `/home/ubuntu/screenshots/ss_94737aa4.png`.

## Known limitations (unchanged from prior rounds)

- Analytics event delivery intentionally untested (no PostHog key locally; SDK no-ops, `[oaiq]` debug only).
- OG unfurl middleware cannot execute under Vite — verified by code only; needs a Vercel preview spot-check.
- Production page weight not re-measured this focused run (Round 2 estimate ~1MB prod).
