# Exposure

**Dark Factory Hackathon 2026** · Exposure track · [Gireesh Mishra](https://github.com/gireesh7014) & [Aaditya](https://github.com/Aaditya210905)

Three coding agents in one BAND Desktop room built **Exposure**, a service that helps operations teams decide what to patch when maintenance time is limited. The dashboard shows current exposure. Historical queries let you compare the state on a given day with what was known at the time.

**[Start the service](#start-the-service) · [Four stages](#read-the-four-stages) · [Factory design](FACTORY.md) · [Review timeline](#review-timeline) · [Team and evidence](#team-and-evidence)**

[![Stage 4 dashboard on day 6 with four open exposures and a fleet risk of 930](https://raw.githubusercontent.com/gireesh7014/DarkFactory/a0c6ed7f1ee302c5330e48182058a0f692c8d6ee/factory/assets/exposure-dashboard.png)](https://github.com/gireesh7014/DarkFactory/blob/a0c6ed7f1ee302c5330e48182058a0f692c8d6ee/factory/dashboard-demo.md)

*Stage 4 · Synthetic fleet · [Reproduce the dashboard in Docker](https://github.com/gireesh7014/DarkFactory/blob/a0c6ed7f1ee302c5330e48182058a0f692c8d6ee/factory/dashboard-demo.md)*

## Start the service

### Run Stage 4 with Docker

Use Git and a running Docker daemon. If you already have a checkout, open `stage-4/` and start at the build command. A named volume preserves the SQLite database between runs.

```sh
git clone https://github.com/gireesh7014/DarkFactory-Exposure.git
cd DarkFactory-Exposure/stage-4
docker build -t exposure-stage-4 .
docker run --rm -e PORT=8080 -p 127.0.0.1:8080:8080 -v exposure-stage-4-data:/data exposure-stage-4
```

| Local resource | What to check |
| --- | --- |
| [Service health](http://127.0.0.1:8080/health) | HTTP 200 and `{"status":"ok"}` |
| [Operations dashboard](http://127.0.0.1:8080/dashboard) | The dashboard needs the operations token configured when a fleet is loaded. |
| [Sample fleet walkthrough](https://github.com/gireesh7014/DarkFactory/blob/a0c6ed7f1ee302c5330e48182058a0f692c8d6ee/factory/dashboard-demo.md) | Separate disposable container, four fictional deployments and a historical query |
| [Stage 4 startup guide](stage-4/RUN.md) | Port, storage, focused tests and query parameters |

### Run the local tests

In another terminal, run the unit tests from `stage-4/` with Python 3.12 or later.

```sh
python -B -m unittest -v test_server.py
```

## Read the four stages

Each folder is a self-contained service with its own source, tests, Dockerfile and startup guide. Start from the linked guide for the version you want. Use a separate data volume per stage.

| Stage and startup guide | What changed | Accepted revision | BAND review | Fresh clones |
| --- | --- | --- | ---: | ---: |
| [1 · Service](stage-1/RUN.md) | Fleet records, advisories, scans and daily patch plans | [`30f9702`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/30f97026820102d3a889a278b68ec608d7da9cd2) | 8/8 | 8/8 |
| [2 · Dashboard](stage-2/RUN.md) | Four package ecosystems, shared upgrade slots and the dashboard | [`9a2f3f5`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/9a2f3f544d7c3aeb5911e1db82a035991faef50c) | 20/20 | 20/20 |
| [3 · Dependencies](stage-3/RUN.md) | Dependency paths and historical state with `as_of` | [`766a3ee`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/766a3eedeed40fb56a398649aa1471b785cd262b) | 26/26 | 26/26 |
| [4 · Revisions](stage-4/RUN.md) | Late scans, revised advisories, risk acceptance and historical knowledge with `known` | [`203a6a6`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/203a6a6532740878e1fad2745d993add294a0505) | 32/32 | 31/32 |

The totals are cumulative results from the organizer’s published isolated checks. The organizer’s full evaluation determines the competition score.

> [!IMPORTANT]
> **Stage 4 is timing-sensitive.** Both fresh clones claimed Stage 4 and reported Stage 3 as the highest stage with every published check passing. Each missed the one-second deadline on one request.

| Isolated check | Stage 4 result | Request over one second |
| --- | ---: | --- |
| First clone [`0e2bebb`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/0e2bebb9863f285ebf0a12942fd0856d3cf0477c) | 31/32 | `POST /acceptances` |
| Second clone [`43ab95c`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/43ab95cd8801ab47852d7150087c3a2a7e6f4bfe) | 31/32 | `GET /deployments/d021` |

<details>
<summary><strong>Source, Dockerfiles and local tests by stage</strong></summary>

| Folder | Build | Service | Browser | Local tests |
| --- | --- | --- | --- | ---: |
| [stage-1/](stage-1/) | [Dockerfile](stage-1/Dockerfile) | [server.py](stage-1/server.py) | — | [9 tests](stage-1/test_server.py) |
| [stage-2/](stage-2/) | [Dockerfile](stage-2/Dockerfile) | [server.py](stage-2/server.py) | [dashboard.html](stage-2/dashboard.html) | [16 tests](stage-2/test_server.py) |
| [stage-3/](stage-3/) | [Dockerfile](stage-3/Dockerfile) | [server.py](stage-3/server.py) | [dashboard.html](stage-3/dashboard.html) | [20 tests](stage-3/test_server.py) |
| [stage-4/](stage-4/) | [Dockerfile](stage-4/Dockerfile) | [server.py](stage-4/server.py) | [dashboard.html](stage-4/dashboard.html) | [28 tests](stage-4/test_server.py) |

</details>

## How the factory works

The [team’s architecture](https://github.com/gireesh7014/DarkFactory/blob/6b88d85/factory/architecture.md) separates three decisions. The Coordinator can advance a stage, the Implementer can change the deliverable, and the Reviewer can reject a revision.

| Seat and installed instructions | Owns | Boundary |
| --- | --- | --- |
| [Coordinator DF1221](mandates/coordinator-df1221.md) | Current scope, task assignment, acceptance evidence and FINAL | Cannot edit the application or override a rejection |
| [Implementer DF1221](mandates/implementer-df1221.md) | Current folder, implementation, regression tests, startup instructions and commits | Stops writing during review and cannot accept its own work |
| [Reviewer DF1221](mandates/reviewer-df1221.md) | Independent probes, clean startup, official checks and verdict | Uses separate scratch space and cannot patch the result |

All three seats used the GitHub Copilot SDK in BAND Desktop with model ID `auto` on GitHub Copilot Free. No fallback provider was used.

[Reproduce the workflow](FACTORY.md#reproduce-the-workflow) · [Review and repair decisions](FACTORY.md#what-the-checks-caught) · [Time, cost and operator actions](FACTORY.md#time-cost-and-operator-actions)

## Review timeline

The seven application commits preserve the original BAND Implementer history, including the candidates rejected during review. The [full session export](room.json) contains 1,603 events. Search for `REJECT stage 2` to see the first repair or `FINAL stage 4` to locate the accepted revision, folder tree and isolated report.

| UTC · 20 Dec 2026 | Room message | Candidate | Published checks |
| --- | --- | --- | ---: |
| 21:39:27 | `ACCEPT stage 1` | [`30f9702`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/30f97026820102d3a889a278b68ec608d7da9cd2) | 8/8 |
| 21:58:01 | `REJECT stage 2` | [`85e8603`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/85e8603d8b4503e606b992f0a41c3d165e3aa78a) | 19/20 |
| 22:05:01 | `ACCEPT stage 2` | [`9a2f3f5`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/9a2f3f544d7c3aeb5911e1db82a035991faef50c) | 20/20 |
| 22:26:15 | `ACCEPT stage 3` | [`766a3ee`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/766a3eedeed40fb56a398649aa1471b785cd262b) | 26/26 |
| 22:58:17 | `REJECT stage 4` | [`0a92aee`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/0a92aee1543b55089ad66002f64d6ce9b94fe631) | 31/32 |
| 23:05:22 | `REJECT stage 4` | [`00137de`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/00137de6c7eee09dedfc0d4cc77e0fdf09a1e873) | 30/32 |
| 23:14:06 | `ACCEPT stage 4` | [`203a6a6`](https://github.com/gireesh7014/DarkFactory-Exposure/commit/203a6a6532740878e1fad2745d993add294a0505) | 32/32 |

### A bug the Reviewer caught

A scan taken on **day 6** arrived on **day 20**. The service counted from the arrival date and set the fix deadline to day 110. The correct deadline was **day 96**. All 27 local tests had passed.

The Implementer replayed the deployment’s events in date order and added a [regression test](stage-4/test_server.py#L644). The Reviewer checked the [new revision](https://github.com/gireesh7014/DarkFactory-Exposure/commit/203a6a6532740878e1fad2745d993add294a0505) before the Coordinator froze Stage 4.

## Team and evidence

| Team member | Factory responsibilities |
| --- | --- |
| [Gireesh Mishra](https://github.com/gireesh7014) | AI agent intelligence, mandates, collaboration and autonomous workflow |
| [Aaditya](https://github.com/Aaditya210905) | Execution environment, model infrastructure, testing and evaluation |

| Record | Where to look |
| --- | --- |
| [FACTORY.md](FACTORY.md) | Design decisions, setup, repair budget and independent verification |
| [mandates/](mandates/) | Three installed seat instructions with harness, model and provider |
| [room.json](room.json) | 1,603 events, 92 text messages and four human stage dispatches |
| [usage.json](usage.json) | Official collector output. It does not measure Copilot sessions. |

**Room duration** · 1 h 59 min 55 s from the first to the last agent event, including pauses. BAND displayed **$0.00** for this room.

**Service interruption** · During Stage 4 the shared BAND service stopped responding after READY. The operator restarted it at 22:53 UTC with the team’s approval. The seats reconnected to the same room and resumed work. [Full operator record](FACTORY.md#time-cost-and-operator-actions)

[Independent verification commands](FACTORY.md#independent-verification) · [Participant guide](https://github.com/gireesh7014/DarkFactory/blob/a0c6ed7f1ee302c5330e48182058a0f692c8d6ee/starfield-buildathon-2026/docs/participant-guide.md) · [Preparation workspace](https://github.com/gireesh7014/DarkFactory)
