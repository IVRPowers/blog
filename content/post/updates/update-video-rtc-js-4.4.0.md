+++
categories = ["updates"]
date = "2026-06-02T13:00:00+02:00"
draft = false
tags = ["webrtc","rtc","ivrpowers","changelog"]
title = "VideoRTC.js (API) v4.4.0"
description = "Screen sharing events, media stream injection and ultra quality"
image = "/postimages/updates/ivrpowers-posts-01.101.jpeg"
comments = true
+++

# Release Note

We are pleased to announce that our API Framework for Javascript **VideoRTC.js v4.4.0** has been released, suitable for Web Development and Mobile SDK. This new version adds new screen sharing events, media stream injection in the Videoroom module, a `refreshDevices` method in SplitClient, the `facingMode` option in videoRoom and a new ultra quality for the videoRoom and videoCall modules. The documentation is available at [videortcjs.doc.ivrpowers.com/4.4.0](https://videortcjs.doc.ivrpowers.com/4.4.0/). All users with previous maintained versions can upgrade today. Please contact our support!

# ChangeLog

Version 4.4.0:

```bash
## [4.4.0] - 2026-06-02
### Added
- Added `onLocalScreenSharingClosedViaBrowser` event to SplitClient, SplitAgent and VideoRoom to detect when screensharing is closed via the native browser button.
- Added support for injecting a media stream into the Videoroom module.
- Added `refreshDevices` method in the SplitClient module.
- Added `onScreenSharingEndedByRestriction` event to VideoRoom to inform when screensharing type is not allowed
- Added ultra quality to videoRoom and videoCall modules and adjusted bitrate values
- Added `facingMode` option to the videoRoom module

### Fixed
- `onAcceptedAudio` not firing on sequential calls in `splitClient` module
```

---
[Interactive Powers](http://www.ivrpowers.com/) - Streamline your business communications
