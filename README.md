# Warrior: The Great Adventure

A browser-based 3D rescue game built with Three.js. No install, no build step — open
`index.html` in a browser and play.

## Play

Live version: (add your GitHub Pages URL here once Pages is switched on)

## Controls

| Action | Key |
| --- | --- |
| Move | Arrow keys (W A S D also work) |
| Look | Mouse |
| Sprint | Shift |
| Jump | Tap Space |
| Fly | Hold Space |
| Climb a wall | Hold C, then up/down and left/right arrows |
| Smash glass or a door | F |
| Interact / hold to spray extinguisher | E |
| Respawn at last checkpoint | R |

## Mission 1 — The City Rescue

Five people are trapped in a 12-storey building with a fire inside. One is behind a
locked door on the third floor. Get in through the entrance, smash the glass, climb the
outside or fly. Carry the people — all five at once if you like, though each one slows
you down — to the green safe zone, and put the fire out with the extinguisher from the
lobby. Nine minutes on the clock. Checkpoints save automatically.

Every building in the city is enterable, with floors, staircases and a roof.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire game — markup, styles and code in one file |
| `GLTFLoader.js` | Three.js model loader, copied from the Three.js examples |
| `Soldier.glb.txt` | The player character model, base64-encoded |

Three.js r128 is loaded from a CDN at runtime.

`Soldier.glb.txt` is base64 rather than a binary `.glb` because the host the game was
first published on would not serve `.glb` files. The page decodes it at load time.

## Licensing — read before any commercial use

The character model is the Soldier model that ships with the Three.js examples, which
originates from Adobe Mixamo. Its licence has not been checked for commercial
distribution. Before this game is sold or released commercially, either confirm the
terms or replace the model with a properly licensed character that has its own climb,
jump, carry and fly animations.

## Status

Prototype. Single file, no tests in the repo, no saved progress between sessions.
