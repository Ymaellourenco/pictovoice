# PictoVoice

**A voice for every child.** A free, offline, bilingual picture-based communication board (AAC) for
non-speaking children. Tap pictograms, build a sentence, and the device speaks it aloud.

Built for **Code for Change 2026** (HackathonForEveryone).

**Live app:** _add your Render URL here_

---

## The problem

Around **97 million people worldwide may benefit from augmentative and alternative communication
(AAC)** (Beukelman & Light, 2020, via ASHA). A UK epidemiological study puts the need at roughly
**0.5% of the population** (Creer et al., 2016, *IJLCD*), which maps to tens of thousands of people
in a country the size of Portugal.

Dedicated speech-generating devices routinely cost in the hundreds to thousands of euros, and the
polished AAC apps that families actually want are mostly English-only subscriptions. A child who
cannot say "it hurts" should not be waiting on a purchase order.

## What PictoVoice does

- **Tap pictures to build a sentence.** Each tap is spoken immediately; the speaker button says the
  whole sentence.
- **Context prediction without AI.** The next three suggested pictures come from three signals: the
  last picture tapped, the place the child selected (Home, School, Eating, Out), and the pairs this
  child uses most. The board adapts to the child, on the child's own device.
- **One-tap SOS.** A single large button speaks "I need help, please", plus six ready-made urgent
  phrases (in pain, scared, toilet, want mum, stop, thirsty).
- **Your own words.** Parents add custom words with an emoji or a cropped photo (grandmother's face,
  a favourite toy), stored locally.
- **English and Portuguese.** The whole interface, the pictogram labels and the spoken output all
  switch language.
- **Switch scanning.** For a child who cannot point accurately but can make one reliable movement:
  a highlight moves across the board on its own, and *any* tap anywhere on the screen, or the space
  bar, or an external switch, selects whatever is highlighted. The whole screen becomes one button.
- **Tap a past sentence to say it again.**
- **Accessibility built in.** Large-text and high-contrast mode, visible focus rings, `aria-live`
  regions, semantic buttons that work with keyboard and switch access, and haptic feedback on urgent
  phrases.

## Why it is different

**It genuinely works with no network, and no data ever leaves the device.** All 278 ARASAAC
pictograms are embedded in the page as base64, so there is nothing to download at runtime. A service
worker caches the app, so it installs to the home screen and opens as a normal app on a plane, in a
hospital basement, or on a phone with no plan.

There is no account, no server, no analytics and no cost. Settings, custom words and usage counts
live in `localStorage` on that one device. Privacy for a disabled child is not a feature here, it is
the architecture.

## Tech

Plain HTML, CSS and ES5 JavaScript in a single self-contained file. No framework, no build step, no
dependencies, no backend.

- `index.html` - the entire app, including the 278 base64 pictograms (~1.3 MB)
- `sw.js` - cache-first service worker
- `manifest.webmanifest` - PWA manifest, installable to the home screen
- `icon-*.png` - app icons

ES5 and zero dependencies are a deliberate choice: this has to run on the cheap, old, hand-me-down
Android phone a family already owns, not on a current flagship.

## Run it

```bash
git clone https://github.com/YOUR-USERNAME/pictovoice.git
cd pictovoice
python3 -m http.server 8000
# open http://localhost:8000
```

A service worker needs `http://localhost` or HTTPS, so opening `index.html` straight from the
filesystem works but will not register offline caching.

## Test offline

1. Open the live URL, let it load once.
2. Turn on airplane mode (or DevTools > Network > Offline).
3. Reload. The app still opens and still speaks.

## Limits, stated honestly

- It is not a medical or therapy tool and does not replace a speech and language therapist.
- Speech output uses the device's built-in `speechSynthesis` voices. If no Portuguese voice is
  installed, the app says so instead of failing silently.
- 278 pictograms across 11 categories. A full deployment needs therapist-designed page sets on top.
- Scanning currently uses a single fixed speed. Real switch users need an adjustable dwell time.

## Credits

Pictograms: **ARASAAC** (arasaac.org), Gobierno de Aragón, author Sergio Palao.
Licence CC BY-NC-SA, non-commercial use.

Interface style follows SOS Mais, an emergency app by the same author.
AI assistance: Claude (Anthropic).

## Author

Ismael Lourenço, Portugal.

## Licence

Code: MIT (see `LICENSE`). Pictograms remain under ARASAAC's CC BY-NC-SA terms.
