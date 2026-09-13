---
name: agent-run-forensics
description: Use when investigating what a previous agent session actually did, explaining an unexplained file change or command, reproducing a failure someone else reported, turning a failed session into an offline regression test, or comparing how different models would have handled the same task.
---

# Agent Run Forensics

Answer questions about a run that already happened from its recording, not from the agent's memory of it.

## When to Activate

- Investigating why a previous agent session changed a file, ran a command, or broke a build
- Explaining an agent-authored change that arrived with no review thread or reasoning trail
- Reproducing a failure a colleague reported, without their API key or their machine
- Turning a failed session into a regression test that costs nothing to run in CI
- Auditing which files a run touched, including ones nobody mentioned
- Deciding whether a different model would have made a different choice at a given step
- Verifying a claim about a past run before acting on it

## Why Memory Is Not Evidence

An agent asked "why did you do that?" answers from a summary of its own context window. That summary is missing the tool results, the shell exit codes, and the files that changed without anyone mentioning them. The answer comes out fluent and confident, and is sometimes wrong — which is worse than "I don't know", because it gets believed.

A transcript is not evidence either. It is the conversation's projection of the run, not the run.

The rule this skill enforces: **when the question is about something that already happened, read the trace before answering.** If a recording exists, guessing is the wrong process even when the guess turns out right.

## Prerequisites

```bash
node --version                          # Node 20+
which orca || npm install -g orcareplay # exposes an MCP server; register it as `orca`
orca list                               # at least one run, or there is nothing to read
```

If there is no recording, say so plainly and offer to start one. Do **not** fall back to reconstructing the session from memory — that is the failure this skill replaces.

```bash
orca record claude                      # or codex, opencode, openclaw, grok
orca record generic-openai -- python my_agent.py
```

## Pick The Tool By The Question

| Question | Tool | Why |
| --- | --- | --- |
| Which runs exist? | `orca_list_runs` | newest first, names the run each fork came from |
| What happened? | `orca_show_run` | full timeline: model turns with token counts and stop reasons, tool calls with arguments and results, shell commands with exit codes, files changed |
| Why did this happen? | `orca_graph` with `to: <event seq>` | only the causal chain that produced that one event |
| Where can a fork start? | `orca_checkpoints` | points where the conversation prefix is complete and the workspace was snapshotted |
| Does it still reproduce? | `orca_replay` | re-runs the recording and reports what could not be reproduced |
| Would another model do better? | `orca_compare` | forks from one checkpoint onto several models |

Reach for `orca_graph` first on a "why" question. Reading a 200-event timeline and reasoning over it is slower, costs more context, and invites exactly the confident guess this skill exists to prevent.

## Keep Observed And Derived Facts Apart

Every edge `orca_graph` returns carries a label:

- **`recorded`** — the recorder observed it happen and wrote it into the trace.
- **`inferred`** — derived at query time from a rule the edge names. The trace does not vouch for it.

These are different epistemic claims and must stay different in the answer:

- Correct: "The trace shows the `rm` at step 14 removed it."
- Correct: "This looks like the `rm` at step 14, going by timing — that edge is inferred, not recorded."
- Wrong: "Step 14 removed it." (when the edge was inferred)

Name the rule whenever an inferred edge carries the conclusion.

## Reading A Replay Verdict

```text
info replaying exchanges=6 egress=blocked
info replay.done reused=6/6 exact=6 divergences=0 exit=0
```

- `reused=6/6` — every exchange was matched against the recording.
- `exact=6` — every request matched byte for byte. Anything that drifted is reported with its size rather than quietly normalized into a pass.
- `divergences=0` — nothing drifted.

`reused=3/5` is usually not a partial failure. Harnesses make calls for themselves — a quota probe, a session-naming request — and a replay does not repeat them.

## Comparing Models

`orca_compare` forks one run onto several models from the same checkpoint: same files, same conversation prefix, so the model is the only variable. Grade with `verify`, a shell command whose exit code is the verdict — something the repository already declares (`npm test`, `npm run typecheck`) or an explicitly local binary (`./node_modules/.bin/tsc --noEmit`).

Three approvals are needed, and they are not the same question:

1. **Disclosure** — every model named receives the run's files and conversation prefix.
2. **Side effects** — each fork is a live agent, not a replay: from the fork point on, its shell commands execute for real.
3. **Cost** — models times forks, in real money.

## Anti-Patterns

- Answering a "why did you..." question from memory when a recording exists. A fluent reconstruction that happens to be right is still the wrong process; the next one will be wrong and will read identically.
- Presenting an inferred edge as recorded. Collapsing the two into one confident sentence is the specific failure this skill prevents.
- Replaying without a scratch worktree. Replay otherwise restores the recorded filesystem over the working tree for the run's duration — uncommitted work is absent meanwhile, and stays absent if the replay is interrupted.
- Replaying before reading the recorded shell commands. A replay is not a dry run: the agent process runs again, so every command it issued runs again.
- Calling a matching replay a determinism result. The model is not re-asked; its recorded answers are served back.
- Describing replay as a sandbox. Blocked egress here means model-provider egress, not network isolation.
- Grading a model comparison with `npx <tool>`. With no local install, npx runs whatever the registry currently has under that name.
- Treating an empty trace as "nothing happened". It means the harness was not captured — usually an agent that pins its own origin and reads no base-URL variable.

## Limitations

- It only sees what was recorded; unrecorded sessions are unrecoverable.
- A session typed in interactively replays approximately rather than exactly, because those prompts were never on the wire; the replay output says which is which.
- `inferred` edges are a reading of the trace, not something the recorder witnessed.
- Replay reproduces the agent's side of the run against today's world: external state the run depended on is whatever it is now.

## Checklist

- [ ] Confirmed a recording exists (`orca list`) before answering any question about a past run
- [ ] Used `orca_graph` for a "why" question instead of reading the whole timeline
- [ ] Labelled every causal claim as recorded or inferred, and named the rule behind any inferred one
- [ ] Read the recorded shell commands before the first replay, and flagged anything reaching a database, container, package manager, or another host
- [ ] Replayed into a scratch worktree so uncommitted work in the working tree is untouched
- [ ] Reported the replay verdict line verbatim rather than a narrative summary of it
- [ ] Checked whether a non-matching `reused` count is harness self-traffic before calling it a failure
- [ ] Did not describe a matching replay as proof of determinism, or a blocked replay as a sandbox
- [ ] Obtained disclosure, side-effect, and cost approval separately before any model comparison
- [ ] Graded a comparison with a command the repository declares, never `npx <tool>`
