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
