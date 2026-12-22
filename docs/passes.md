# Interface pass record

Made with the [production-pass](https://github.com/arjunkai/production-pass) skill, plugin version 1.3.0 (commit 2f2a9fe).

## Surfaces

Scores are Look, Words, Placement, Interaction, Access, States, Figures, each 0 to 4. They are one AI reviewer's judgement, made by the same reviewer that made the fixes.

| Surface | Last look | Last wording | Last interaction test | Score (L W P I A S F) | Open | State |
|---|---|---|---|---|---|---|
| Guide page | 2026-12-22, light and dark, 1366x700, 390x844, 320x700 | 2026-12-22 | 2026-12-22, pointer and keyboard | 3 3 3 3 3 3 3 | see "Left" | in progress |
| Course page | 2026-12-22, light 1366x700 and dark 390x844, all 11 lessons scanned, 1, 5 and 9 viewed | 2026-12-22 | 2026-12-22, by script and pointer | not scored | full pass not run | in progress |
| README on GitHub | none | 2026-12-22 | none | not scored | not viewed in both GitHub themes | in progress |

A second reading by a fresh AI agent, from captures taken before its findings were fixed, scored Look 3, Words 2, Placement 2, Figures 2, and left the rest unscored. The page has not been scored by a second reader since.

## Pass of 2026-12-22: guide page

Display density 1.5. Checks that need forms, accounts, saved work, drag, dialogs or a 3D scene do not apply.

### Fixed

- Part explanations appeared below the screen at 1366x700. The drawing now shrinks to fit.
- Nothing said the drawing could be pressed.
- The build could only be changed at the top, far from the parts and models it changes.
- The chosen build was lost on reload.
- Prices had no link to their source, and "collected December 22" sat over prices from September.
- The headline total showed false precision ($42,476); it now reads "About $42,500".
- A heading said the big card costs the most per gigabyte. Its own chart showed another card costing more.
- A model too big for the chart looked exactly as big as the chart.
- A bundle that could save about $4,100 was in small grey print.
- A model with 2 GB to spare looked the same as one with plenty.
- Three rows of matching text blocks became plain rows.
- Source links were 18 px tall; paragraph lines ran to 173 characters.
- Technical terms now follow a plain explanation.

### Measured

| | Before | After |
|---|---|---|
| Accessibility scan failures (axe-core 4.10.2) | 0 | 0 |
| Contrast failures (light and dark) | 0 | 0 |
| Part explanation visible on first screen, 1366x700 | no | yes |
| Places to change the build | 1 | 3 |
| Prices linked to a source, ultimate build | 0 of 10 | 7 of 10; the other 3 are estimates |
| Links or controls under 24 px | 28 | 7 |
| Rows of matching text blocks | 5 | 2 |
| Words on the page | 1,682 | 1,830 |

Before is the first published version, which already had an earlier, partial pass.

### After the pass, from the owner

- Video thumbnails on the new course page were blurry: 480 px images stretched to about 1,020 device pixels. Now 1280 px.
- The labels on the PC drawing were plain text stamped on the parts and scaled with the picture. They now sit beside it as callouts at normal text size, and the top row of parts is evenly spaced.
- The cooling hoses in the PC drawing looked like antennas. Redrawn with fittings at both ends.
- The orange first screen was jarring. The page is now neutral with a softer orange accent.

### Left, and why

- "The best PC for running AI at home" as the title. Owner's call; the second reader suggested "Choosing a PC".
- Two rows of matching text blocks (the basics, the training steps). Owner's call.
- Six video titles are 23 px tall, one under the 24 px target, with space around them.
- Not tested: a real screen reader, Windows contrast themes, JavaScript turned off, real phones, or any real reader.
- Repository: no license, topics or website link yet.
