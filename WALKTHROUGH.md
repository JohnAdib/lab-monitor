# Walkthrough

A lab run moves plates between instruments. The **simulator** (Go) plays the run and
streams events. The **web app** (React) draws one lane per instrument and shows
failures that a scientist can act on.

## The system

```mermaid
flowchart LR
  subgraph Simulator["Simulator (Go, :5002)"]
    E[Engine<br/>runs the steps] -->|Publish| S[Stream<br/>seq + replay buffer]
    R[POST .../steps/:step/retry] -->|ClaimRetry| E
  end
  subgraph Browser["Web app (React, :3000)"]
    H[useRunStream] --> ST[runState<br/>pure reducer]
    ST --> UI[Timeline + FailurePanel]
    UI -->|Retry| RT[useRetry]
  end
  S -->|GET /runs/:id snapshot + seq| H
  S -->|WebSocket ?resume_from=seq| H
  RT --> R
```

## What was broken

| Area | Starter behaviour | Effect on screen |
| --- | --- | --- |
| Stream | Every event had `seq: 0`, no history | A reconnect lost events for good, with no warning |
| Duplicates / order | Nothing to tell them apart | Repeats and late events corrupt the state |
| Gap | Server sent nothing when the history was gone | A failure and its retry could vanish silently |
| State layer | Empty | Blank timeline |
| Retry endpoint | `501 not implemented` | Button did nothing |

## How it works now

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Simulator
  B->>S: GET snapshot
  S-->>B: state + seq = 40
  B->>S: open socket, resume_from = 40
  S-->>B: replay 41, 42 ... then live
  Note over B,S: socket drops at 57
  B->>S: reconnect, resume_from = 57
  alt still in the buffer
    S-->>B: replay 58 ... then live
  else already evicted
    S-->>B: {type: "gap", from: 57, earliest: 90}
    S-->>B: replay 90 ... then live
    Note over B: red banner: events were lost
  end
```

**Server (Go)**

- Each event gets a **monotonic `seq`**. The last N are kept in a **bounded replay buffer**.
- `Subscribe(resumeFrom)` copies the backlog and registers the listener **under one lock**, so no event slips between the replay and live delivery.
- If the events after `resumeFrom` were evicted, the server sends a **gap frame** before the replay.
- A **slow viewer is disconnected**, never waited on, and never skipped silently. It reconnects and resumes.

**Browser (TypeScript)**

- Events **apply as they arrive** and **merge regardless of order**: a reported field is kept, and a status only moves forward (pending → running → done/failed).
- A duplicate `seq` is ignored. The client resumes from its last **contiguous** seq, so one lost event never freezes the screen.
- A **hole** (a missing seq) is reported once more than 5 later events, or a run-level event, have arrived past it.
- The gap banner is **sticky**, and a completed run stays completed.

| Banner | When |
| --- | --- |
| red `gap` | The server said events were lost |
| amber `stale` | Socket closed, or a hole is open |
| `connecting` | The run exists but the socket is not open yet |
| none | Live |

## Retry (Problem 2)

```mermaid
flowchart LR
  F[Step failed] --> Q{retryable?}
  Q -->|yes| B[Retry button] --> P[202: waiting for attempt N] --> EV[Stream shows attempt N]
  Q -->|no| G[Guidance: fix at the instrument,<br/>then start a new run]
```

| Response | Meaning |
| --- | --- |
| `202` | Queued. Only the stream confirms that it ran |
| `404 unknown_step` | No such step |
| `409 not_failed` | Already retried or running; the body says the current status |
| `422 not_retryable` | The instrument refused; `fault` says why |

- `ClaimRetry` decides all four outcomes **under one lock**, so two clicks can't both claim.
- The UI never claims success when the button is clicked. The card clears only when the stream shows the new attempt.
- Failures that were retried, or overtaken by a completed run, move to **history**.
- Instrument details come from a generic **context list**, with no per-instrument code.

## Where the code is

| Concern | Files |
| --- | --- |
| Stream, buffer | `simulator/stream.go`, `buffer.go` |
| Gap frame, socket | `simulator/ws.go`, `ws_frames.go`, `ws_chaos.go` |
| Retry | `simulator/retry.go`, `retry_http.go` |
| State reducer | `web/src/lib/runState.ts`, `web/src/lib/state/*` |
| Hooks | `web/src/hooks/useRunStream.ts`, `useRetry.ts`, `useNow.ts` |
| Failure UI | `web/src/components/failures/*` |

## Quality

- Test-first. Every fix started as a failing test.
- `go test -race` is clean, and there are 151 web tests at 100% coverage on the new code.
- The provided acceptance and disconnect browser checks pass.
- Files are 100 lines or fewer, with logic in `lib/`, React in `hooks/` and `components/`.

## Demo

```sh
docker compose up -d && (cd web && pnpm dev)   # http://localhost:3000
FAIL_STEP=warm_reagent_plate docker compose up -d simulator   # retryable failure
FAIL_STEP=read_plate docker compose up -d simulator           # not retryable
SOCKET_KILL_MS=2500 SOCKET_REJECT_MS=6000 REPLAY_BUFFER_SIZE=2 docker compose up -d simulator  # gap
REORDER_PCT=30 DUPLICATE_PCT=20 docker compose up -d simulator  # out of order + duplicates
docker compose up -d simulator   # back to normal
```

Reload the page and press **Start a run** after each scenario.

## Known limits

- A hole with 5 or fewer events after it, and no run-level event, still shows as live.
- A snapshot holds only each step's current attempt, so an earlier failure can be missing after a reload.
- There is no stream epoch, so a page left open across a simulator restart can attach to a new run with the same id.
