# Bus Buddies

A cosy colour-matching bus puzzle. No ads, no tracking, no accounts: one HTML file.

## How to play

- **Tap a bus** in the car park to drive it out. It needs a clear road ahead (follow its arrow).
  It drives round to a free **bay**.
- **Buddies** come out of a tunnel into two side queues, which top up the moving ring while it has room (the counter shows how full it is). The ring stays packed: when someone boards, everyone behind shuffles up, and newcomers join at the back, so each colour stays in one block. You only see who's in sight. They arrive in giant blocks of one colour, and when one passes a parked bus of their colour, they hop on (the fullest one first). Cars seat 20, vans 40 and long buses 60.
  A full bus toots and drives off. A bus parked for a colour that isn't coming yet just waits, so dig out the right buses in the right order.
- On the title screen, **Levels** lets you replay any level you've reached (with the stars you earned), and **Start over** goes back to Level 1 after asking.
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
in a shape (rectangle, oval, octagon, heart), then the generator plays it out to plan the queue: often
the next busload is for a vehicle buried under others, whose blockers have to wait in bays. It never
needs more bays than there are (keeping one spare), so every level can be finished without helpers.
