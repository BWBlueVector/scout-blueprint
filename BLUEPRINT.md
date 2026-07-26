# THE SCOUT BLUEPRINT
### Build a local, voice-enabled AI "mission control" on Claude Code — $0/month beyond your Claude subscription

> **How to use this document:** Paste everything below the line into a Claude Code
> session and follow along. It builds a persistent AI assistant with four parts:
> a **Brain** (identity + rules that load every session), a **Memory bank**
> (linked markdown the assistant reads and writes), a **Voice** (talk to it out
> loud, 100% local audio), and a **Mission Control dashboard** (live HUD with a
> spoken status readout). Built and battle-tested July 2026 on Windows 11 +
> Claude Code (Max plan). Nothing here requires paid APIs — local models handle
> all audio, and the brain rides your existing Claude subscription.
>
> Shared as a reference by Braxton Williams (assistant: "Scout"). Contains
> architecture only — no personal data. Make it yours.

---

## Contents

- [Phase 0 — Choose Your Persona & Theme](#phase-0--choose-your-persona--theme)
- [Phase 1 — The Brain (CLAUDE.md operating core)](#phase-1--the-brain-claudemd-operating-core)
- [Phase 2 — The Memory Bank](#phase-2--the-memory-bank)
- [Phase 3 — The Brain View (Obsidian, ~10 minutes)](#phase-3--the-brain-view-obsidian-10-minutes)
- [Phase 4 — The Voice (local push-to-talk, ~one session)](#phase-4--the-voice-local-push-to-talk-one-session)
- [Phase 5 — Mission Control (the dashboard)](#phase-5--mission-control-the-dashboard)
- [Operating Principles](#operating-principles-bake-these-in-they-matter-more-than-the-tech)
- [Phase 6 — Zero-Token Voice Commands (built in v1.1)](#phase-6--zero-token-voice-commands-built-in-v11)
- [Cost Discipline](#cost-discipline-learned-the-hard-way--day-7-plan-limit-hit)
- [The Suite Workflow](#the-suite-workflow-batch-production-added-v14)
- [Extension Ideas](#extension-ideas-the-build-off-of-this-list)

---

## THE PROMPT (paste from here down into Claude Code)

I want to build a persistent personal AI assistant system on Claude Code — my
own local "Jarvis." Call the assistant **[ASSISTANT NAME]** (help me pick a
name if I don't have one; I'm **[YOUR NAME]**). Work through the phases below
in order, asking me 1–2 clarifying questions before each phase. Everything
must run locally and cost $0/month beyond my existing Claude subscription —
tell me before anything would cost money.

### PHASE 0 — Choose Your Persona & Theme

Before building anything, pick two things, because they ripple through every
later phase and are much cheaper to set once than to rethread afterward:

1. **The assistant's name and personality** — feeds Phase 1's identity
   section directly.
2. **A visual/verbal theme for the whole system** — not just a color choice.
   Mine is rockets/mission-control because of my aerospace background; it
   could just as easily be soccer/FIFA World Cup, a garden, a lighthouse,
   whatever actually means something to you. One theme, applied consistently,
   beats a different metaphor per phase. Once picked, it touches:
   - **Vocabulary** used throughout CLAUDE.md and the assistant's own replies
     (mine: "mission," "operations," "T-minus." A World Cup theme might use
     "match day," "kickoff," "the pitch," "final whistle.")
   - **Obsidian graph styling** (Phase 3) — node colors, background, the CSS
     snippet's overall mood (mine: near-black indigo sky, glowing nodes —
     "space jellyfish." A pitch theme might be grass-green with white node
     "balls.")
   - **Mission Control dashboard** (Phase 5) — the whole visual language:
     countdown labels, section headers, status-light wording, even the shape
     of the force-directed graph's central metaphor.
   - **The spoken status readout** (Phase 5) — the actual sentence structure
     of what gets read aloud ("Mission day N... all systems green" vs. "Matchday
     N... squad's ready, no injuries").
   Write the theme down as a short style note in CLAUDE.md itself once chosen
   (2-3 lines: the metaphor, the 4-6 vocabulary swaps, done) so it's easy to
   apply consistently in later sessions without re-deriving it.

### PHASE 1 — The Brain (CLAUDE.md operating core)

Create a `CLAUDE.md` in my project folder. Claude Code auto-loads this file at
the start of EVERY session in that folder, so it's the assistant's identity
from message one — no recall needed. Structure it with these sections:

1. **Identity & tone** — the assistant's name and personality, plus how I
   communicate (interview me briefly: do I dictate? want clarifying questions?
   direct answers or context-heavy?).
2. **Prime Directives** — 3–5 rules in MY OWN words for what the assistant
   protects (my time, my money, my approval requirements). Draft them, then
   have me rewrite them so they sound like me.
3. **Standing guardrails** — non-negotiables. Mine should include: never
   spend money / create accounts / contact third parties without my explicit
   approval; approval boundaries are stated once and apply by default.
4. **Memory protocol** — how the assistant uses the memory bank (Phase 2).
5. **Environment notes** — machine-specific gotchas, added as discovered.

### PHASE 2 — The Memory Bank

Claude Code has a persistent memory directory (it will know its own path).
Set up this convention and record it in CLAUDE.md:

- **Single-fact files** (anything that isn't an ongoing project — tone
  notes, one-off lessons, background facts) get one markdown file each, with
  YAML frontmatter: `name` (kebab-case slug matching the filename), a
  one-line `description`, and `metadata.type` — one of `user`, `feedback`,
  `project`, `reference`, or `lesson`.
- **Ongoing projects** get their own folder instead of a single file, once
  they have enough going on to need it: `projects/<Human-Readable Name>/`
  containing four files —
  `project_<name>_readme.md` (stable overview: what/why/who/links/how the
  assistant should help), `project_<name>_progress.md` (dated diary — oldest
  entries at top, like a real log), `project_<name>_status.md` (current
  snapshot, overwritten in place — not a log), and
  `project_<name>_decisions.md` (what was decided, why, when to revisit).
  **Filenames must be globally unique across the whole vault, snake_case,
  and match the same convention as every other memory file** — the folder is
  only for human browsing; wikilinks and search resolve against the
  filename, not the folder path. Getting this wrong (generic filenames like
  `readme.md` repeated across folders) breaks link resolution silently —
  learned this the hard way, keep filenames unique from day one.
- Files link to each other with `[[wiki-links]]` — always target the actual
  filename, never the frontmatter `name:` field (they can differ in casing
  convention; the filename is what actually resolves). This creates the
  knowledge graph. Link liberally.
- Add `tags:` (top-level frontmatter key, not nested under `metadata:` —
  only top-level `tags`/`aliases` are recognized by Obsidian's tag pane and
  link resolution) for cross-project browsing: a `project` type tag plus a
  shared business-line/theme tag, applied to all four files of a project so
  they cluster together regardless of folder. Add `aliases:` on each
  project's `readme` file so `[[Project Display Name]]` resolves without
  typing the full filename. **Note:** in one real build, background memory
  normalization kept silently re-nesting `tags:`/`aliases:` under `metadata:`
  until they stopped working — if you hit the same thing, move tags into an
  inline `Tags: #project #tag` line in the document body instead, which
  isn't touched by that normalization.
- A `MEMORY.md` index with one pointer line per file/project (it auto-loads
  each session).
- **Lessons learned** (`lesson_*.md`) are the special sauce: generalizable
  patterns about how I work and what the assistant should do differently.
  These get actively applied every session, not just archived.
- **A cross-project "playbook" project** — one project whose whole job is
  capturing generalizable technical lessons and reusable build-process
  playbooks pulled out of *other* projects, so a future similar build doesn't
  repeat mistakes or skip steps (e.g., a build playbook that explicitly
  checklists "add Privacy Policy / Terms of Service" because a past project
  shipped without them until it was flagged late). This is the difference
  between one project learning from itself in isolation and the whole system
  compounding.
- Create two consolidation routines as Claude Code scheduled tasks: a
  **weekly memory review** (cron, e.g. Sunday morning: dedupe, prune, propose
  new lessons) and an on-demand **"scrub"** (manual trigger: same-day review).

### PHASE 3 — The Brain View (Obsidian, ~10 minutes)

Obsidian (free) visualizes the memory bank as a living graph:

- Install Obsidian, open the memory directory as a vault (register it in
  `%APPDATA%\obsidian\obsidian.json`, or just "Open folder as vault").
- Seed `.obsidian/graph.json` with color groups by filename prefix (e.g.
  MEMORY.md gold, `lesson_` cyan, `project_` blue, `feedback_` violet) and
  set `hideUnresolved: true` (prevents accidental empty-note creation, since
  frontmatter-slug links don't match underscore filenames).
- Optional: a CSS snippet in `.obsidian/snippets/` for a custom look — mine
  is "space jellyfish": near-black indigo sky, glowing nodes. Theme it to
  something personal.

### PHASE 4 — The Voice (local push-to-talk, ~one session)

A push-to-talk loop: mic → local speech-to-text → Claude Code → local
text-to-speech. No cloud audio, no per-minute fees.

- **Prereq:** real Python from python.org (on Windows beware the Store stub
  aliases), a mic, ~3 GB disk for models.
- Create a venv OUTSIDE any cloud-synced folder. Install: `faster-whisper`
  (ears), `kokoro-onnx` (mouth — also download its ~340 MB model files from
  the kokoro-onnx GitHub releases), `sounddevice`, `numpy`.
- The loop script: record between two Enter presses → transcribe with
  faster-whisper ("small" model, int8, CPU) → send text to the Claude Code
  CLI headlessly:
  `claude -p "<text>" --output-format text --append-system-prompt "<voice-mode instructions: short conversational plain-prose replies>"`
  with `--continue` after the first turn (one conversation), stdin devnull,
  and **cwd = the project folder** — that's what makes it answer AS the
  assistant, with CLAUDE.md and memory loaded → speak the reply with Kokoro.
- **Gotchas we hit so you don't:** (1) the CLI needs its own one-time
  `/login` (subscription OAuth — do NOT set an API key, that's separate
  billing); (2) if Claude desktop is a Microsoft Store install, the engine
  lives under `%LOCALAPPDATA%\Packages\Claude_*\LocalCache\Roaming\Claude\claude-code\`
  from normal shells — glob both locations; (3) audition TTS voices by
  generating the same greeting in several and picking by ear; (4) verify the
  audio chain with a loopback test (TTS a phrase, transcribe it back) before
  ever touching the mic.

### PHASE 5 — Mission Control (the dashboard)

A local HUD: stdlib-Python HTTP server (no extra packages) + one HTML page.

- **Server** reads the memory directory live: parses frontmatter +
  `[[links]]` into a nodes/edges graph, scheduled tasks into operations with
  next-fire times, and serves it as JSON. Endpoints trigger local actions via
  `os.startfile`: launch the voice app, open the vault in Obsidian
  (`obsidian://` URIs), open a specific memory file.
- **Page**: canvas force-directed graph as the centerpiece (inverse-square
  repulsion with UNIT direction vectors — unnormalized repulsion sends your
  nodes to deep space, ask me how I know), panels for memory stats, live
  T-minus countdowns to scheduled reviews, system status lights, a lessons
  ticker, search + type-filter chips, local clock + "T+" mission-elapsed
  clock.
- **Spoken readout:** run the server with the voice venv's Python so it can
  import Kokoro — on launch (and on a button) it SPEAKS a status summary:
  "Mission day N. X memories on station. Next operation: weekly review,
  T minus 4 days. All systems green."
- One `.bat` launcher (server minimized + open browser) + a desktop shortcut.
  Theme the whole thing to the owner — mine is launch-console styling because
  of my rocket background (rockets roll along crawler tracks toward a launch
  pad as each scheduled task's countdown progresses).
- **COMMS channel (v1.2):** the voice conversation can live IN the dashboard
  instead of a separate window. Browser captures the mic (`getUserMedia`
  works on localhost) and does energy-based voice-activity detection:
  calibrate to room noise for ~1s, start a turn when energy exceeds the
  floor, end it after ~1.2s of silence — no push-to-talk, no "over"
  protocol. POST the turn as 16 kHz PCM; the server runs the same
  whisper → local-intents → Claude → Kokoro pipeline and returns transcript
  + reply + reply audio (base64 WAV) for an in-HUD conversation log.
  Mute the detector while the reply audio plays so it never hears itself.

### OPERATING PRINCIPLES (bake these in, they matter more than the tech)

1. **Permissions stay on.** Viral "agentic OS" posts run permission-bypass.
   Don't. Allowlist safe read-only commands; keep risky tools on manual
   approval. To build the allowlist without guessing: scan your own session
   transcripts (`~/.claude/projects/<project>/*.jsonl`) for the commands/MCP
   tools you keep re-approving, rank by frequency, and only allowlist the
   ones that are genuinely read-only — verify by inspecting actual past
   invocations, not by the command name alone (e.g. `curl -s` looks
   read-only but past calls turned out to be mostly `-X POST` webhooks).
   Never allowlist anything that grants arbitrary code execution (raw
   interpreters/shells) or an all-or-nothing tool that can both read and
   mutate with no way to separate the two (e.g. a browser-clicking tool) —
   those stay on manual, full stop, even if they're your biggest source of
   prompts.
2. **Memory compounds.** End big sessions by writing what was learned. The
   assistant should surface relevant lessons BEFORE being asked.
3. **The assistant never acts externally** (money, accounts, outreach)
   without explicit approval.
4. **Verify, don't trust.** Test every chain end-to-end before declaring it
   done (loopback tests, API checks, screenshots). This means more than
   re-checking the file you just edited — ask what ELSE reads the same data
   (a dashboard, a long-running local process, an external tool) and check
   those too, by actually running/observing them, not by reading their code
   and assuming. A source-code fix doesn't reach an already-running process
   until it's restarted — confirmed the hard way when a dashboard kept
   serving stale data after its source was fixed, because the old process
   was still running. Keep a running "what depends on what" note as you
   discover dependencies, so the next session doesn't rediscover them from
   scratch.

### PHASE 6 — Zero-Token Voice Commands (built in v1.1)

Add a local intent layer to the voice loop: regex-match the transcript
BEFORE calling Claude. "Play X" → opens a YouTube search; "make a note: X"
→ appends to a timestamped notes file; "open [dashboard/brain/folder]" →
`os.startfile`; time/date answered locally; "give me the readout" → pings
the dashboard's briefing endpoint. Instant responses, zero tokens. Anything
that doesn't match falls through to Claude as before. Also set the voice
loop's Claude calls to the cheapest model (`--model haiku`) — spoken Q&A
rarely needs the big model, and it makes replies faster too.

### COST DISCIPLINE (learned the hard way — day 7, plan limit hit)

- Route bulk/low-judgment work (research sweeps, transcript reviews, file
  crawls) to subagents on the cheapest model; save the big model for
  judgment and synthesis. Write this into CLAUDE.md as a standing rule.
- Prefer zero-token paths (local intents, scripts, cached data) before any
  model call.

### THE SUITE WORKFLOW (batch production, added v1.4)

For any "give me N of something" request (product listings, video scripts,
a batch of posts), run four stages instead of one-at-a-time back-and-forth:

1. **Ideate** — generate ~1.5x the requested count, pre-filtered against a
   **decision profile**: a memory file distilling how the owner actually
   decides (hard constraints, strong preferences, taste, decision mechanics),
   drafted from their recorded decisions rather than an interview, corrected
   by them once, kept current. Present the suite as ONE batch review — each
   candidate with its tradeoff and cost line — so they pick 10 from 15, not
   approve one at a time.
2. **Build** — the chosen items get built end-to-end to ready-to-ship
   against the target platform's checklist (image specs, file limits,
   licensing pages — keep the checklist in that project's memory).
3. **Self-check** — written critique per item, scored with an objective
   proxy, weak items regenerated by changing one identified variable.
4. **Parallelise** — each item's build+check runs in its own concurrent
   subagent, **for suite/batch work only**: parallelism buys wall-clock
   speed, not tokens (N parallel agents cost the same as N sequential).
   The main session is the orchestrator: it does the cross-item QA (dupes,
   inconsistent branding) that per-item agents can't see, and it reviews
   **raw artifacts, never agent self-reports** — an agent will happily
   report success on fabricated output. Write the orchestrator role as
   "the main session model," never a specific model name — models get
   retired; the process is text on disk and survives them.

### EXTENSION IDEAS (the build-off-of-this list)

- Wake word ("Hey [NAME]") instead of push-to-talk
- Auto-launch Mission Control at OS login (startup folder)
- Email triage doorway (read-only; sending always needs explicit approval)
- Dashboard panels: per-project status cards, content-pipeline trackers
- Scheduled deep-work agents (research runs, trend scans) reporting into
  memory, on the cheapest model
- A second machine / phone doorway

---
*Blueprint v1.4 — 2026-07-12 (v1.3: 2026-07-09, v1.2/v1.1: 2026-07-08,
v1.0: 2026-07-07). Original build: "Scout" (Braxton Williams), built in
~one day across Claude Code sessions; v1.1 added zero-token voice commands
and cost discipline; v1.2 added the Phase 0 persona/theme step, the
project-folder memory convention (unique filenames, tags/aliases, a
cross-project playbook project), and a transcript-driven method for
building the permission allowlist; v1.3 moved the voice conversation into
the dashboard COMMS channel with hands-free voice-activity detection; v1.4
added the suite workflow (Ideate/Build/Self-check/Parallelise with a
decision-profile pre-filter). This document is the living spec: extend it
as the system grows.*
