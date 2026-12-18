# PRs 2-5: on-screen pad (need the toolkit source)

The pad lives in the toolkit fork, **DouglasHalse/xboxrecomp**, branch `android-port-018`
(`src/video/touch_pad.c`, `touch_pad_policy.h`). The submodule is empty in the zip, so I
cannot write these as source yet. Please upload that fork (or just `src/video/touch_pad*`).

Each is its own PR on the toolkit repo, off the same base, so the owner can take or drop any.

| PR | Title | Behaviour I measured on the 0.2.7 build (2960x1440) |
|----|-------|------------------------------------------------------|
| 2 | `video: D-pad: one finger per arrow` | Today a second finger on the D-pad is ignored (one finger owns the zone). Make each arrow its own button, keep a held finger sliding between arrows. Check: two fingers, two arrows. |
| 3 | `video: touch pad size setting` | Scale 1.25 around the nearest screen edge (left, right, bottom, top-centre) so groups keep their shape. Radii x1.25; triggers kept on screen. Offer 100% / 125%. |
| 4 | `video: touch pad layout setting` | Optional layout: D-pad ~520 px left, A/B/X/Y ~520 px right, Hand beside the face buttons (moved ~347 px left to avoid X/A), left stick ~70 px up and D-pad ~50 px down (no overlap), Start/Back at the bottom centre. All offsets as a fraction of screen height (520/1440 etc.), so other screens follow. Face-diamond hit zone moves with it. |
| 5 | `video: touch pad opacity setting` | Alpha of discs, D-pad arrows, stick ring/knob and letters x0.5. Offer e.g. 100% / 50%. |

Notes for the owner: 2 changes behaviour, 3-5 should be **settings with today's look as the
default**, because the current pad is a deliberate design (README, release 0.1.9). PR 1
(30 FPS, this repo) is in `0001-*.patch`.

Not proposed: the 24 FPS build (vblank 48 Hz). It slows the game to about 80% speed.
