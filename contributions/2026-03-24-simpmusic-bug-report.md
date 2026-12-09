# SimpMusic Android Playback Bug Report -- Issue #1894

- **Reported Issue:** https://github.com/maxrave-dev/SimpMusic/issues/1894
- **Root-Cause Issue:** https://github.com/maxrave-dev/SimpMusic/issues/2022
- **Date Reported:** March 24, 2026 | **Closed as Fixed:** June 6, 2026

## What I Did (`@dmurthy-dev`, `#1894`)
- Reproduced background track-transition autoplay failure manually on Poco X6 Pro (HyperOS 2.0.207.0 / Android 15, SimpMusic v1.1.1).
- Documented a practical user workaround (locking SimpMusic in Android Recents) to avoid background suspension.
- Used AI to clarify ADB `logcat` commands and captured the system failure sequence (`PlaybackState {state=STOPPED(1)}`, `Cancel FGS notification`, `binder code 31101 ... error -74`).

## Root Cause & Fix Attribution
- **`@Dollarius` (`#2022`):** Referenced my `#1894` ADB capture and completed the Kotlin/ExoPlayer root-cause diagnosis (`CrossfadeExoPlayerAdapter` / `DelegatingForwardingPlayer` firing `Player.STATE_ENDED`).
- **Community Validation (May 12, 2026):** `@brendancarr` commented on `#2022`: *"This is, quite simply, one of the best bug reports I have ever seen. Problem, diff, solution. Well done."* The cross-referenced workaround also unblocked users on external devices (Samsung S25).
- **`@maxrave-dev` (June 6, 2026):** Shipped the fix commits suppressing `STATE_ENDED` during track transitions and closed `#1894`.

> AI tools helped clarify ADB `logcat` commands and structure the writeup; device reproduction, log capture, and issue reporting were done manually.
