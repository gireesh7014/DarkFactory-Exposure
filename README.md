# Exposure

**Dark Factory Hackathon** · Exposure track · **Gireesh & Aaditya**

This service tracks software deployments, advisories and the risk that remains open. The dashboard shows current exposure. Historical queries let you compare the state on a given day with what was known at the time.

**[Run Stage 4](stage-4/RUN.md) · [Factory design](FACTORY.md) · [Seat mandates](mandates/) · [Full BAND session](room.json) · [Preparation workspace](https://github.com/gireesh7014/DarkFactory)**

## Start the service

From the repository root, build the final stage with Docker. A named volume preserves the SQLite database between runs.

```sh
cd stage-4
docker build -t exposure-stage-4 .
docker run --rm -e PORT=8080 -p 127.0.0.1:8080:8080 -v exposure-stage-4-data:/data exposure-stage-4
```

Open [the dashboard](http://localhost:8080/dashboard) or [the health endpoint](http://localhost:8080/health). In another terminal, run the unit tests from `stage-4/` with Python 3.12 or later.

```sh
python -m unittest -v test_server.py
```

## Read the four stages

Each folder is a self-contained service with its own source, tests, Dockerfile and startup guide. Start from the linked guide for the version you want. Use a separate data volume per stage.

| Stage | What changed | Accepted revision | BAND run |
| --- | --- | --- | ---: |
| [1 · Service](stage-1/RUN.md) | HTTP API and durable SQLite storage | `30f9702` | 8/8 |
| [2 · Dashboard](stage-2/RUN.md) | Browser view and ecosystem filters | `9a2f3f5` | 20/20 |
| [3 · Dependencies](stage-3/RUN.md) | Dependency paths and historical state with `as_of` | `766a3ee` | 26/26 |
| [4 · Revisions](stage-4/RUN.md) | Late scans, revised advisories, risk acceptance and historical knowledge with `known` | `203a6a6` | 32/32 |

The totals are cumulative results from the organizer’s published isolated checks during BAND review. **Stage 4 is timing-sensitive.** A later GitHub clone passed 31/32 when `POST /acceptances` exceeded the one-second limit. The organizer’s full evaluation determines the competition score.

## Team and evidence

| Team member | Factory responsibilities |
| --- | --- |
| Gireesh | Agent intelligence, mandates, collaboration and autonomous workflow |
| Aaditya | Execution environment, model infrastructure, testing and evaluation |

The seven application commits preserve the original BAND Implementer history, including the candidates rejected during review. [FACTORY.md](FACTORY.md) records the decisions, repairs, runtime settings, costs and service interruption. [usage.json](usage.json) contains the official collector output. It does not measure Copilot sessions.

The [full session export](room.json) contains 1,603 events. Search for `REJECT stage 2` to see the first repair or `FINAL stage 4` to locate the accepted revision, folder tree and isolated report.
