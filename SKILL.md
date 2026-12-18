---
name: frame-clock-video
description: "Build seekable HTML video sequences with an explicit frame clock and visible render checks."
---

# Frame Clock Video

Choose dimensions, frame rate, total frames and audio start first. Derive visual state from frame index so seeking straight to frame N gives the same result as sequential playback. Keep partial asset loads, random choices and wall-clock time out of frame state.

Put each beat on a frame interval with clear entry, hold and exit states. Wait for fonts, images and video metadata before starting export. Tie audio cues and visual transitions to the same time base.

Review the first and last frame, every major transition, and frames containing small type. If a renderer is unavailable, deliver seekable source and a frame checklist with export status stated explicitly.

Example: at 30 fps, a 12-frame dissolve occupies 0.4 seconds and should be inspected at its endpoints and midpoint.
