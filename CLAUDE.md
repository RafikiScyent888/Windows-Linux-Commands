# CLI Command Arcade (Windows-Linux Commands) — project context

Read with `/root/.claude/CLAUDE.md`, which sets the rules and wins over this file: push to GitHub after each verified change,
AAA contrast on painted pixels, the royal palette, the program footer, Easier reading everywhere.

## What this is

82 Windows and Linux command-line commands as flashcards and four games (Match, Memory, Test, Blitz). Static, no build step;
GitHub Pages serves `main`. It is the acronym sites' engine (RafikiScyent888/Network-Acronyms and its siblings), copied before
their October fixes, with the commands in `js/acronyms-data.js` and `data/acronyms.json`. No theme switch: the page follows the
device's light or dark setting. Easier reading is the program's `cwp-easier-reading.js`.

## The accreditation pass (14 December 2026)

The owner, 14 December 2026: "Yes, start on the single study sites". Four of the acronym engine's own fixes, each approved by the
owner on the acronym sites, applied here with `patch` (Network-Acronyms commits):
- **e436d54, the Test**: a Back button (an earlier question comes back as answered, locked), and answers marked three ways (the
  colour, a rule down the edge, and the words "✓ Your answer: correct", "✓ The correct answer", "✗ Your answer: wrong").
- **f3c1bce, best scores** under this site's own name (`windows-linux-commands:best:<game>`); the old key was the A+ arcade's,
  shared by every acronym site at this address. The cards marked known likewise (`windows-linux-commands:flashcards:known`).
- **0548cea, the pause button** on the timed games only (Blitz, Match, Memory), with its icon and the word Pause (the icon drew
  0 wide, so it looked empty); dark mode's ghost buttons on a darker backing.
- **9227b5e, AAA**: deep royal green, red and silver tiles, royal blue main buttons, darker inks on the sky, the toast and a
  matched pair readable in both themes, nothing faded.

And on top of them:
- **The program footer** on every page; the site's own disclaimer (Microsoft, Linux, commands that delete data) stays above it
  as an aside (`.site-footer`).
- **A device set to dark**: the home page's disclaimer box kept the light theme's white wash under light lettering (1.8:1);
  only a page marked dark had the override. The acronym sites share this CSS: check them for the same fault.
- **Under the fixed sky** the page is the sky's deepest shade (`html { background: var(--sky-bot) }`), not the browser's white:
  a phone pulled past the end, or a capture of the whole page, showed light lettering on white in dark mode.

Before: 83 of 368 runs under the floor as the pages opened, 119 kinds after presses, 12 footer failures. After: none, light and
dark device, desk and phone.

## The Test fix (22 December 2026)

The owner: "Do the small fixes" (the acronym engine's Test fix, Network-Acronyms 13aa88e, held back from the December pass). Ported to
`pages/test.html` as on the acronym sites: a new test leaves out every command the student's last three tests asked (remembered in
this browser under `windows-linux-commands:test-history`; blocked storage only means nothing is remembered; a list too short tops up
from the test taken longest ago), and a wrong option is never the same command's other entry, never a definition the right one
shares, and no two options read the same. It matters here: `ping` and `nslookup` are each listed twice (Windows and Linux), so a
student could be marked wrong for a true answer. `verify/test-history.mjs` (ported, 23 checks): eight tests in a row, the key,
blocked storage, the top-up, fair options; its 8 plants all caught; the live page as it was fails.

## Checks: `verify/` (need Playwright and Chromium; not needed to run the site)

`bash verify/all.sh` runs them all and exits non-zero on any failure: the program's tools (see CySA-Sims' and Network-Sims'
CLAUDE.md for how each works and was calibrated), `aaa-theme.mjs` with the device set to dark, then the engine's own checks as
ported: `test-page.mjs` (`--plant=unlocked|nodisable|noword|noback|pale|sky`), `test-history.mjs`
(`--plant=noexclude|norecord|sharedkey|samemeaning|samedef|nofallback|sharedbest|bestunguarded`), `pause.mjs`
(`--plant=zeroicon|noword|clockruns|stillontest|escape`) and `contrast.mjs` (`--plant`, `--plant-sky`). On the original pages
the test-page check crashes (no Back button), pause fails 22 of its 40 checks (the empty button on every timed game, in both
themes; a button and a pause screen on Flashcards), and contrast fails on the inks and the sky.
