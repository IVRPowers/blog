+++
categories = ["updates"]
date = "2026-12-17T10:00:00+02:00"
draft = false
tags = ["webphone","videortc","code","ivrpowers"]
title = "Add a Web Button in your Website!"
description = "IntPowers Call Button v1.0.0: video, voice and chat from your website"
image = "/postimages/updates/intpowers-call-button-cover.webp"
comments = true
+++

![Add a Web Button in your Website!](/postimages/updates/intpowers-call-button-cover.webp)
------------
###### Photo source: Interactive Powers

# Add a Web Button in your Website!
---

Some time ago we showed you [How to Add a Webphone Button in your Website](https://blog.ivrpowers.com/post/coding/webphonebutton-website/). Today we are pleased to announce its successor: the brand new **IntPowers Call Button v1.0.0**, a renewed button that lets your visitors start a **Video Call**, **Voice Call** or a **Chat** with your team from any page of your website.

## What's new?

- **One line of code:** a single JavaScript file, no dependencies.
- **Floating buttons** in any corner or side of your website: video, voice, chat or your own custom icon.
- **Opens in a popup, a new tab or a panel inside your page**, and calls are protected if the visitor tries to leave.
- **Customizable** colors, position, size, label and icon (or your own image), in 13 languages.

## Step 1: Load the script

Download [intpowers-call-button.js](https://downloads.dev.ivrpowers.com/videortc/webrtc/intpowers-call-button/1.0.0/intpowers-call-button.js) and upload it to your website. Then add this line before the closing `</body>` tag, adjust the `src` path to where you uploaded the file and replace the URL with your Widget URL:

```html
<script src="intpowers-call-button.js"
        data-url="https://YOUR-WIDGET-URL"
        data-type="video"
        data-mode="iframe"
        data-pulse="true"></script>
```

That's it! A round call button will appear in the bottom-right corner of your website:

![Floating video call button with its tooltip](/postimages/updates/intpowers-call-button-01.png)

With `data-mode="iframe"` the call opens in a panel inside your own page, so your visitors never leave your website. They can minimize it and keep browsing while talking with your team:

![Video call panel opened inside the website](/postimages/updates/intpowers-call-button-02.png)

## Step 2: Customize it

All the options are set with `data-*` attributes. These are the most useful ones:

| Attribute | Values |
|---|---|
| `data-type` | `video`, `voice`, `chat` |
| `data-mode` | `popup`, `tab`, `iframe` |
| `data-position` | `bottom-right`, `bottom-left`, `top-right`, `top-left`, `middle-right`, `middle-left` |
| `data-color` | Any CSS color |
| `data-icon` | `cam`, `call`, `livechat`, `callback`, `webcam`, `cobrowsing`, `screensharing` |
| `data-icon-url` | URL of your own icon image |
| `data-label` | Tooltip text |
| `data-lang` | `en`, `es`, `ca`, `va`, `gl`, `eu`, `pt`, `fr`, `it`, `de`, `hu`, `pl`, `ar` |
| `data-pulse` | `true`, `false` |

## Download

- Installation guide: [intpowers-call-button-installation-guide-en.pdf](https://downloads.dev.ivrpowers.com/videortc/webrtc/intpowers-call-button/1.0.0/intpowers-call-button-installation-guide-en.pdf)
- JavaScript file: [intpowers-call-button.js](https://downloads.dev.ivrpowers.com/videortc/webrtc/intpowers-call-button/1.0.0/intpowers-call-button.js)

Check the installation guide for all the options. Please contact our support if you need your Widget URL or any help with the installation!

---
[Interactive Powers](http://www.ivrpowers.com/) - Streamline your business communications
