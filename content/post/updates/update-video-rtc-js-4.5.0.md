+++
categories = ["updates"]
date = "2026-11-16T13:00:00+02:00"
draft = false
tags = ["webrtc","rtc","ivrpowers","changelog"]
title = "VideoRTC.js (API) v4.5.0"
description = "Camera selection in splitClient and audio-only calls in videoCall"
image = "/postimages/updates/ivrpowers-posts-01.101.jpeg"
comments = true
+++

# Release Note

We are pleased to announce that our API Framework for Javascript **VideoRTC.js v4.5.0** has been released, suitable for Web Development and Mobile SDK. This new version adds the `facingMode` option to the splitClient module and lets the videoCall module choose the call type (audio and video, or audio-only) through the new `media` parameter. The documentation is available at [videortcjs.doc.ivrpowers.com/4.5.0](https://videortcjs.doc.ivrpowers.com/4.5.0/). All users with previous maintained versions can upgrade today. Please contact our support!

# ChangeLog

Version 4.5.0:

```bash
## [4.5.0] - 2026-11-16
### Added
- Added `facingMode` option to the splitClient module
- Added `media` parameter (`{ audio, video }`) to the `onIncomingCall` event of the videoCall module to know the type of the incoming call
- Added optional `media` parameter (`{ audio, video }`) to the `call` method of the videoCall module to choose the call type (e.g. audio-only calls). Audio and video by default. `acceptCall` uses the call type chosen by the caller
```

---
[Interactive Powers](http://www.ivrpowers.com/) - Streamline your business communications
