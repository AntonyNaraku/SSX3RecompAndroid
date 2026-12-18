# perf: a 30 FPS option (the game's own 30 Hz mode)

**Repo:** DouglasHalse/SSX3RecompAndroid  
**Patch:** `0001-perf-a-30-FPS-option-...patch`

## What
New setting `RECOMP_FPS_CAP` (`60` default, `30`). With `30`, the in-game update wrapper
(`sub_000CC8F0`) sets the app's 30 Hz flag (`app+0x38`) after every update. The app loop
then renders once per two 60 Hz updates: the whole game at 30 FPS, logic and game speed
unchanged. It is the same flag the game already sets for split screen, so no new pacing code.

Android: a *Frame rate* row (60 / 30) under Display in the launcher settings and in the
in-game options screen (VIDEO). README env table and `docs/android/SETTINGS.md` updated.

## Why
`docs/android/PERF.md` lists "a 30 FPS mode (pace the guest's flips, not just the present)"
as the way to cut heat, and notes that `RECOMP_VBLANK_HZ=30` does not do it.

## Not changed
- Default stays 60; `RECOMP_FPS30` behaves as before.
- Windows launcher untouched (the row is Android-only).

## Testing
**Not built or run by me**: I only had the source and no toolchain for the full build.
Reviewer please check: builds on Android; with *Frame rate = 30* the log shows
`[FPS30] ... capped at 30`, the FPS counter reads about 30, and the game speed is normal.
Use with `RECOMP_FPS=60` (frames above 60 and the cap do not combine).
