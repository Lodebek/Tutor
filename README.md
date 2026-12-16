# Tutor

**A mobile-first multiplication flashcard web app with hands-free voice input, timed rounds, and active correction.**

Try it live on phone or desktop: [https://lodebek.github.io/Tutor/](https://lodebek.github.io/Tutor/)

Tutor drills the 144 multiplication facts from `1 x 1` through `12 x 12` in any browser. There is no backend, no build step, and no API key to configure. You answer out loud or with the on-screen keypad (or keyboard on desktop), and the app tracks your progress across a 12 x 12 mastery grid saved in `localStorage`.

It installs as a Progressive Web App with a network-first service worker, so updates load on refresh or by tapping the version badge in the header. During hands-free voice play, it uses the Screen Wake Lock API to keep your phone awake, releasing automatically after 3 minutes with no speech or touch.

![Multiplication Gauntlet mobile preview](assets/app-preview.svg)

## How it works

Standard flashcards make it easy to guess quickly or tap past a missed card without thinking. Tutor adds a few guardrails to each round:

- **Locked active echo on misses**: When an answer is wrong, skipped ("I Don't Know"), or times out (10s, 15s, 20s, 30s, or 60s per card), the screen flashes red and the card flips to show the full equation. The keypad and microphone stay locked while the app speaks the correction aloud. There is no "Next" button: once speech ends, you must say or type the right answer while looking at the equation to move on.
- **Distance-aware feedback**: Wrong answers are grouped into three tiers based on the larger factor in the equation. An answer off by no more than the larger factor gets encouragement, one off by up to twice that gets a nudge to focus, and anything further gets a reset prompt.
- **Mental math tricks**: Every flipped card (and the optional Hint button on the front) shows a short way to derive that pair, such as `7 x 7 + 7` for `7 x 8`, stepping back from `10x` for 9s, splitting 12s into `10 + 2`, stepping up from `5x` for 6s, or doubling ladders for 2s, 4s, and 8s.
- **Commutative syncing and deck presets**: Hits and misses on `7 x 8` automatically update `8 x 7` in the 12 x 12 mastery grid. Deck presets cover All (1 to 12), True 36 Pairs (deduplicated pairs across factors 3 to 9 and 12), Boss 15 (15 harder upper-table facts from `6 x 6` through `12 x 12`), Core (3 to 12), Hard (6 to 12), Needs Work (weighted toward unseen, learning, and struggling facts), and custom per-factor toggles.
- **Expanding retry spacing**: Missed cards come back on an expanding retrieval schedule (after Landauer and Bjork, 1978): 1 card later, then 3 cards later, then 7 cards later before the card clears the round. Missing a stage 2 or stage 3 check resets it to stage 1. Settings also include single 1-card retry, classic 2 to 4 card retry, or off.
- **Fact families**: Switch between standard multiplication (`7 x 8 = ?`), missing-factor questions (`7 x ? = 56`), or a mix of both from the lobby or settings.

## Voice and privacy

Tutor uses the browser's built-in Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition` for speech to text, and `speechSynthesis` for spoken feedback). No third-party SDKs or paid backends are used, and mastery stats and settings stay in your browser's `localStorage`.

Speech recognition in Chrome on Android and Safari on iOS sends audio to Google or Apple for recognition rather than running offline on the device. If you prefer not to use voice, turn off Auto-Listen Microphone in Settings and answer with the keypad or keyboard.

To handle real speech cleanly, the voice engine:

- Pauses the question timer the moment a spoken number is heard, plays a short chime (so Android keeps microphone focus), and opens a 10-second confirmation banner ("Final answer: 20?"). Say "yes" or repeat the number to submit, say a different number to replace it, say "no" or "wait" to cancel and resume the timer, tap the buttons, or let the 10 seconds run out to auto-submit.
- Excludes common conversational homophones (`to`, `too`, `for`, `won`, `ate`, `free`, `oh`) so filler speech is not misread as numbers.
- Strips repeated questions spoken aloud in digit, word, commutative, or missing-factor form (such as `"seven times eight is"`), and joins paused compound numbers (`"fifty ... six"` to `56`).

## Tests

The test suites use Node's built-in test runner (`node:test`) with zero external dependencies.

Run the 24 unit tests (speech parsing, homophone filtering, question-echo stripping, commutative stats sync, expanding spacing queue, proximity feedback, mental math tricks, and voice confirmation):

```powershell
node --test tests/gauntlet.test.js
```

Run the 5 browser end-to-end tests (launches headless Chrome on Windows via CDP against a local static server to check continuous microphone lifecycle, voice confirmation, wrong-answer echo, mobile keypad viewport fit, and Screen Wake Lock):

```powershell
node --test tests/e2e-browser.test.js
```

## Files

| Path | What |
|---|---|
| `index.html` | Single-page PWA shell, lobby controls, 3D flashcard stage, keypad, mastery grid, and settings |
| `style.css` | Portrait-oriented dark theme, 3D card flip, countdown bar, and locked-state styles |
| `app.js` | Game state machine, spoken number parser, Web Speech coordinator, wake lock, and learning mechanics |
| `sw.js`, `manifest.json`, `icon.svg` | Installable PWA manifest and network-first service worker |
| `tests/gauntlet.test.js` | 24 Node unit tests for core logic |
| `tests/e2e-browser.test.js` | 5 headless Chrome end-to-end tests |
| `assets/app-preview.svg` | Dual-phone SVG preview of question and flipped echo states |

## License

[MIT](LICENSE)

## About

Built by [John Van Straalen](https://www.linkedin.com/in/john-van-straalen-6b16b65/) at
[Lodebek Computer Services LLC](https://lodebek.com). Twenty-five years shipping software: two decades in QA,
product management since 2020, and AI delivery for paying clients since 2024.

Want a tool like this built for your team? Get in touch at [lodebek.com](https://lodebek.com).
