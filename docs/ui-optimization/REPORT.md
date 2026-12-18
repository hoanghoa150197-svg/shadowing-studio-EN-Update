# UI Optimization Report – Shadowing Studio EN V1.0
Baseline: shadowing-studio-main.zip, index.html auth shell with base64 embedded app. No SDD or historical HTML present in archive. Scope: presentation only. Existing blue palette retained; no new external dependencies. Original four inner script bodies and all original inner IDs verified unchanged; outer script unchanged except RAW payload (verified separately). No git metadata supplied.

## Functional mapping
| ID | Function | Priority | New access | Test |
|---|---|---|---|---|
| F1 | Lesson selection/create/video | P2 | Import first card | T1 |
| F2 | Rename/delete/export XLSX/JSON restore | P3/P4 | Import > Quản lý, xuất và sao lưu bài học | T1 |
| F3 | CSV import/template | P3 | Import > Nhập tự động từ CSV | T3 |
| F4 | Manual sentence/IPA/translation/grammar, reorder, edit, CSV export | P1/P2 | Import main cards, side by side desktop | T2 |
| F5 | Shadowing sentence, IPA, meaning, playback, selection/save, progress | P1 | Study primary card | T2 |
| F6 | Speed, loop, voice, audio, show meaning, uploaded audio | P2 | Study options card | T1 |
| F7 | IPA mode and sizes | P3 | Study > Hiển thị IPA và cỡ chữ | T3 |
| F8 | Kokoro generation/cancel/status/audio packages | P2/P3 | Study AI card always accessible | T2 (cancel visibility only) |
| F9 | All sentences | P2 | Study list; hidden only in focus mode | T2 |
| F10 | Saved words edit/delete and XLSX/CSV export | P1 | Words tab | T1 |
| F11 | Auth, account, sync, conflict and backup | P2 | Outer shell unchanged access | T0 static only |

## UI01–UI12
UI01/04: heading 18–22px, body 15px, labels 13px; existing configurable sentence/IPA sizes preserved. UI02: study primary card plus options at desktop >=980px; mobile single column. UI03/08: native details for CSV, lesson management/export and IPA size. UI05/07: consistent 6–16px gaps/padding; shorter header and natural sentence height. UI06: play prominent, add selection secondary, destructive actions red with existing text labels. UI09: focus button expands study card, hides sentence list and selection instruction, keeps playback/settings/Kokoro accessible. UI10: wrapping rows, touch targets, responsive layouts. UI11: original colors, consistent radius and visible keyboard focus; reduced motion. UI12: unchanged script bodies/IDs and outer auth/sync code except RAW. No business data keys added; UI focus and disclosures reset on reload intentionally.

## Tests
T0 PASS: original three executable embedded scripts and IPA dictionary and original ID set preserved; outer logic comparison; JS syntax checked. T1 PASS: Chromium set_content before/after, all three tabs at widths 320/375/768/1024/1440; document scrollWidth equals viewport. Baseline and updated study screenshots at 375 and 1440. T2 PASS: added one sample sentence with mock localStorage; study showed 1/1; focus toggle preserved sentence and position, hid/restored list and retained stop and AI cancel. T3 PASS: IPA size value retained across details toggle, CSV control revealed and draft retained. Tests are isolated inner app, not authenticated end-to-end. IndexedDB access denied in both baseline and optimized browser context; direct navigation blocked by environment. No live network requests. NOT RUN: full auth/sync, persistent storage, real audio and Kokoro, real XLSX/CSV/JSON round trips, keyboard-only full flow, contrast audit, zoom 200%, long lists, device testing, PWA offline/update. No comprehensive regression claim.

## Deployment
Back up JSON and original audio, deploy archive contents to existing repository/origin. Cache name bumped, service worker logic otherwise unchanged. Rollback by restoring prior files/cache version. Keep browser storage intact. No actual deployment performed.
