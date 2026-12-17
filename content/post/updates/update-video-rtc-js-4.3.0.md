+++
categories = ["updates"]
date = "2024-07-04T13:00:00+02:00"
draft = false
tags = ["webrtc","rtc","ivrpowers","changelog"]
title = "VideoRTC.js (API) v4.3.0"
description = "Custom room IDs, frameRate stream option and iOS recording fixes"
image = "/postimages/updates/ivrpowers-posts-01.101.jpeg"
comments = true
+++

# Release Note

We are pleased to announce that our API Framework for Javascript **VideoRTC.js v4.3.0** has been released, suitable for Web Development and Mobile SDK. This new version adds an optional roomId when creating a Videoroom, the frameRate stream option in the splitClient, splitAgent, videoCall, videoMail and videoRoom modules and fixes the iOS orientation in recordings. It is aligned with Video RTC (Gateway WebRTC) v6.0.0. The documentation is available at [videortcjs.doc.ivrpowers.com/4.3.0](https://videortcjs.doc.ivrpowers.com/4.3.0/). All users with previous maintained versions can upgrade today. Please contact our support!

# ChangeLog

Version 4.3.0:

```bash
## [4.3.0] - 2024-07-04
### Added
- Added roomId optional parameter when creating a Videoroom
- Added frameRate as streamOption in the following modules: splitClient, splitAgent, videoCall, videoMail and videoRoom

### Changed
- Modified Videoroom module for requesting getDevices only when video is enabled
- The selected video deviceId is now captured from the stream settings

### Fixed
- Solved iOS orientation for recordings
```

---
[Interactive Powers](http://www.ivrpowers.com/) - Streamline your business communications
