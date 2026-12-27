# Peeko Gaming · Cisco-style QA
**Date:** December 26, 2026 (Eastern)  
**Site:** https://twistedfocus13.github.io/gaming/  
**Status:** Repairs prepared and source-tested. Repository access granted at 10:34 p.m. Eastern; release adds only compatibility files and assets. Full authenticated browser/device and cloud sync verification remains separate.

## Baseline
- Standalone Gaming root returned HTTP 200; its published encrypted index matches Git blob 195a29bb4b302bf33d1e87d43ee5dbc5691bad43, main commit 7497b165… and the native locked build.
- Three referenced assets returned HTTP 404: manifest.json, icon-192.png, and td-recovery-patch.js. The live unlocked screen displayed the Teacher Desk recovery warning because the compatibility hook was missing.
- The native generator reuses the Teacher Desk wrapper and publishes only index.html and .nojekyll; the Gaming-specific compatibility file and web app assets can be added without altering the encrypted index, game data, or native source.

## Source regression matrix
All **12 source tests passed** with the repair (1/12 passed on baseline). Real native source was exercised using synthetic game data, mocked DOM and mocked network; no real saves or game actions were issued.

| Test | Baseline | Candidate |
| --- | --- | --- |
| New tabletop campaign | Missing arrays caused a map exception | Initializes players/story; add-character UI renders |
| Empty or populated WoW warband | Empty list caused a manual-data exception | Empty placeholder; populated two-character fixture renders |
| Malformed photo path | Invalid escaped path threw URIError | Safely ignored; valid path still resolves |
| Narrow layout | 300px fixed minimum and inflexible center track | Shrinking CSS tracks; static source check |
| Book/sheet deep links | Malformed indexes threw | Invalid links ignored; two valid handler calls |
| Unsupported online photo upload | HTTP 200 falsely signaled success | HTTP 501 indicates unsupported |
| Rejected save | HTTP 200 falsely signaled success | HTTP 503 and persistent visible alert |
| Quiet Armory refresh offline | Unwanted save, disabled button, error persisted | No save/no persisted error; button restored; successful refresh still saves |
| Cloud read failed | One unsafe PUT could overwrite current records | No PUT, reports not saved |
| Malformed cloud record | One unsafe PUT could overwrite current records | No PUT, reports not saved |
| Valid newer cloud record | One PUT after load | One PUT after load |
| Rapid successive saves | Two simultaneous writes | Serialized writes and increasing timestamp |

## Candidate release
- td-recovery-patch.js: scoped to Gaming; all 18 exact source anchors matched once. Dependent cloud changes applied atomically as a group; no data/password/network access by the patch itself. The hook remains idempotent, leaves other HTML unchanged, and skips ambiguous or incomplete groups.
- manifest.json: relative Gaming-only scope and start URL; 192px and 512px validated PNG icons restore the missing install assets.
- patch-selftest.cjs: local syntax/synthetic hook self-test, idempotence, non-Gaming isolation, duplicate match, incomplete dependent group.

## Remaining verification
- GitHub connector initially returned HTTP 403 "Resource not accessible by integration." The owner enabled Gaming repository access at 10:34 p.m. Eastern. No encrypted index upload, alternate token, or sharing change was required.
- No actual live cloud writes, remote API requests, or real game changes were made. Cross-device concurrent-write conflict prevention, server-enforced authorization and correct scope of shared GitHub Pages local storage are architectural follow-ups; single-device serialized writes do not solve all cross-device conflicts.
- A representative browser fixture using exact affected styles and component structure found WoW tabs clipped at 320, 390, and 430px; the compact-tab correction passed all 11 simulated sizes. Full authenticated functional browser workflows, real cloud synchronization and physical devices were not tested. After authorized publication verify live static assets and absence of incorrect recovery banner, then retest isolated workflows across phone, tablet, desktop and ViewSonic sizes before claiming full deployment success.

## Deployment plan
Check that main and the original encrypted index are unchanged; add only the patch, manifest, icons, and QA documentation (test source stored as inert text on public Pages). Use a non-forced branch update with expected SHA. Verify all published bytes and the unchanged encrypted index. Future native regeneration must preserve the additive compatibility assets; if the source changes, re-evaluate the exact matching guards.

## Responsive follow-up
- Exact affected styles plus representative synthetic component DOM tested in Chromium: 320×568, 390×844, 430×932, 624×780, 768×1024, 844×390, 1008×512, 1280×720, 1513×768, 1920×1080, and 960×1080. Initial candidate 8/11; compact mobile tab and equipment rules 11/11, no card, tab or weapon clipping. No private data touched. The verified browser fixture is not a full production-page walkthrough.
