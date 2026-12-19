# Bus Buddies

A cosy colour-matching bus puzzle. No ads, no tracking, no accounts: one HTML file.

## How to play

- **Tap a bus** in the car park to drive it out. It needs a clear road ahead (follow its arrow).
  It drives round to a free **bay**.
- **Buddies** wait in long lines in the middle and step onto the pavement while there's room (the counter shows how full it is). They walk round, and when one passes a parked bus of their colour, they hop on. Cars seat 20, vans 40 and long buses 60; they leave once full.
- On the title screen, **Levels** lets you replay any level you've reached (with the stars you earned), and **Start over** goes back to Level 1 after asking.
  A full bus toots and drives off.
- Don't fill every bay with buses nobody on the pavement can board: that's **gridlock**.
- **Hold the pavement** (or press *Speed up*) to hurry everyone along.

Free helpers on every level (no ads, ever):

- 📣 **Call buddies**: everyone your parked buses are waiting for jumps to the front.
- 🅿️ **Extra bay**: opens one more bay.

Finish a level without helpers for 3 stars. Progress is saved on the device.

The 🎵 and 🔊 buttons switch the music and the sound effects on and off. Both are made live in the
browser (an original tune, marimba and bells over a light swing beat), so there are no sound files.
On an iPhone the ring/silent switch mutes them.

## Playing it

Open `index.html` in a browser, or host the folder anywhere static (e.g. GitHub Pages).
On a phone, use **Add to Home Screen** for a full-screen app with its own icon; after the first
visit it works offline.

`?level=N` jumps to a level.

## Files

- `index.html`: the whole game (canvas, synthesised music and sounds, the Fredoka font embedded)
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: home-screen app and offline support
- `FONT-LICENSE-OFL.txt`: Fredoka's licence (SIL Open Font License)

Levels are generated from the level number. The car park is tiled with blocks of parallel vehicles
in a shape (rectangle, oval, octagon, heart), then the generator plays it out: anything left boxed in
is turned round or towed away, so the car park can always be cleared. The crowd's colour groups come
in roughly the order the vehicles can get out.
