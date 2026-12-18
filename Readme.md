# Typewriter

A timed typing speed test. It runs entirely in the browser from a single HTML file, with no build step, no frameworks and no backend.

Pick a text type and a time limit, type the highlighted word, press space, and see your words per minute (WPM), accuracy and consistency when the clock runs out.

## Features

- **Endless text.** Words are generated on the fly, so you never run out of material.
- **Six text types:**
  - **Words:** random common or advanced English words, optionally with punctuation and numbers mixed in.
  - **Quotes:** a collection of well-known quotes, joined into one long passage.
  - **Sentences:** readable-ish sentences from a Markov chain over a built-in corpus.
  - **Numbers:** dates, prices, percentages, emails and symbols.
  - **Code:** common programming tokens such as `=>`, `fetch(url)` and `SELECT`.
  - **Custom:** paste your own text (5 to 600 words). The test ends when you finish the last word, and it is remembered for next time.
- **Timed tests.** 15, 30, 60 or 120 seconds. The timer starts on your first keystroke.
- **Difficulty (Words only):** Common everyday vocabulary or Advanced, longer and trickier words.
- **Include options (Words only):** punctuation, capitals and numbers can be mixed into the word list.
- **Mistake handling:**
  - *Move on* (default): a wrong word is marked and you move on.
  - *Strict*: space is blocked and the word shakes until it is typed correctly.
- **Live feedback.** The current word is highlighted, each letter turns green or red as you type, and the timer ring, clock, live WPM and accuracy update while you type (live stats can be hidden).
- **Results.** Net WPM, accuracy, consistency, raw speed, correct words, wrong words and right/wrong keystrokes, plus a WPM-over-time chart drawn on canvas and count-up numbers. A personal best is celebrated with confetti and a badge. Buttons let you start a new test, retry the same text, share or copy a one-line summary.
- **Restart vs new words.** Restart (or Esc) replays the same text. New words (or Tab) generates a fresh set. Enter starts a new test after finishing.
- **Personal bests** saved per text type and time limit.
- **Results history.** Every finished test is added to a progress table (date, text type, time, WPM, accuracy, correct and wrong words), newest first, with summary chips (tests, best, average, accuracy) and a small sparkline of the last 20 tests. The last 200 tests are kept in your browser, and Clear history empties the table after a second click to confirm.
- **Settings drawer.**
  - caret style: line, block, underline or off, with optional smooth caret movement
  - blind mode (do not colour mistakes while typing) and focus mode (dim every word except the current one)
  - font size S / M / L / XL
  - typing sounds with adjustable volume (generated with the Web Audio API, no audio files)
  - live stats toggle and confetti toggle
- **12 themes:** six light (Lavender, Sky, Mint, Rose, Sunrise, Slate) and six dark (Violet night, Ocean, Forest, Ember, Graphite, Synthwave), plus a "Match my device" option that follows the system setting.
- **Keyboard shortcuts dialog** in the top bar.
- **Anti-cheat basics.** Paste, drop and cut are blocked in the input.
- **Responsive and accessible.** Works on phones, respects reduced motion, traps focus in dialogs, has visible focus styles and labelled controls.
- **Favicon.** A built-in SVG icon (a white T with an amber caret on violet), embedded in the page, so there is no extra file to host.

## Quick start

No installation is needed.

1. Open `index.html` in a browser.

To serve it locally instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```

## Deployment

It is one static file, so any static host works (Netlify, Vercel, Cloudflare Pages, GitHub Pages, S3, nginx).

**Laravel:** copy the file into `public/` and it will be served at `/index.html` (or rename it, for example `typewriter.html`). Or move the markup into a Blade view and serve it from a route:

```php
Route::view('/typing-test', 'typewriter');
```

If you move it into Blade, wrap the inline `<script>` in `@verbatim ... @endverbatim` so Blade does not try to parse `{`, `}` and `$` characters in the code tokens.

## Controls

| Key | Action |
| --- | --- |
| Space | Submit the current word |
| Backspace | Delete a letter in the current word |
| Esc | Restart the same text from the beginning (or close a dialog) |
| Tab | Load new words |
| Enter | Start a new test after finishing |

You cannot go back to a word after submitting it.

## How scoring works

- **WPM (net):** `correct characters / 5 / minutes`. Only correct words count, and each correct word adds its length plus one for the space. Elapsed time is at least 1 second.
- **Raw speed:** `total keystrokes / 5 / minutes`, including mistakes.
- **Accuracy:** `right keystrokes / total keystrokes`. Backspace is not counted. A wrong letter still counts against you after you correct it.
- **Consistency:** derived from the standard deviation of per-second WPM samples (`100 - sd / mean * 100`).
- **Correct and wrong words:** counted when you press space.
- **Custom text:** results are shown, but personal bests are not saved.

## Customization

Everything lives in the `<script>` block at the bottom of `index.html`.

| What | Where |
| --- | --- |
| Word list for Common difficulty | the `WORDS` array |
| Word list for Advanced difficulty | the `HARD` array |
| Source text for Sentences | the `CORPUS` string (more text gives more varied output) |
| Quotes | the `QUOTES` array |
| Code tokens | the `CODE` array |
| Number and symbol patterns | the `NUMS` array of small generator functions |
| Available time limits | `TIMES` (for example `[15, 30, 60, 120]`) |
| Text types | `SRC` and the `GEN` object, which maps each type to a function returning `n` words |
| Mistakes / difficulty options | `MODES`, `DIFFS` |
| Caret styles / font sizes / default settings | `CARETS`, `SIZES`, `SET_DEF` |
| Theme colours | the `THEMES` array inside the theme block. Each row is one theme: id, name, light or dark, then its colours. Add a row and it appears in the picker. |
| Fonts | the `--ui` and `--mono` CSS variables |

To add a new text type, add a function to `GEN`, add its name to `SRC`, and it will appear in the Text selector.

Avoid apostrophes and curly quotes in anything you add to `WORDS` or `CORPUS`, because they are awkward to type on most keyboards.

## Data and privacy

Nothing is sent anywhere. The app stores a few small values in `localStorage` in your browser:

| Key | Contents |
| --- | --- |
| `tw2-best` | Best WPM per text type and time limit |
| `tw2-history` | Your last 200 test results |
| `tw-theme` | Your chosen theme (empty means match the device) |
| `tw3-prefs` | Selected text type, time limit, difficulty, mistake mode and include toggles |
| `tw3-settings` | Settings drawer options (caret, blind/focus mode, font size, sounds, volume, live stats, confetti) |
| `tw3-custom` | Your saved custom text as a list of words |

Older history and best entries saved under `tw2-best` and `tw2-history` by previous versions still load and render.

If `localStorage` is unavailable (for example in some private modes), the app still works and simply does not remember anything.

## Browser support

Any current version of Chrome, Edge, Firefox or Safari, on desktop or mobile. It uses `color-mix()`, `inset`, and CSS custom properties, so very old browsers are not supported.

Fonts (Sora and JetBrains Mono) load from Google Fonts. If they fail to load, the app falls back to system fonts.

## Project structure

```
index.html   # markup, styles and script, all in one file
Readme.md
```

## Known limitations

- Best scores, history and preferences are stored per browser and do not sync between devices. Clearing site data erases them.
- There are no accounts or leaderboards.
- It needs a network connection the first time to load the fonts, but works without one if system fonts are acceptable.
- Input is read from the text field's value changes rather than key codes, which makes it work with mobile keyboards, but IME composition for languages such as Chinese or Japanese has not been tested.
- Typing sounds depend on the Web Audio API and only start after a user interaction, as required by browsers.

## License

This project is released under the MIT License.

```
MIT License

Copyright (c) 2026 Harshit

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
