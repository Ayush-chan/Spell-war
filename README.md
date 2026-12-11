# Wand Duel

A turn-based, 2-player wizard duel you play in the browser. Cast spells by drawing gestures in the air with your index finger in front of your webcam. No install, no build step, no frameworks: the whole game is one `index.html`.

**Status:** Phase 1 (local hot-seat, two players share one screen and one webcam). Online play (Phase 2) is not built yet.

## Run it

1. Open `index.html` in **Chrome**. It asks for camera permission.
2. If the camera is blocked on a `file://` page, serve the folder instead:
   ```
   python -m http.server
   # or
   npx serve .
   ```
   then open the `localhost` address it prints.
3. Hand tracking needs an internet connection the first time (it loads MediaPipe and a small model from a CDN).

No camera or no internet? The game falls back to **keyboard-only play** automatically. You can also press **Play without camera** on the loading screen.

## How a turn works

1. A "get ready" screen appears. Press **CAST** (or Space).
2. A 3-2-1 countdown, then a **2.5 second casting window**. Your fingertip is tracked and drawn as a glowing trail. If you finish a stroke and your hand settles for about half a second, the cast ends early.
3. The gesture is recognized, the cost is checked, and the spell fires.
   - Unrecognized gesture: the spell fizzles.
   - Not enough elements: the spell fizzles and nothing is spent.
4. First player to bring the other to 0 HP wins. Hit **Rematch** to play again.

## Resources (no automatic regeneration)

- Each player starts with **100 HP** and **4 🔥 Fire, 4 🌊 Water, 4 🪨 Earth**. The cap is **8** of each.
- Elements never come back on their own. **Meditate** is your only income, so every turn is a choice between spending and banking.
- **Meditate gets tired.** +3 the first time, +2 if you meditate again right away, then +1. Any other action resets it.
- **Rising Tide** keeps games quick: from turn 11, all damage gets +5, and another +5 every 2 turns after that.

## Spells

| Key | Spell | Gesture | Cost | Effect |
|---|---|---|---|---|
| 1 | 🔥 Fireball | Swipe → | 2🔥 | 20 damage |
| 2 | 🪨 Rock Throw | Swipe ↓ | 1🔥 1🪨 | 15 damage, ignores shields |
| 3 | 🌊 Tidal Shield | Draw a circle ○ | 2🌊 | Blocks the next damage spell. Fades at the start of your next turn. Gain +1 🌊 when it blocks |
| 4 | 💚 Heal | Swipe ↑ | 2🌊 1🪨 | +15 HP |
| 5 | 🧘 Meditate | Hold still, show fingers | Free | +3 of an element (see below) |
| 6 | 🌀 Siphon | Swipe ← | 1🌊 | Steal 2 from the opponent's biggest element stack |
| 7 | ⚡ Lightning | Shake side to side | 1🔥 2🌊 | 28 damage |
| 8 | ☄️ Meteor | Swipe ↘ | 3🔥 2🪨 | 35 damage, ignores shields |
| 9 | 🩸 Life Drain | Swipe ↗ | 1🌊 2🪨 | 12 damage, you heal 12 |

Shields block Fireball, Lightning and Life Drain. They do not stop Rock Throw, Meteor or Siphon.

## Camera controls

- **Wand:** the tip of your index finger. The screen is mirrored, so moving right moves right.
- **Meditate element by fingers:** hold your hand still and show **1 finger = Fire**, **2 = Water**, **3 = Earth**, **open hand = +1 of each**, **fist = your lowest element**. A small icon near the wand dot shows what you'll get.
- **Swift cast:** fast swipes get a bonus (+5 damage or healing, or +1 stolen by Siphon). Swift swipes show a ⚡.
- **Early finish:** finish your stroke and pause briefly, and the spell fires without waiting out the full 2.5 seconds.
- **Circles** can be drawn anywhere, any size above a modest minimum, either direction. The ends don't need to meet, and extra movement before or after is ignored.

## Keyboard controls

| Key | Action |
|---|---|
| Space | Cast (on the ready screen) / Rematch (after a game) |
| 1–9 | Cast that spell instantly during the casting window |
| Q / W / E | Meditate for 🔥 / 🌊 / 🪨 |
| D | Toggle the debug overlay |
| M | Mute / unmute |

The game is fully playable on keyboard alone. Costs and rules apply the same way.

## Tuning gestures

Press **D** while casting to see live numbers: points recorded, movement, swipe speed, finger count, shake reversals, and for circles the turning angle, roundness and which check failed. If a gesture misfires, those numbers show why.

All tunable values live in one `CONFIG` object at the top of the script in `index.html`:

- `gesture.*` — thresholds for holds, circles (`circleMinSweepDeg`, `circleMaxRadiusCV`, `circleMinPath`), swipes (`swipeMin`, `swipeDominance`, `diagMin`) and shakes (`zigReverse`, `zigMinReversals`)
- `swift` — swipe speed needed for the bonus, and the bonus size
- `settle` — how still and how long your hand must be to end a cast early
- `spells.*` — costs, damage, healing and other spell numbers
- `tide` — when Rising Tide starts and how fast it grows
- `startElem`, `maxElem`, `countdownMs`, `castMs`, `resolveMs`

Spells are data-driven: add a row to the `SPELLS` table (plus a gesture rule if it needs one) to add a new spell.

## Troubleshooting

- **No camera prompt / camera blocked:** serve the folder over `localhost` (see "Run it") and allow camera access in Chrome. Keyboard play still works meanwhile.
- **"Hand tracking failed to load":** check your internet connection. The game uses keyboard-only mode until tracking loads.
- **A gesture keeps misreading:** press **D**, repeat it, and compare the numbers to the thresholds in `CONFIG`.
- **Hold-still Meditate isn't registering:** hand jitter can exceed the "hold still" limit. Raise `gesture.holdMaxPath` slightly.
- **Good lighting and a plain background** make tracking much steadier.

## Tech

- Single self-contained `index.html` (HTML, CSS and JS inline), vanilla JS, no frameworks
- Hand tracking: MediaPipe Tasks Vision `HandLandmarker` (`@mediapipe/tasks-vision@0.10.14` from jsDelivr)
- Rendering: HTML5 canvas for the wand trail and spell effects, plain DOM for the UI, inline SVG wizards
- Sound: Web Audio API synth (no audio files)

## Roadmap

- **Phase 2:** online play over PeerJS with a room code, where each player uses their own webcam, the host is authoritative, and only spell results are sent (never video).
