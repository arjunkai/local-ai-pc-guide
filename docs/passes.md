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

## Changes of 2026-12-22, second round: both pages

From a full pass on both pages (39 findings) and the owner's own notes. Not yet scored by a separate reader.

- **Prices:** the total now shows its range, dates, estimates and a link to sources. Corrected the Radeon R9700, Arc B70 and used RTX 3090 prices.
- **Model sizes** now come from the files on Hugging Face. Several were too low, and one model shown as fitting the Budget build does not.
- **Guide:** opens on the recommended build, "Before you buy" comes before the parts list, the training blocks that looked like data are gone, and the fans stop after four seconds.
- **Course:** two new Beginner lessons, the PC guide linked at the top, "Mark as done" separate from "Next lesson" and undoable, and a memory calculator that no longer contradicts itself.
- **Checked:** axe and the contrast scan on five lessons and the guide, light and dark at 1366x700 and light at 390x844, with no text failures. Also forced colors and JavaScript off on the guide.
- **Left for the owner:** the Claude credits block, the guide's repeated video list, and the build names. (Settled in the fourth round.)

## Changes of 2026-12-22, third round: the look of both pages

From the owner's notes, a full pass on both pages (38 findings) and a look at every section (17 findings).

- **One menu bar** at the top of both pages. The guide's sections moved to a list at the side, as on the course.
- **The computer was redrawn** and its floating labels, lines and details box became one list beside it. Pointing at a part or its row marks both. Nothing flashes or jumps.
- **Both pages share** a background, a bar, margins and link style. The accent marks only what is chosen and what fits.
- **Course:** progress sits above the lesson list, videos are smaller, answers show a tick or a cross, and the list no longer moves when a lesson is chosen or done.
- **Guide:** the price is said once, with its range. The model chart shows the chosen build's limit. The Ultimate motherboard's price is marked as its launch price, because no current one was found.
- **Checked:** 43 behaviour, accessibility and contrast checks on five lessons and the guide; layout scan at 2560, 1366 and 390 px.
- **Not checked:** a real phone, a screen reader, video playback on the live site, and a score from a separate reader since these changes.

## Changes of 2026-12-22, fourth round: facts, choices and finish

From the owner's notes and a full pass with production-pass 1.6.0 (16 findings) by a reader who had not been told what had changed.

- **Lessons:** 95 claims were checked against sources; 17 were reworded and 6 corrected. Each lesson now lists its sources.
- **Videos:** six main videos were replaced after comparing views, likes and makers and reading full transcripts. Lesson 2 plays 18 minutes of a longer talk. Sponsors are named.
- **Guide:** the middle build was called "Best for most", though the page's own source recommends a cheaper Mac to people who only chat. It is now "For training", with the Mac named beside the choices. One newer model was added, and one price updated.
- **PC drawing:** every part that can be pressed has the same outline, decoration is dimmed, and outlines are no longer cut off.
- **Removed:** the "Start at" row, the Claude credits block and the guide's repeated video list.
- **Behaviour:** links to other sites open in a new tab and say so; text no longer jumps when the font loads (0.26 to 0.01 on a phone); a video error clears once the video plays.
- **Checked:** 51 behaviour, accessibility and contrast checks; every outside link; phone, laptop and 2560 px; a measured comparison with the previous version.
- **Scores (0 to 4), before and after the fixes, by two different readers:** course: look 3 and 3, words 2 and 3, placement 3 and 3, figures 3 and 3. Guide: look 3 and 3, words 1 and 2, placement 2 and 3, figures 2 and 3. Both readers were AI. The second one's 15 faults were then fixed where they held up; one was four source links that this round had pointed at the wrong model.
- **Left as they are:** lesson text and boxes end at different widths; with JavaScript off the parts and models lists are hidden.
- **Not checked:** a real phone, a screen reader, and every video watched from start to end.

## Changes of 2026-12-22, fifth round: choosing a part

The owner found it hard to tell which part of the PC was selected. Pointing at a part and choosing it had looked the same.

- Pointing at a part brightens its outline. Choosing it draws an orange outline round it, tints it (the case gets the outline only), and lights its row in the list once. The choice stays marked while the pointer is elsewhere.
- The movement takes about half a second, does not repeat, and is off for people who ask for reduced motion.
- **Checked:** 53 checks; the animation frame by frame; no dropped frames on one desktop computer. Not checked on a real phone.
