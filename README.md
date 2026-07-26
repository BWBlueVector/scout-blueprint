# The Scout Blueprint

A copy-paste prompt that builds a complete, persistent, voice-enabled AI assistant system on Claude Code — for $0/month beyond a Claude subscription. Not a demo or a toy: this is the actual spec I used to build my own daily-driver assistant ("Scout"), generalized so anyone can build their own version with their own name and theme.

## What it builds

Four working parts, in order:

- **A Brain** — a `CLAUDE.md` identity/rules file that loads at the start of every session, so the assistant's personality, priorities, and guardrails are active from message one.
- **A Memory Bank** — a linked-markdown memory system (with a project-folder convention, a lessons-learned mechanism, and a cross-project "playbook" pattern so the system gets smarter from its own history instead of repeating mistakes).
- **A Voice** — fully local push-to-talk: `faster-whisper` for speech-to-text, `kokoro-onnx` for text-to-speech, zero cloud audio, zero per-minute cost.
- **A Dashboard** — a local HUD (plain Python stdlib server + one HTML page) that visualizes the memory bank as a live graph, shows scheduled-task countdowns, and speaks a status readout on demand.

## Why this is a real portfolio piece, not a toy

Most "build your own AI assistant" content stops at the chat interface. This spec is the result of actually running one daily for real work — content pipelines, business builds, a live product-development calendar — and it documents the failure modes that only show up under real use: a dashboard that silently serves stale data after a source fix because the process needed a restart; wikilinks and tags breaking in ways that took real debugging to catch; permission-allowlisting that has to be built from real usage data, not guessed. Those lessons are written into the spec as explicit gotchas, not smoothed over.

It also documents its own evolution honestly (v1.0 → v1.4, changelog included) — voice commands, cost-discipline rules after hitting real usage limits, and a batch-production workflow (Ideate → Build → Self-check → Parallelise) added once repeated work started following a pattern worth formalizing.

## Who this is for

- **Builders** who want a real, working reference architecture for a persistent agentic assistant — memory design, verification discipline, and cost-routing included, not left as an exercise.
- **Anyone evaluating AI-agent-building ability** — this is what "I can design and ship a real agentic system, including the parts that break in production" looks like end to end, in one document.

## How to use it

Open a Claude Code session in a new project folder, paste everything from "THE PROMPT" onward in `BLUEPRINT.md`, and follow along — it will ask you clarifying questions at each phase (your name for the assistant, your theme, your communication style) rather than assuming.

## Automated checks

A GitHub Actions workflow (`.github/workflows/check-links.yml`) runs on every push and pull request to verify that every markdown link in `BLUEPRINT.md` and `README.md` resolves — internal anchor links actually exist in the document, and external links return a non-error status.

## License

MIT — see [LICENSE](LICENSE).
