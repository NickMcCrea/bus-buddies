# Bus Buddies

A cosy colour-matching bus puzzle. No ads, no tracking, no accounts: one HTML file.

## How to play

- **Tap a bus** in the car park to drive it out. It needs a clear road ahead (follow its arrow).
  It drives round to a free **bay**.
- **Buddies** stand packed in a ring above the bays (an oval, a heart or a square, changing from level to level), three abreast, and the ring keeps turning. At the bottom is the way out: anyone whose bus is parked walks down to it (the fullest bus of their colour first). Two big queues come in from off the top of the screen and pour into the empty places as they pass, so you only see the front of what's coming. The left queue empties first; then the ring eases round the other way and the right queue takes over. People arrive in blocks of one colour, about one vehicle's worth each, so the ring shows lots of colours at once (up to ten in a level). Cars seat 16, vans 24 and long buses 40: in the car park you judge a vehicle's size by its look (no numbers), and a chip under each one in a bay counts the seats still to fill.
  A full bus toots and drives off. A bus parked for a colour that isn't coming yet just waits, so dig out the right buses in the right order.
- The car park is open paving: the vehicles themselves make its shape, parked in tidy rows.
- **Dark '?' vehicles** come in clusters from level 4: you only see their colour once their road is clear.
- **Garages** (blue huts with an orange count) from level 3: when the vehicle in the doorway leaves, the next one rolls out. You can't see what's inside, only how many are left.
- On the title screen, **Levels** lets you replay any level you've reached (with the stars you earned), and **Start over** goes back to Level 1 after asking.
- Don't fill every bay with buses nobody on the pavement can board: that's **gridlock**.
- **Hold the ring** to hurry everyone along.
- Every 5th level is **Hard** and every 10th **Super Hard**. From level 15 they have only 3 bays and cap the helpers you may use (3 on Hard, 2 on Super Hard).
- It keeps getting harder past level 20: more and bigger garages, more dark and slanted vehicles, up to 120 vehicles, some **Tight** levels with 3 bays (from level 22), and each level is checked so that a careful player who looks a move ahead also gets stuck some of the time, not only a careless one.

Helpers (no ads, ever). You start with 2 of each, and they carry over between levels, so use them wisely. Winning earns coins (20, plus 10 a star; double on Hard levels, triple on Super Hard; 10 for replaying a level you've beaten), and the 🛒 **Shop** on the title screen sells more: Shuffle 100, Call buddies 120, Extra bay 150, VIP 200. Run out mid-level and tapping the helper offers to buy one.

- 📣 **Call buddies**: everyone your parked buses are waiting for jumps to the front.
- 🔀 **Shuffle**: the buses still in the car park swap colours (only with buses of the same size).
- 👑 **VIP**: tap any bus, even a boxed-in one, and it flies straight to the gold VIP bay.
- 🅿️ **Extra bay**: tap a + bay to open it for this level.
- ➕ **Extra bay**: tap the first + bay to open it.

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
