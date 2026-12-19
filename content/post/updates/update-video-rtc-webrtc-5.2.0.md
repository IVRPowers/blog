+++
categories = ["updates"]
date = "2023-10-03T12:00:00+02:00"
description = "Picture-in-picture, in-call device selection and webclient reconnection"
draft = false
tags = ["webrtc","rtc","ivrpowers","changelog"]
title = "Video RTC (WebRTC) v5.2.0"
image = "/postimages/updates/ivrpowers-posts-01.088.jpeg"
featured = true
+++

# Release Note

We are pleased to announce that our new **Video RTC (Gateway WebRTC) v5.2.0** has been released for suitable production services. This new version includes a specific security fix for data channel recommendations.  All users with previous maintained versions can upgrade today. Please contact our support!

# ChangeLog

Version 5.2.0:

```bash
## [5.2.0] - 2023-10-03

### Added

- Added pulse effect as option to the Webclient buttons
- Added option to store user data via URL param when recording a videomail
- Added box-shadow effect to the webclient controls
- Added option to enable recording in the Videocall usecase
- Added possibility to configure a specific waiting video by name
- Added unmute icon for waiting video when using Safari browser
- Added Picture-in-Picture in the Webclient and SplitAgent usecases
- Added option to display agent information via split agent url param plus adjusted video remote sizing in the Webclient
- Added reconnect option for the Webclient
- Added possibility to open the SplitAgent usecase without camera device
- Added microphone and camera available checks before calling from the Webclient
- Added device selection (audio/cam/speaker) in the Webclient during the call is active

### Changed

- Updated local-state design in the webclient
- Upgraded videortc font to v1.9.0
- Changed MuseoSansRounded font family to Montserrat
- Upgraded VideoRTC.js library to v4.2.0
- Settings FAB button is now closed by clicking on it when using touchable devices

### Fixed
```

---
[Interactive Powers](http://www.ivrpowers.com/) - Streamline your business communications

