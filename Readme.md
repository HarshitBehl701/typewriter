# Typewriter

A timed typing speed test in the style of 10FastFingers. It runs entirely in the browser from a single HTML file, with no build step, no dependencies and no backend.

Pick a text type and a time limit, type the highlighted word, press space, and see your words per minute (WPM) and accuracy when the clock runs out.

## Features

- **Endless text.** Words are generated on the fly, so you never run out of material.
- **Five text types:**
  - **Words:** random common English words, with no word repeated back to back.
  - **Sentences:** readable-ish sentences from a Markov chain over a built-in corpus.
  - **Numbers:** dates, prices, percentages, emails and symbols.
  - **Code:** common programming tokens such as `=>`, `fetch(url)` and `SELECT`.
  - **Custom:** paste your own text (5 to 600 words). The test ends when you finish the last word.
- **Timed tests.** 15, 30, 60 or 120 seconds. The timer starts on your first keystroke.
- **Mistake handling option:**
  - *Mark it and keep going* (default): a wrong word turns red and you move on.
  - *Fix it before moving on*: space is blocked and the input shakes until the word is correct.
- **Live feedback.** The current word is highlighted, each letter turns green or red as you type, and the input box turns red when you go off track. Live WPM and a countdown sit next to the input.
- **Results.** Net WPM, accuracy, correct words, wrong words and right/wrong keystrokes. Buttons let you start a new test, retry the same text, or copy a one-line summary.
- **Restart vs new words.** Restart (or Esc) replays the same text. New words (or Tab) generates a fresh set.
- **Personal bests** saved per text type and time limit.
- **Results history.** Every finished test is added to a "Your results" table (date, text type, time, WPM, accuracy, correct and wrong words), newest first, with a summary of tests taken, best and average WPM. The last 200 tests are kept in your browser, and Clear history empties the table after a second click to confirm.
- **Favicon.** A built-in SVG icon (a white T with an amber caret on violet), embedded in the page, so there is no extra file to host.
- **12 themes:** six light (Lavender, Sky, Mint, Rose, Sunrise, Slate) and six dark (Violet night, Ocean, Forest, Ember, Graphite, Synthwave), plus a "Match my device" option that follows the system setting.
- **Anti-cheat basics.** Paste, drop and cut are blocked in the input.
- **Responsive and accessible.** Works on phones, respects reduced motion, has keyboard focus styles and labelled controls.

## Quick start

No installation is needed.

1. Download `typewriter.html`.
2. Open it in a browser.

To serve it locally instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/typewriter.html
```

## Deployment

It is one static file, so any static host works (Netlify, Vercel, Cloudflare Pages, GitHub Pages, S3, nginx).

**Laravel:** copy the file into `public/` and it will be served at `/typewriter.html`. Or move the markup into a Blade view and serve it from a route:

```php
Route::view('/typing-test', 'typewriter');
```

If you move it into Blade, wrap the inline `<script>` in `@verbatim ... @endverbatim` so Blade does not try to parse `{`, `}` and `$` characters in the code tokens.

## Controls

| Key | Action |
| --- | --- |
| Space | Submit the current word |
| Backspace | Delete a letter in the current word |
| Esc | Restart the same text from the beginning |
| Tab | Load new words |

You cannot go back to a word after submitting it.

## How scoring works

- **WPM (net):** `correct characters / 5 / minutes`. Only correct words count, and each correct word adds its length plus one for the space. Elapsed time is at least 1 second.
- **Accuracy:** `right keystrokes / total keystrokes`. Backspace is not counted. A wrong letter still counts against you after you correct it.
- **Correct and wrong words:** counted when you press space.
- **Custom text:** results are shown, but personal bests are not saved.

## Customization

Everything lives in the `<script>` block at the bottom of `typewriter.html`.

| What | Where |
| --- | --- |
| Word list for the Words type | the `WORDS` array |
| Source text for Sentences | the `CORPUS` string (more text gives more varied output) |
| Code tokens | the `CODE` array |
| Number and symbol patterns | the `NUMS` array of small generator functions |
| Available time limits | `TIMES` (for example `[15, 30, 60, 120]`) |
| Text types | `SRC` and the `GEN` object, which maps each type to a function returning `n` words |
| Themes | the `THEMES` array in the script. Each row is one theme: id, name, light or dark, then its colours. Add a row and it appears in the picker. |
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

If `localStorage` is unavailable (for example in some private modes), the app still works and simply does not remember anything.

## Browser support

Any current version of Chrome, Edge, Firefox or Safari, on desktop or mobile. It uses `color-mix()`, `inset`, and CSS custom properties, so very old browsers are not supported.

Fonts (Sora and DM Mono) load from Google Fonts. If they fail to load, the app falls back to system fonts.

## Project structure

```
typewriter.html   # markup, styles and script, all in one file
README.md
```

## Known limitations

- Best scores and results history are stored per browser and do not sync between devices. Clearing site data erases them.
- There are no accounts or leaderboards.
- It needs a network connection the first time to load the fonts, but works without one if system fonts are acceptable.
- Input is read from the text field's value changes rather than key codes, which makes it work with mobile keyboards, but IME composition for languages such as Chinese or Japanese has not been tested.
- Automated checks cover the typing logic (word submission, both mistake modes, timer end, endless generation, custom text, paste blocking). Layout and real mobile keyboards have not been tested automatically.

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