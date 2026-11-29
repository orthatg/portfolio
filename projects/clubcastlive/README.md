# ClubcastLIVE

**Live audio and video of DJs, from a living room to a festival stage, streamed into clubs around the world, before live streaming was part of social media.**

| | |
|---|---|
| **When** | ~2015 – 2017 |
| **My role** | Lead Interactive Engineer, reporting to the CTO |
| **Tech** | Java, JavaFX, Adobe AIR, Janus, RTMP, HLS, WebRTC |
| **Links** | Patent application [US 2015/0373072 A1](https://patents.google.com/patent/US20150373072A1/) · Code is private |

<img src="media/ClubcastLive-Broadcaster.jpg" alt="ClubcastLIVE BroadcasterPro with media assets, live sources, preview, run of show and live stream monitor" width="100%">
<sub><i>BroadcasterPro, the desktop streaming app, while broadcasting: recorded media and live venue feeds at the top, a preview on the right, the run of show along the bottom, and the live stream monitor showing what's on air. The same sources, run-of-show, preview and live layout later became the core of <a href="../socialive/studio/">Socialive Studio</a>.</i></sub>

## The problem

Clubs wanted to bring big-name DJ sets and other venues' crowds onto their own screens live. This was a B2B product for DJs and venues, and the talent included Steve Aoki and The Chainsmokers. It had to work from any location, on whatever internet connection the venue had, at a time when YouTube and social media didn't offer live streaming yet.

## What I did

- **Learned Java quickly and built a desktop streaming app for Mac and PC**, with a JavaFX UI and the business logic and video playback in Java. We later slimmed it down into a small encoder application.
- **Owned all of the UI for the live encoder** and helped design its backend. I'm a named co-inventor on its patent application.
- **Worked hands-on in Janus** for the live encoder and extended its Java modules. <!-- confirm: Janus WebRTC server? -->
- **Built and maintained the Adobe AIR venue app**, a multi-venue live video wall and social-screen control system.
- **Debugged audio/video sync at the packet level**, and partnered with the open-source libav maintainers to diagnose A/V sync defects in the library.
- **Went on site at live events** to set up streaming gear, run A/V checks and fix A/V and internet problems.

## Result

- Brought live DJ sets from top talent into clubs in different countries at once.
- The encoder and streaming technology became the foundation for [Socialive](../socialive/).

## How it works

- **Capture:** the encoder captures the DJ's audio and video and streams it out over RTMP, or HLS where latency didn't matter. Streaming later moved to WebRTC.
- **Venues:** the AIR app pulls in several live feeds at once (the DJ, the crowd at a club in LA, another in Jamaica) and lets the club put any feed on its main or side screens.

## Products

### Venue App

An Adobe AIR desktop app for clubs. It showed several live video feeds at once, plus custom social screens that pulled in Twitter and Facebook posts by hashtag. An optional moderation view let a social media manager approve posts, so only approved posts appeared on screen.

**My part:** built and maintained it.

<img src="media/ClubcastLive-Player.png" alt="ClubcastLIVE venue app with chat, social feeds and live venue feeds assigned to screens" width="100%">
<sub><i>The venue app: chat between venues on the left, and on the right the available sources (hashtag feeds from Twitter and Instagram, and live venue feeds) dragged onto the club's screens, marked A and B.</i></sub>

### BroadcasterPro and the Encoder

BroadcasterPro (shown at the top of this page) was the full desktop streaming app for Mac and PC, built in Java and JavaFX. It was later slimmed down into a small encoder application that DJs ran to stream their sets.

**My part:** all of the UI, hands-on work in Janus and the Java modules, backend design, and the A/V sync debugging.

<!-- <img src="media/encoder-1.png" alt="ClubcastLIVE Encoder" width="100%">
<sub><i>Caption.</i></sub> -->

---

[← Back to all projects](../../README.md)
