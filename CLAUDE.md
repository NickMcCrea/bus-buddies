# Bus Buddies

An ad-free colour-matching bus puzzle for phones: everything is in `index.html` (canvas game,
synthesised music and sounds, embedded font). It is served by GitHub Pages from `main` at
https://nickmccrea.github.io/bus-buddies/ and installed on a phone via Add to Home Screen.

## Workflow

- When a change is done and checked, always commit and push it straight away, to `main` too, since
  `main` is what the live site serves.
- Check visible changes with headless Chromium (Playwright) at a phone size, e.g. iPhone 13, and look
  at the screenshots. Audio can be checked by rendering it with an OfflineAudioContext and measuring
  peak/RMS (keep the peak under 1.0).
- Phones only allow sound to start inside a tap: never create or resume the AudioContext outside a
  user gesture (`unlockAudio()` runs on every tap).
- Bump the cache name in `sw.js` when the set of files changes.
