# V7.0 verification

- PASS: All local assets, links and anchors across 6 HTML pages resolve; IDs unique.
- PASS: Résumé SHA-256 matches supplied PDF exactly.
- PASS: No horizontal page overflow at 1440, 1024, 768, 390, 320 px.
- PASS: Applied AI filter and all five new screenshot dialogs passed.
- PASS: All six project filters passed.
- PASS: Five case study pages load at desktop and mobile widths.
- PASS: Mobile navigation opens and closes correctly.
- PASS: No uncaught browser JavaScript errors (external requests blocked).

Limitations: In-memory Chromium testing with actual HTML/CSS/JS and embedded local images; direct file navigation was blocked by the environment. External requests blocked. Live GitHub deployment, external analytics and AI application backends were not tested.
