# Lyren spec

## 1. Purpose

Lyren is a local engine for a proactive AI companion with a persona. It runs against a local llama-server, keeps the user's tasks and memories in SQLite, can message first, and loads its personality from a persona pack and extra abilities from plugins.

Any persona pack can be loaded; two example packs ship with the engine (§9).

Stack: Python 3.14+, FastAPI, SQLite, llama-server (OpenAI-compatible API).

## 2. Design rules

1. **Code decides what's true, what's allowed and when the AI acts.** The model proposes actions only as structured output that code validates. It decides how the AI feels and how the AI says things, within limits code enforces. This helps maximise the reliability of the AI and reduces the effect of hallucinations from smaller local models.
2. **Grounded.** Everything the engine presents as fact (events, times, tasks, memories) and every message it starts comes from records or a real trigger. A personality pack may create stories or events for the AI itself, but never regarding the user. See pack creation guide.
3. **Store everything, inject only what's relevant.** Every message and record is kept; each prompt gets only the memories and facts that matter for that reply.
4. **Cache-friendly prompt.** Nothing that changes mid-day sits above the history, so llama-server can reuse its cache and reply faster.
5. **Memory items are managed by the AI.** No approval step before saving. Code checks every memory against the records (it must cite real messages, within caps). Every memory keeps its provenance so the user can see and undo it afterwards.
6. **Everything can be edited by hand.** The user can view, edit and undo anything the engine stores: memories, tasks and applied actions.
7. **Every message and memory carries one label that controls when it can be seen.** Before anything is read, the engine works out which labels are visible right now and returns only those rows, in one place, so no feature can forget to check. Plugins bring their own labels and decide when to hide them (for example, a guest mode that hides the owner's memories). The engine never knows what a label means.
8. **Personas change the flavour, never the function.** A persona (and its state, such as mood) changes how the AI acts, never whether or when it acts.

## 3. Core vs plugins

**Core:** chat (send, stream, history); persona packs; the prompt builder; memory (facts, rules, search) with visibility labels; tasks and reminders that fire on time; the Director loop (proactive messaging); task extraction from natural language; the day boundary and nightly job; the API and a web UI; the plugin interface; evals.

**Plugins (tentative, after 1.0):** push notifications, persona moods, sleep and wake-up alarm, external calendar and course sync, activity tracking, email, voice, vision, hardware connections and more.

## 4. Data and memory

- One SQLite file. Schema changes only through numbered migrations, applied in order and recorded in the database.
- Every message and memory row carries one visibility label (rule 7).
- Every memory row carries provenance: source, created time, and the ids of the messages it cites.
- All time comes from one injectable clock, so tests can set it.
- Memory in core is facts and rules (a rule is a standing instruction from the user, e.g. no reminders before 9). A nightly job writes the AI's journal entry for the day, then the AI picks what to keep. Each pick is an ADD / UPDATE / DELETE / NOOP decision against existing memories, so trivia saves nothing. ADD and UPDATE apply at once; DELETE waits for the user's review.
- The user can see, edit, delete and undo every memory.

Done when: migrations run from empty to latest and are tested; a memory that cites no real message is refused.

## 5. Chat and prompt

- Context: the whole day since the day boundary (the hour a new day starts, 04:00 by default), plus the last few messages of the previous day, dated.
- Prompt order: persona and stable memory → history → the facts block (rule 4): a short block of current facts (the time, today's tasks, relevant memories), rebuilt every turn and placed after the history.
- Replies stream to clients.
- Every reply passes a repetition check against the AI's recent replies and a banned-phrase check (§9), with one regenerate step.

Done when: the prompt above the history is byte-identical across turns within a day (tested).

## 6. Extraction

Turns the user's messages into actions.

- Core actions: add, complete, reschedule, drop and snooze a task; remember or forget a fact or rule when asked explicitly. Plugins add their own actions (§8).
- A router call first (is there a command, and of which kind), then one schema-constrained call per kind. Code validates every action. Every applied action is shown to the user with Undo.
- A message with no command never waits on extraction before the AI's reply starts.

Done when: an eval set (about 50 real messages to start) passes at an agreed score, with a wrong action counted worse than a missed one.

## 7. Tasks and the Director

- **Tasks:** title, deadline (exact time, a day, or none), status (open / done / dropped / missed), push-back count (how many times it's been rescheduled), snooze. Repeating tasks (days of the week, optional time) create a copy each matching day; an open copy at the day boundary becomes missed.
- **The Director:** one loop (e.g. every 30 s) that decides whether the AI messages first. Core triggers: a task reaching its time, and overdue follow-ups that get further apart. Core gates: the user messaged in the last few minutes; a minimum gap between the AI's messages. Plugins add triggers and gates (§8).
- **A reminder never depends on the model.** If the model is down or too slow, code sends a fixed pre-written line.
- Every decision (sent, held by a gate, failed) is stored with its reason, so rule 2 can be checked.

Done when: a reminder due at 14:00 is delivered between 14:00:00 and 14:00:30 (tested with a fake clock); with the model down it still goes out as the pre-written line; an exception in one tick never stops the loop.

## 8. Plugin interface (one-way door)

A one-way door is a choice that's hard to change later without rewriting plugins or migrating data, so it's fixed here rather than decided during the build.

A plugin is a Python module with one `register(engine)` function, enabled by name in config. Through it a plugin can:

1. add extraction actions (a name, a schema, a handler);
2. add Director triggers (given the time and state, maybe propose a message with a reason);
3. add gates (given a proposed message, maybe hold it with a reason);
4. add lines to the facts block (tail only, so rule 4 holds);
5. hook the AI's reply before it's stored;
6. add delivery channels (e.g. ntfy, voice);
7. add scheduled jobs (e.g. hourly sync, nightly);
8. own tables through its own numbered migrations, prefixed with its name;
9. bring their own visibility labels and decide when each is hidden (rule 7);
10. publish observations (source, kind, value, time, label) and read the latest ones from any source, so sensors and the features that use them stay separate plugins. Raw sensor data (camera frames, window titles) is never stored, only observations;
11. add API routes and a UI page.

No plugin framework until plain functions hurt.

Done when: a test plugin uses every hook, and the ntfy plugin is built without changing a core file.

## 9. Persona packs

The engine owns the machinery; the pack owns the taste.

**A pack (v1) is three files:**
- `persona.md`: a short description of the persona, written as rules for how it behaves ("when the user misses a deadline, …");
- `examples.toml`: many example exchanges, a few rotated into each prompt;
- `evals.toml`: cases the pack's voice is checked against.

A pack creation guide (`docs/packs.md`) explains what a pack controls, including stories about the persona itself (rule 2) and where lore or a persona's daily life would go.

**The engine provides:**
- grounding: the AI states facts about the user only from the facts block; code does all time maths;
- the repetition check and a generic banned-phrase list a pack can extend;
- sampler profiles per call kind (chat loose, extraction strict);
- example rotation;
- the eval runner, and a command that prints the exact assembled prompt for a test case;
- every piece of text the engine injects into the prompt is a template a pack can override (one-way door), so engine wording doesn't leak into the persona's voice.

The engine ships two example packs with clearly different personalities, so the templates and examples are exercised for real. Only what both need is generalised; anything one pack needs stays in that pack or a plugin.

## 10. API and UI

The API is the contract; every UI is a client of it.

- REST plus one server-sent-events stream for live updates. FastAPI's generated OpenAPI docs are the API reference.
- Core endpoints: send a message and page through history; the event stream; tasks (create, edit, complete, drop); memories (list with provenance, edit, delete, undo); the Director's decision log; health.
- Until the web UI exists, the clients are a terminal chat, the `/docs` page and the tests.
- The web UI uses an ASCII-art "swarm" design as a client of this API: plain HTML/CSS/JS in small modules. Pages: chat, tasks, memory review, decision log. Settings stay in the config file.
- Security: only localhost and the Tailscale range may connect; the page must be reached by an allowed host name (stops DNS rebinding); every request that changes something carries a custom header another site can't add.

## 11. Milestones

Each milestone is a set of GitHub issues. Each issue is one branch and one PR, merged with CI green.

| | Milestone | Contents |
|---|---|---|
| M0 | Skeleton | Repo, pyproject, ruff, mypy, pytest, GitHub Actions, README, `docs/adr/` |
| M1 | Model client | llama-server client (stream, JSON, text), sampler profiles, a fake server for tests |
| M2 | Data | SQLite, numbered migrations, visibility labels and provenance, the injectable clock |
| M3 | Chat | Send and stream, context window and day boundary, terminal chat |
| M4 | Persona and prompt | Pack loading, prompt builder, facts block from templates, prompt dump, two example packs, the pack creation guide |
| M5 | Plugin interface | The 11 hooks and a test plugin |
| M6 | Evals and extraction | Eval runner, extraction eval set, router and per-kind calls, Undo |
| M7 | Director, memory, UI | On-time tasks, overdue follow-ups, pre-written fallback lines, decision log, nightly journal and picks, repetition and banned-phrase checks, the web UI |
| M8 | ntfy plugin | Pushes to the phone, built without touching core. **This is 1.0** |

After 1.0: plugins in the order they're needed, a Docker image, a TypeScript UI with types generated from the OpenAPI schema.
