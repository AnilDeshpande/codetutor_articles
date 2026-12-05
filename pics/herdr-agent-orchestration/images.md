# Herdr Agent Orchestration (Parts 1–5): images

Images for the five-part *Herdr Agent Orchestration* series. Each image is stored in this folder; the URL is what the articles embed. The diagrams are built from SVG, not image-generated.

## Part 1: An Orchestrator Above the Agents

### `d0-herdr-building-blocks.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d0-herdr-building-blocks.png

![The Herdr app and phone app are windows onto herdr-core, which runs the terminals. Below it, two spaces hold tabs and panes: Claude Code working and Codex done in project A, and Claude Code needing you in project B.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d0-herdr-building-blocks.png)

### `d1-cross-project-relay.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d1-cross-project-relay.png

![A question travels from an agent in project A to its lead, to the coordinator, to project B's lead and to the agent that knows, and the answer travels back the same way: five participants, four hand-offs each way.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d1-cross-project-relay.png)

### `d2-layer-stack.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d2-layer-stack.png

![Five stacked layers: you, giving requests and approvals; the orchestrator, your own code on your machine; Herdr, which keeps the terminals running; unmodified Claude Code and Codex; and your subscription plans.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d2-layer-stack.png)

### `d3-human-checkpoints.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d3-human-checkpoints.png

![A cross-project request moves from project A's ask, to a note delivered when project B is idle, to my yes in project B's own pane, before the work starts. Numbered checkpoints mark the four rules: work starts with me, notes never interrupt, approval stays where the work happens, and warnings never act.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d3-human-checkpoints.png)

### `d4-send-checks.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d4-send-checks.png

![Before sending, the layer checks through Herdr's status that it has the right agent, in the same session, and that the agent is idle. If not, it waits or cancels. A message is then pasted in one block. A clear or compact command first gets one screen read: if a menu is in the way it is cancelled, otherwise it is typed in one go.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/d4-send-checks.png)

## Part 2: Surviving a Reboot

### `part2-d1-reboot-layer-stack.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d1-reboot-layer-stack.png

![Four stacked layers after a reboot: you start the resume and approve the plan; the orchestrator works out which agent, conversation, model and effort belonged in each pane and proposes bringing it back; Herdr shows the panes again with a fresh shell in each; Claude Code and Codex stay gone until they're relaunched with your approval.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d1-reboot-layer-stack.png)

### `part2-d3-hook-writes-ledger-row.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d3-hook-writes-ledger-row.png

![A session starts in a pane: fresh, resumed, cleared or compacted. The agent runs the hook and hands it the session ID and how the session started. The hook adds the pane's terminal ID from Herdr and the agent's process ID, and writes one new row to the ledger.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d3-hook-writes-ledger-row.png)

### `part2-d4-snapshot-document.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d4-snapshot-document.png

![A snapshot shown as one document taken at 10:45, with one entry per terminal: Claude Code idle in content pane 1, its session found by ledger row, with recorded settings; Codex working in content pane 3, found by launch arguments, with an unknown model held for review; and a new shell in android pane 2, with the lost Claude Code session carried forward.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d4-snapshot-document.png)

### `part2-d5-session-lookup.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d5-session-lookup.png

![Three checks in order. If the pane's newest ledger row matches the running agent, use it. If not, and the launch arguments name a conversation to resume, use that. Otherwise take the most recent conversation of the same kind of agent in the same folder, mark it inferred, and ask me before using it.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d5-session-lookup.png)

### `part2-d6-planned-shutdown.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d6-planned-shutdown.png

![The planned shutdown routine: take a snapshot, ask working agents to stop safely, and wait up to five minutes, where a prompt waiting for an answer counts as not ready. If all are ready, write a final snapshot and marker, then restart. If not, report who and write nothing, and I choose to wait longer, take the quick path that writes the snapshot and marker anyway, or cancel.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d6-planned-shutdown.png)

### `part2-d7-planned-or-crash.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d7-planned-or-crash.png

![On restart, no shutdown marker means a crash. A marker with a new session started since also means a crash. A marker with no new sessions means a planned restart, and the agents come back quietly. After a crash, resumed agents get the post-crash note.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d7-planned-or-crash.png)

### `part2-d8-recovery-sequence.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d8-recovery-sequence.png

![Recovery in eight steps: I start it; the coordinator comes back first; it shows me a plan for every pane; I approve it; agents are reopened, started fresh or held; each reopened agent is checked for the right conversation; leads are reconnected to their routing names; and only after a crash, resumed agents get the post-crash note. Steps 7 and 8 stay in that order because the note makes a lead busy.](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/herdr-agent-orchestration/part2-d8-recovery-sequence.png)
