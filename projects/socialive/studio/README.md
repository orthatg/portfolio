# Socialive Studio

**Browser-based broadcast production: a full live TV control room in a web page, running on ordinary corporate laptops.**

| | |
|---|---|
| **When** | 2017 – 2026 |
| **My role** | Led and built all of the UI; contributed to the backend design |
| **Tech** | JavaScript, React, Redux, Canvas, Web Audio API, WebRTC, browser video/media APIs |
| **Links** | Patent application [US 2021/0314665 A1](https://patents.google.com/patent/US20210314665A1/) (co-inventor) · Code is private |

<img src="../media/socialive-studio.png" alt="Socialive Studio with live sources, scenes, a preview of a three-person layout and livestream destinations" width="100%">
<sub><i>Studio mid-production: live sources on the left, the run of scenes across the top, a preview of the next shot in a three-person branded layout, and the livestream destinations and output settings on the right.</i></sub>

## The problem

Producing a professional live broadcast (a town hall, a webinar, a show with remote guests) normally takes a production crew and dedicated hardware. Studio puts that control room in a browser, so one producer can run a multi-source, multi-channel broadcast from a regular laptop.

## What I did

- **Led and built all of the UI**, and helped design the backend.
- **Wrote the Canvas compositor** that mixes live webcams, live streams and multiple videos with transitions, animations and overlays at 30 fps in Chromium, and streams the result to a backend service that produces an MP4.
- **Profiled and tuned rendering and memory use** so live production ran smoothly on integrated graphics in older corporate hardware.
- **Debugged audio/video desync** at a deep level, using the packet-level A/V sync experience from the [ClubcastLIVE encoder](../../clubcastlive/).
- **Co-invented the interface** described in the patent application: sources panel, timeline, preview, live window and channel list.

## How it works

The interface, as described in the patent application:

- **Sources panel:** pre-recorded and live content the producer can use.
- **Timeline:** an ordered list of content cards, the run of show.
- **Preview window:** what goes out next.
- **Live window:** what's on air now.
- **Channels panel:** every destination the broadcast goes out to at once, such as LinkedIn Live or a Zoom RTMP stream.

All mixing happens in a Canvas in the browser at 30 fps, so what the producer sees is exactly what gets streamed. The composited output goes to a backend service that records it to MP4, and the recording lands in the user's library in Portal.

## Screenshots

<!-- <img src="media/studio-1.png" alt="Description" width="100%">
<sub><i>Caption.</i></sub> -->

---

[← Socialive overview](../) · [All projects](../../../README.md)
