+++
categories = ["updates"]
date = "2026-12-11T12:00:00+02:00"
draft = false
tags = ["webrtc","rtc","ivrpowers","changelog"]
title = "Video RTC (WebRTC) v6.1.0"
description = "Webclient reDial, pre-call checks and a restyled Remote Viewer"
image = "/postimages/updates/ivrpowers-posts-01.088.jpeg"
comments = true
+++

# Release Note

We are pleased to announce that our new **Video RTC (Gateway WebRTC) v6.1.0** has been released for suitable production services. This new version brings many improvements to the Webclient (reDial, pre-call checks via a validation endpoint, dynamic waiting messages, customizable SIP error responses and new camera/microphone settings), a restyled Remote Viewer with dark/light themes and virtual background support, wake lock on all the use cases, ultra quality for the videoRoom and videoCall modules, and the upgrade to VideoRTC.js v4.6.0. All users with previous maintained versions can upgrade today. Please contact our support!

# ChangeLog

Version 6.1.0:

```bash
## [6.1.0] - 2026-12-11

### Added
- Added possibility to pass the agent name in the close URL
- Added reDial feature to the Webclient
- Added additional text for the holding message once the video is accepted
- Webclient: Added visual notification over the FAB button to indicate when chat msgs are received while the chat is closed
- Added new option to SplitAgent for auto opening livechat on load
- Added possibility to customize SIP error responses in the Webclient
- Added virtual background to the Remote Viewer
- Added "No Camera Available" stream to the Remote Viewer when video is enabled but no camera device is detected
- Webclient: added `preCallCheckUrl` option to show pre-call messages/errors via a validation endpoint
- Webclient: added `msgUrl` option to fetch the waiting/hold message via HTTP, plus `msgUrlRequireAcceptedOnce`, `msgUrlInterval` and the `__VIDEO_ACCEPTED_ONCE__` placeholder
- Webclient: added `dtmf.showOnInitialCall` option to show the DTMF keypad once the call is answered
- Webclient: added `preferredMicKeywords` setting to select the default microphone once the audio is accepted
- Webclient: added `waitingVideo.nameHold` to set a different waiting video when the call is on hold
- Webclient: added `facingMode` setting
- Remote Viewer: restyled with overprint, logo and dark/light selector, plus `colorScheme` option to force the theme
- Remote Viewer: added `screenSharingSurfaces` setting to choose the allowed screen sharing types
- Remote Viewer: added attributes to indicate the remote video and screen state
- Remote Viewer: added support for action buttons outside the FAB
- Remote Viewer: added `browserEvents` option to notify the admin when the guest joins
- Remote Viewer: added custom `noAvailableChannels` error message
- Remote Viewer: added toggleVideo and facingMode features
- Remote Viewer: `virtualBackground` can now be set per role (admin/guest)
- Added wake lock (nosleep.js) to the Webclient, SplitAgent, Tester and Remote Viewer
- Added dynamic meta tags for social sharing (`baseUrl` and `meta` options)
- Added default themes for audio and chat
- Added ultra quality to the videoRoom and videoCall modules

### Changed
- Updated Tester texts for video quality step to mention camera issues
- Webclient call button is now blocked for a few seconds after a "no available channels" error
- SPLIT use cases now support the escalating scenario
- Restyled the initial screen of the common use cases
- Webclient: improved geolocation with a low-accuracy fallback
- Webclient: skip autoclose when a urlClose redirect applies
- Remote Viewer: autoconnect is now enabled by default
- Remote Viewer: users are disconnected if the admin has not created the room yet
- Upgraded Vue to v2.7.16, VideoRTC font to v1.10.0 and VideoRTC.js library to v4.6.0

### Removed
- Removed axios library and migrate HTTP requests to Fetch API
- Removed the old Escalating use case (replaced by the SPLIT use cases)

### Fixed
- Improved Webclient, SplitAgent and Remote Viewer to detect when screensharing is closed via the native browser button.
- Fixed Tester to continue running after failure when the success condition is disabled and render it as warning instead of error
- Fixed FAB scrolling issue on iOS devices
- Remote Viewer: fixed LED indicator status when the remote user disconnects or stops screen sharing
- Remote Viewer: fixed custom CSS and script not loaded when reconnect is disabled
- Remote Viewer: fixed console error when FAB options are empty
- Added missing SplitAgent translation texts for the Snapshot feature
- Webclient: the session is now disconnected when a call ends with a SIP error
```

---
[Interactive Powers](http://www.ivrpowers.com/) - Streamline your business communications
