# Socialive

**An enterprise video platform: a suite of about 8 browser apps for creating, recording, live-streaming and editing video, with everything flowing into one content library.**

| | |
|---|---|
| **When** | 2017 – 2026 |
| **My role** | Lead Interactive Engineer (2017–2020) → Director of Engineering, Front-End (2020–2026) |
| **Team** | Led front-end and full-stack teams of 3–12; at one point managed 2 full-stack teams through their managers |
| **Tech** | JavaScript, React, Redux, Vite, Yarn workspace monorepo, REST + GraphQL, Canvas, Web Audio API, WebRTC, Playwright |
| **Links** | [socialive.us](https://socialive.us) · Code is private |

Socialive grew out of the encoder and streaming technology from [ClubcastLIVE](../clubcastlive/). Companies use it to produce town halls, webinars, podcasts and social clips without a production crew. It serves Fortune 500 companies, including in regulated industries such as financial services, was part of the Facebook Live beta, and was a launch partner for LinkedIn Live at its debut.

## Products

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="studio/"><img src="media/socialive-studio.png" alt="Socialive Studio" width="100%"></a><br>
      <b><a href="studio/">Studio →</a></b>
      <br><sub>Browser-based broadcast production. I led and built all of the UI, wrote the 30 fps Canvas compositor, and am a co-inventor on its patent application.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="editor/"><img src="media/socialive-editor.png" alt="Socialive Editor" width="100%"></a><br>
      <b><a href="editor/">Editor →</a></b>
      <br><sub>Edit video by editing its transcript, with AI enhancements. The biggest project on the platform; I oversaw its architecture and roadmap.</sub>
    </td>
    <td width="33%" valign="top">
      <!-- <a href="catalyst/"><img src="catalyst/media/hero.png" alt="Catalyst" width="100%"></a><br> -->
      <b><a href="catalyst/">Catalyst →</a></b>
      <br><sub>Socialive's AI video product (2026). I managed the team, built prototypes and formed a cross-functional tiger team.</sub>
    </td>
  </tr>
</table>

### Also on the platform

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="media/socialive-portal-home.png" alt="Socialive Portal home screen" width="100%">
      <br><b>Portal</b>
      <br><sub>The central content library and the launch point for every other app: start a project, invite someone to record, or open the Recording Booth.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="media/socialive-greenroom.png" alt="Socialive Guest view with live and backstage participants" width="100%">
      <br><b>Guest (Greenroom)</b>
      <br><sub>Invited guests join from a link. Producers move people between backstage and live, and can record the session.</sub>
    </td>
  </tr>
</table>

- **Recording Booth:** one person records themselves, with or without screen share.
- **2 video compositing applications** my team was responsible for.

## Leading the team

- **Owned the front-end architecture** across about 8 applications, set roadmaps with Product, ran planning in Jira, and represented engineering to the Product and Go-To-Market teams.
- **Worked across 4 engineering teams:** led the core front-end architecture team, advised Product Engineering, and partnered with Platform, DevOps, QA and Mobile.
- **Kept the team shipping through years of staff reductions** by taking on product management, sprint planning and backlog work myself, absorbing the backlog of a team that was cut, and narrowing parallel workstreams down to focus on Catalyst.
- **Stayed hands-on:** a main contributor in the codebase through about 2023, then pair programming, PR reviews and technical research, and back to more hands-on AI prototyping in 2026.

## Result

- **Weekly releases**, plus off-cycle releases when needed, across about 8 applications for roughly 5 years of reductions.
- **Hundreds of automated Playwright tests**, written with AI assistance, saving the QA team about one day per week. I led the rollout of Playwright.
- **Claude Code for all 11 engineers:** I championed it and wrote the approved budget proposal. PRs moved faster, and the team cleared long-standing, hard-to-reproduce bugs.

## AI tooling I built for the team

- **Ticket writer:** an AI tool that drafts Jira tickets with clear descriptions and testing notes, and checks the backlog for duplicates first.
- **Feature-flag drift checker:** compares the options defined in each feature flag with what the code actually uses, to find drift and obsolete options.
- **Chatbot analytics:** reports and dashboards, including user sentiment, built from LangSmith trace data with Claude Code.
- **Code as the design source of truth:** started a project to sync the production React component library into Paper over MCP, so designers change real components instead of mockups. It was still in verification when I left.

## How it's built

- **Front end:** React with Redux as both the data layer and an event system, JavaScript with shared TypeScript libraries, built with Vite in a Yarn workspace monorepo. APIs are REST plus a GraphQL gateway.
- **Backend** (familiar with): AWS Lambda and S3, Spring Boot, Python, Node, and ffmpeg-based microservice pipelines.
- **Security:** the platform has SSO and is SOC 2 compliant; I worked with the CTO to fix penetration-test findings.

---

[← Back to all projects](../../README.md)
