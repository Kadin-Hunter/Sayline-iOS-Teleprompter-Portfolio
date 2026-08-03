# Sayline

<p align="center">
  <img src="assets/sayline-icon.png" alt="Sayline app icon" width="240">
</p>

> Record naturally. Stay on script.

Sayline is a native iOS teleprompter and camera app concept for creators who want to record video while reading a scrolling script close to the lens.

## The idea

Most teleprompter apps compete on a long feature checklist. Sayline is designed around a more practical standard: a take should remain safe and usable when a recording is interrupted, the device gets warm, or the user needs to take control of the scroll.

The product is local-first by design. Its core recording and prompting workflow does not require an account, cloud service, or network connection.

## Portfolio feature overview

- Record video with audio while reading a script overlay
- Create or paste scripts, with autosave and recoverable deletion
- Adjustable prompter typography, width, contrast-safe themes, and scrolling speed
- Tap-to-pause and drag-to-scrub controls
- Configurable countdown and a clear in-recording state
- Front/back camera switching and rotation-aware capture
- Container-first recording with recovery for interrupted takes before saving to Photos
- Thermal-status guidance during recording
- Loop Mode for short-form video: a visible in-recording indicator, a two-second HOLD anchor after the script ends, and an on-device video and audio crossfade into the opening for replay-ready exports
- A repeating export preview so creators can inspect the loop seam before sharing

## Product principles

1. **Protect the take.** Capture is written locally first and recovery is prioritized over a fragile one-shot save flow.
2. **Keep the video clean.** The prompter is an on-screen overlay, not baked into the recorded video.
3. **Stay in control.** Manual scrolling is always available; future voice-following is an enhancement, never a requirement.
4. **Respect privacy.** The core experience is intentionally offline and account-free.

## Technology

- iOS 17+
- SwiftUI
- AVFoundation
- Swift concurrency
- No third-party dependencies

## Portfolio-only repository

This repository is intentionally a public product overview, not a software distribution.

It contains **no source code, app build, download, recordings, scripts, screenshots, customer information, credentials, analytics, or other project data**. It is here solely to show the product direction and engineering approach behind Sayline.

© 2026 Hunter Ops. All rights reserved.
