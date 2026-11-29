# Cat Dash

**A live dashboard for my two cats: litter box, RFID feeders and robot vacuum in one place, with forecasts and per-cat insights the vendor apps don't offer.**

| | |
|---|---|
| **When** | 2026 |
| **My role** | Solo personal project, built with Claude Code |
| **Tech** | Python, FastAPI, SQLite, server-sent events, MQTT; plain HTML/CSS/JavaScript modules with no build step |
| **Links** | [Code on GitHub](https://github.com/orthatg/cat-dash) |

<img src="media/cat-dash-dashboard.png" alt="Cat Dash dashboard with an alert bar, waste drawer gauge, litter level, cleaning status and a card for each cat" width="100%">
<sub><i>The dashboard in demo mode. An alert bar on top flags what needs attention first. Below it: the waste drawer gauge with an "empty by" forecast, the litter level, the last litter box clean and Roomba run, then a card per cat with today's eating and litter visits. The history strip at the bottom shows patterns worked out from the data.</i></sub>

## The problem

Each device in the house has its own app: the Litter-Robot, two Petlibro feeders, the Roomba. None of them answer the questions I actually have, like "when do I need to empty the drawer?", "has each cat eaten today?" or "is something stuck?". I wanted one screen that answers them at a glance, and that can later be a module in a larger home dashboard.

## What I did

- **Integrated three device platforms with no official APIs:** the Litter-Robot 4 over a GraphQL websocket, two Petlibro One RFID feeders with a client I wrote myself, and a Roomba i7+ read-only over its local MQTT connection. Each sits behind an adapter that maps it to shared, vendor-neutral models.
- **Worked out data the devices don't report.** The Litter-Robot doesn't log when the drawer is emptied, so Cat Dash detects it from drops in the drawer level history and forecasts the next "empty by" time from the median fill rate of recent cycles.
- **Identified which cat used the litter box** by matching each weight reading to the nearest cat profile. It agreed with the manufacturer's own matching on all 77 readings where both were available.
- **Built insights across devices**, such as how often each cat visits the litter box and how much likelier a visit is right after eating than by chance.
- **Designed the interface**: an attention bar for the most urgent problem, gauges and drawings instead of raw numbers, and a light theme with an optional dark one.
- **Used Claude Code throughout** for implementation, tests and design iterations, reviewing and directing each change.

## How it works

- **Live updates:** the Litter-Robot pushes status changes over a websocket within seconds; the feeders are polled every 60 seconds. The backend keeps history in SQLite and sends the dashboard a server-sent event stream whenever something changes.
- **Careful with accounts:** passwords live in the macOS Keychain, never in files or git. Login tokens are cached so restarts don't resend passwords, and a rejected login waits 30 minutes before retrying so the account doesn't get locked.
- **Tested against real data:** device responses were captured from live hardware, anonymized, and used as test fixtures, so the test suite runs with no network.
- **Demo mode:** the same front-end code runs with a local data model in place of the API, so the dashboard can be shown without any devices.

## What's next

Alerts (drawer nearly full, no clean cycle while cats are visiting, feeder blocked), and sending only what changed over the live stream instead of the full snapshot.

---

[← Back to all projects](../../README.md)
