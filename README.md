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
| `index.html` | The entire game — markup, styles, code and the character, in one file |

Three.js r128 is loaded from a CDN at runtime. Nothing else is fetched.

## Assets and licensing

There are no third-party art assets. The Warrior, the civilians, the city, the
textures and every animation are generated in code in `index.html`. No model files,
no texture files, no sound files, nothing downloaded from an asset library.

That is deliberate: it means there is no third-party asset licence attached to
anything you can see on screen, and nothing to clear before a commercial release.

Three.js itself is MIT licensed and is loaded from a CDN rather than bundled here.

## Status

Prototype. Single file, no tests in the repo, no saved progress between sessions.
