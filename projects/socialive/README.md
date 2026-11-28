# Socialive

**An enterprise video platform: a suite of browser apps for creating, recording, live-streaming and editing video, with everything flowing into one content library.**

| | |
|---|---|
| **When** | 2017 – 2026 |
| **My role** | Lead Interactive Engineer (2017–2020) → Director of Engineering, Front-End (2020–2026) |
| **Team** | Led front-end and full-stack teams of 3–12; at one point managed 2 full-stack teams through their managers |
| **Tech** | JavaScript, React, Redux, Vite, Yarn workspace monorepo, REST + GraphQL, Canvas, Web Audio API, WebRTC, Playwright |
| **Links** | [socialive.us](https://socialive.us) · Code is private |

<!-- HERO IMAGE: add media/hero.png, then uncomment
<img src="media/hero.png" alt="Socialive Studio broadcast production screen" width="100%">
<sub><i>Caption.</i></sub>
-->

## The problem

Companies wanted to produce professional live and recorded video (town halls, webinars, podcasts, social clips) without a production crew or special hardware. Socialive set out to put a full broadcast studio in the browser, on the ordinary laptops employees already had, and to keep every piece of content in one place afterward.

Socialive grew out of the encoder and streaming technology from [ClubcastLIVE](../clubcastlive/).

## What I did

- **Led and built the entire UI for Studio**, the browser-based broadcast production app, and helped design its backend. I'm a named co-inventor on its patent application ([US 2021/0314665 A1](https://patents.google.com/patent/US20210314665A1/)).
- **Wrote Studio's Canvas compositor**, which mixes live webcams, live streams and multiple videos with transitions, animations and overlays at 30 fps in the browser, and streams the result to a backend service that produces the final MP4.
- **Profiled and tuned Studio's rendering and memory use** so live production ran smoothly on integrated graphics in older corporate laptops.
- **Debugged audio/video desync** at a deep level, building on the packet-level A/V sync work I did on the ClubcastLIVE encoder.
- **As Director, owned the front-end architecture** across about 8 applications, set roadmaps, ran planning in Jira and represented engineering to the Product and Go-To-Market teams.
- **Kept the team shipping through years of staff reductions** by taking on product management, sprint planning and backlog work myself, absorbing the backlog of a team that was cut, and bringing in AI tooling (below).

## Result

- **Weekly releases**, plus off-cycle releases when needed, across about 8 applications for roughly 5 years of reductions.
- **Hundreds of automated Playwright tests**, written with AI assistance, saving the QA team about one day per week.
- **Claude Code for all 11 engineers:** I championed it and wrote the approved budget proposal. PRs moved faster, and the team cleared long-standing, hard-to-reproduce bugs.
- Socialive was part of the Facebook Live beta and a launch partner for LinkedIn Live at its debut, and it serves Fortune 500 companies, including in regulated industries such as financial services.

## How it works

- **Front end:** React with Redux as both the data layer and an event system, JavaScript with shared TypeScript libraries, built with Vite in a Yarn workspace monorepo. APIs are REST plus a GraphQL gateway.
- **Studio compositing:** all mixing happens in a Canvas in the browser at 30 fps. The composited stream goes to a backend service that records it to MP4.
- **Editor AI:** AI enhancements trigger ffmpeg-based microservice pipelines on the backend, which call GPU-accelerated AI enhancement services.
- **Security:** the platform has SSO and is SOC 2 compliant; I worked with the CTO to fix penetration-test findings.

## Products

All content from every app flows back into the user's library in Portal.

### Studio

Browser-based broadcast production. A producer lines up pre-recorded and live sources on a timeline of content cards, previews the next shot, takes it live, and sends the broadcast to several channels at once, such as LinkedIn Live or a Zoom RTMP stream.

**My part:** led and built all of the UI, wrote the Canvas compositor, did the performance tuning, and helped design the backend.

<!-- <img src="media/studio-1.png" alt="Socialive Studio" width="100%">
<sub><i>Caption.</i></sub> -->

### Guest (Greenroom)

Invited guests join a live stream or recording from a link, and producers can guide the session from here.

<!-- <img src="media/guest-1.png" alt="Socialive Guest" width="100%">
<sub><i>Caption.</i></sub> -->

### Portal

The central content library and the launch point for every other app.

<!-- <img src="media/portal-1.png" alt="Socialive Portal" width="100%">
<sub><i>Caption.</i></sub> -->

### Recording Booth

A single person records themselves, with or without screen share.

<!-- <img src="media/booth-1.png" alt="Socialive Recording Booth" width="100%">
<sub><i>Caption.</i></sub> -->

### Editor

The biggest project on the platform. Users clip and edit video by editing its transcript text, apply AI enhancements (eye contact, studio voice, sharpening, super resolution), add overlays and b-roll, change layouts and build a timeline of videos.

**My part:** as Director, oversaw the architecture and design, set the roadmap, ran the team's planning and meetings, and contributed code.

<!-- <img src="media/editor-1.png" alt="Socialive Editor" width="100%">
<sub><i>Caption.</i></sub> -->

### Catalyst

Socialive's AI product, announced in September 2026.

**My part:** managed the team building it and focused the whole engineering team on its launch. Built prototypes, including features that use third-party MCP servers. Formed a cross-functional tiger team from design, front-end, QA and Platform to speed up development. Oversaw the team's use of MediaBunny for frame-accurate video export in the browser.

<!-- <img src="media/catalyst-1.png" alt="Catalyst by Socialive" width="100%">
<sub><i>Caption.</i></sub> -->

## AI tooling I built for the team

- **Ticket writer:** an AI tool that drafts Jira tickets with clear descriptions and testing notes, and checks the backlog for duplicates first.
- **Feature-flag drift checker:** compares the options defined in each feature flag with what the code actually uses, to find drift and obsolete options.
- **Chatbot analytics:** reports and dashboards, including user sentiment, built from LangSmith trace data with Claude Code.
- **Code as the design source of truth:** started a project to sync the production React component library into Paper over MCP, so designers change real components instead of mockups. It was still in verification when I left.

---

[← Back to all projects](../../README.md)
