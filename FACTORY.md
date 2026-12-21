# Factory design and run record

**Gireesh & Aaditya** · Dark Factory Hackathon · Exposure

The [team’s architecture](https://github.com/gireesh7014/DarkFactory/blob/6b88d85/factory/architecture.md) separates three decisions. The Coordinator can advance a stage, the Implementer can change the deliverable, and the Reviewer can reject a revision. One writer keeps the tested version stable. The trade-off is serial implementation and a pause in editing during final review. The Reviewer uses the build time to derive independent checks from the specification.

## Seats and ownership

| Seat and installed instructions | Owns | Boundary |
| --- | --- | --- |
| [Coordinator DF1221](mandates/coordinator-df1221.md) | Current scope, task assignment, acceptance evidence and FINAL | Cannot edit the application or override a rejection |
| [Implementer DF1221](mandates/implementer-df1221.md) | Current folder, implementation, regression tests, startup instructions and commits | Stops writing during review and cannot accept its own work |
| [Reviewer DF1221](mandates/reviewer-df1221.md) | Independent probes, clean startup, official checks and verdict | Uses separate scratch space and cannot patch the result |

All three seats used the GitHub Copilot SDK in BAND Desktop with model ID `auto` on GitHub Copilot Free. No fallback provider was used. The Markdown files preserve the installed text, including the owner-qualified mentions used in this room.

## Reproduce the workflow

1. Prepare Windows, WSL Ubuntu, Python 3.12 or later, a Linux Docker daemon and the organizer’s harness. Verify browser startup and Docker access from the same noninteractive WSL environment that will run the checks. The [environment notes](https://github.com/gireesh7014/DarkFactory/blob/6b88d85/infrastructure/environment-setup.md) cover the team’s machine setup.
2. Make a fresh BAND room, three distinct seats, empty memory and an empty Git repository. Keep the organizer release and evidence directory outside the result repository. Point all three working directories at that same checkout.
3. For a new run, substitute your own seat mentions in copies of the [generic templates](https://github.com/gireesh7014/DarkFactory/tree/6b88d85/factory/mandates). Record the actual harness, model and applicable settings. Install one mandate per seat and compare the installed text to the saved copy.
4. Verify permissions before dispatch. The host used BAND 0.6.3 without Docker Sandboxes. Only the three room runtimes received temporary unattended tool approval. Shell commands had the Windows user’s access. A dedicated execution account or isolated host limits that exposure. The official test containers ran in isolated mode.
5. Dispatch the current task once. The Coordinator sends the complete task and specification to both peers in numbered parts. Both workers acknowledge the scope and base. A missing part can be resent without repeating the assignment.
6. The Implementer commits the active folder. The Reviewer checks that revision, exercises startup and regressions, and runs the official harness alone. A rejection identifies a reproducible discrepancy. The Implementer adds a regression, repairs the cause and commits a new revision. The repair budget is two attempts under the first plan and one under a different second plan.
7. The Coordinator checks the accepted revision, folder tree and report before posting FINAL. Freeze the stage. Start the next folder from a copy and keep every earlier version intact.

## What the checks caught

| Stage | Candidate history | Outcome on published checks |
| --- | --- | --- |
| 1 | `30f9702` | 8/8 on first review |
| 2 | `85e8603` → `9a2f3f5` | 19/20 → 20/20 after dashboard label and ecosystem validation changes |
| 3 | `766a3ee` | 26/26 on first review |
| 4 | `0a92aee` → `00137de` → `203a6a6` | 31/32 → 30/32 → 32/32 after write reconciliation and late-scan chronology repairs |

Stage 2 illustrates why the team checked the highest contiguous stage. The first report claimed Stage 2 while one of its twelve checks failed. The Reviewer rejected it. Stage 4 shows why a repair needs a complete regression run. The first repair addressed performance, but the next report had two failures. The second repair passed all four suites.

## Time, cost and operator actions

The [full BAND export](room.json) contains 1,603 events and 92 text messages, including four human stage dispatches. On 20 December 2026 the first and last agent events were at 21:14:47 and 23:14:42 UTC. That span was **1 h 59 min 55 s** including pauses. Within it, the first dispatch at 21:16:30 to the Stage 4 FINAL at 23:14:41 took **1 h 58 min 11 s**.

The team used the Copilot Free allowance with no paid model route selected. BAND displayed **$0.00** for this room. The [official collector](usage.json) returned zero supported sessions because it covers Claude Code and Codex. It provides no Copilot token total or independent billing measurement.

- The operator adjusted the evidence reader for message boundaries, exact resends, repeated headings and status recaps. The room text stayed unchanged. Stage 3’s first handoff was labeled FIXED. Each part identified the same full commit in the body.
- After Stage 2 closed, the operator moved an untracked copy of the delivered FINAL outside the checkout. No stage files were edited.
- During Stage 4 the shared BAND service stopped responding after READY. The operator restarted it at 22:53 UTC with the team’s approval. The seats reconnected to the same room and resumed work. No task was replayed, and no debugging hint was sent. The organizer determines the effect of this interruption on autonomy.
- After the last FINAL, all three sessions were set back to interactive approval.

## Independent verification

The first GitHub clone at `0e2bebb` reproduced the accepted folder trees. In the all-folder isolated run, the first three folders passed their required suites. The fourth passed 31/32 checks. A request to `POST /acceptances` missed the one-second deadline in the small-quarter scenario. The harness claimed Stage 4 but reported 3 as the highest contiguous stage on this run. The accepted code was left frozen.

Run these commands from the organizer’s release directory with the result repository checked out alongside the release. Choose an unused output directory for each check.

```sh
python -m harness check ../band-work/result --track exposure
python -m harness run --track exposure --repo ../band-work/result --all --mode isolated --out ../band-work/checks/fresh-clone
```

Each stage has its own [startup guide](README.md#read-the-four-stages). The original application history is preserved in seven commits, one per reviewed candidate.
