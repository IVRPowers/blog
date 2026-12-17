+++
categories = ["updates"]
date = "2025-08-06T09:00:00+02:00"
draft = false
tags = ["videorec","rec","ivrpowers","changelog"]
title = "Video REC v2.15.0"
description = "SAML auto-registration, user filters and recording downloads"
image = "/postimages/updates/ivrpowers-posts-01.104.jpeg"
comments = true
+++

![Video REC v2.15.0](/postimages/updates/ivrpowers-posts-01.104.jpeg)
------------
###### Photo source: Interactive Powers

# Video REC v2.15.0
---

We are pleased to announce that our new **Video REC v2.15.0** has been released for suitable production services. This new version improves the SAML Single Sign-On with query parameters, automatic user registration and service assignment via custom groups, and a cleanup of inactive users. It also adds new filters in the user management view and a recording download feature controlled per service. All users with previous maintained versions can upgrade today. Please contact our support!

```
## [2.15.0] - 2025-08-06

### Added
- Support for passing query parameters to the SAML login URL
- Auto-registration and service assignment for SAML users via custom groups
- Cronjob to clean inactive users with configured auth providers
- Added filters (username, email, and authProvider) in user management view
- Added recording download feature controlled via service configuration

### Changed
- SSO login form updated with organization field

### Fixed
- Fixed search issue when not on first page in REC user list
```

---
[Interactive Powers](http://www.ivrpowers.com/) - Streamline your business communications
