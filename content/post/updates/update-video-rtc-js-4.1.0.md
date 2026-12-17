+++
categories = ["updates"]
date = "2023-07-18T13:00:00+02:00"
draft = false
tags = ["webrtc","rtc","ivrpowers","changelog"]
title = "VideoRTC.js (API) v4.1.0"
description = "DataChannel notifications and recording in the Videocall module"
image = "/postimages/updates/ivrpowers-posts-01.101.jpeg"
comments = true
+++

# Release Note

We are pleased to announce that our API Framework for Javascript **VideoRTC.js v4.1.0** has been released, suitable for Web Development and Mobile SDK. This new version adds a notify method (via DataChannel) and recording support to the Videocall module, plus new onDestroyed and onError connection events. The documentation is available at [videortcjs.doc.ivrpowers.com/4.1.0](https://videortcjs.doc.ivrpowers.com/4.1.0/). All users with previous maintained versions can upgrade today. Please contact our support!

# ChangeLog

Version 4.1.0:

```bash
## [4.1.0] - 2023-07-18
### Added
- Added notify method (via DataChannel) to the Videocall module
- Added possibility to enable recording in the Videocall module
- Added two new events (onDestroyed and onError) when creating the connection to the VG

### Fixed
- Added timestamp prefix for SPLIT recordings to ensure that recording fragments are uniques
```

---
[Interactive Powers](http://www.ivrpowers.com/) - Streamline your business communications
