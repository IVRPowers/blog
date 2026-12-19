+++
categories = ["updates"]
date = "2022-11-03T00:20:00+02:00"
description = "Speech inputs longer than 10 seconds and an NLU audio capture fix"
draft = false
tags = ["voicexml","ivr", "ivrpowers","changelog"]
title = "Smart IVR v2.7"
image = "/postimages/updates/ivrpowers-posts-01.102.jpeg"
featured = true

+++

# Release Note

We are pleased to announce that our new **Smart IVR 2.7.0** has been released for suitable production services. This new version includes a lot of improvements and new features. All users with previous maintained versions can upgrade today. Please contact our support!

# ChangeLog

Version 2.7:

```bash
## [2.7.0] - 03-11-2022
### Added
- Parameter start-input-timers to res-speech-unimrcp to disable the default timers initialization in the RECOGNIZE
- Channel variable (VOICEDETECTED_TIMEOUT) to select a different timeout to allow speech inputs longer than 10s

### Fixed
- A bug during the collection of the next audio sample during the NLU phase
```

---
[Interactive Powers](http://www.ivrpowers.com/) - Streamline your business communications
