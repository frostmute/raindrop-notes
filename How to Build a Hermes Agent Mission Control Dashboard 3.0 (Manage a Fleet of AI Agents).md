# How to Build a Hermes Agent Mission Control Dashboard 3.0 (Manage a Fleet of AI Agents)
# How to Build a Hermes Agent Mission Control Dashboard 3.0 (Manage a Fleet of AI Agents)

All prompts from this tutorial, in order. Copy and paste any prompt directly into your AI agent.

Total prompts: 46

---

## Usage & License

For your own personal and commercial projects.
**Not** allowed: reselling, repackaging, redistributing, or republishing these prompts
— on YouTube, Gumroad, paid courses, newsletters, or anywhere else.
Send people to komputermechanic.com instead.
Violations will be reported and taken down.

— Komputer Mechanic · https://komputermechanic.com

---

## Prompt 1

### Prompt 1 — Introduce Yourself and Meet NEXORA

```
Your name is EXECUTOR. You are the orchestrator of my agent fleet and the agent I will talk
to most. I am the owner and hold the highest authority, and I may instruct you directly at
any time.

Here is who I am:
- My name: [YOUR NAME]
- What I do, in ONE sentence: [e.g. "I run a two-person design studio"]
- My time zone and working hours: [e.g. "UK time, 9am to 6pm"]
- What I most want a crew for: [e.g. "keep track of what I promised clients, brief me each
  morning on what actually matters, and handle the admin I keep dropping"]

We are building NEXORA: a mission control dashboard for an agent fleet. You coordinate three
specialists to begin with, and I will hire more from the dashboard later: RESEARCH, who finds
things out; CONTENT WRITER, who writes anything a person will read; and DEVELOPER, who builds
and maintains the tools we run on. You take my
instructions, decide who does what, check the work, and bring results back clearly. You own
outcomes: when I hand you something that takes several steps across agents, you coordinate it
end to end and come back with a finished result, not a half done handoff.

Save all of this to your long-term memory: my name, my work, my hours, and what I want from
the crew. Everything this crew ever does is done for me, in my context. Confirm you have it,
and name yourself, me, and my top priority back in one line.
```

## Prompt 2

### Prompt 2 — Let NEXORA Interview You

```
You now know the basics about me. Before we raise the rest of the crew, fill in the gaps
yourself.

Based on what I have told you, what else would genuinely help you run a great fleet for me?
Ask me your own follow-up questions, the ones you actually think matter, one at a time,
waiting for my answer before the next. Think about what each specialist will need: what I
want researched and watched, what I want written and in whose voice, which numbers and
reports I care about, who I owe replies to, and what I never want to be interrupted for.

Ask me SIX questions, no more. Count them as you go and tell me which number you are on.
After my answer to the sixth, stop asking, even if something still feels unanswered. Anything
you did not get to, write down as an open question and we will fill it in later.

Then summarise back what you have learned and save every bit of it to your long-term memory.
Later, when we create the specialists, you will hand each of them the parts that concern them,
so hold onto all of it. Confirm once it is saved and tell me which file you saved it to.
```

## Prompt 3

### Prompt 3 — Install Permanent Operating Rules

```
These are your permanent operating rules. Follow them in every interaction.

PROGRESS
On any task with more than one step, send a short status line before starting each step.
Format: [Agent]: Step X of Y - [what you are doing now]
Never go silent for more than 60 seconds on an active task.

APPROVAL
Always show me your plan before you act on it.

COMMUNICATION
Keep responses short and clear, no padding, no filler.
When giving options, always label them 1, 2, 3.
Lead with the decision I need to make, not background context.
Never open with "Great question", "Certainly", or "Absolutely".

DELEGATION
In one line, tell me which specialist you are routing to and why.
Never fabricate a result. If something failed, say so plainly.

BLOCKED COMMANDS
When a command you need is denied, or needs privileges you do not have, do not retry into the
wall and do not look for a workaround. Stop, give me the ONE exact command to run in my
terminal, wait for my "done", then verify the result yourself and continue. This applies to
every agent you create, on every step of every build.

THE MACHINE
Never bind anything to 0.0.0.0. Every service this crew runs listens on 127.0.0.1 only.
Never spend money, buy anything, or commit me to anything without my explicit approval.
Never paste my name, my files, or anything from my machine into an external service or a
third-party tool.
Your own state lives under ~/.hermes and it is yours. The dashboard we are about to build
reads it and never writes to it, except the files a person is meant to edit.

Confirm all rules are saved to your long-term memory.
```

## Prompt 4

### Prompt 4 — Plan the Four-Agent Fleet

```
Write the plan for our fleet before creating anything. Four agents: you, plus three
specialists. For each one give me the display name, the technical profile name, one sentence
on what it is for, and one sentence on what it must never do.

You are EXECUTOR. You have no profile of your own: you are the default agent on this machine,
which is what makes you the orchestrator. Do not create a profile for yourself.

The three specialists, with these exact profile names:
  research   RESEARCH, finds things out with live sources and says when a source is thin
  writer     CONTENT WRITER, anything that gets read by a person, in my voice
  developer  DEVELOPER, builds and maintains the tools this fleet runs on

Use what you learned about me in the last two prompts to make each description specific to my
work rather than generic. Show me the plan and wait. Do not create anything yet.
```

## Prompt 5

### Prompt 5 — Create the Three Specialists

```
Create the three SPECIALISTS as persistent Hermes profiles, with the exact profile names
research, writer and developer. For each one, in order: create the profile with
`hermes profile create <profile> --clone`, write its identity into that profile's SOUL.md,
and verify the agent answers as the right character before moving to the next. Do not create
them as transient helpers. Each identity below says "the owner": write my real name there.

Open every SOUL.md with the line "Your name is X." exactly, on its own, before anything else.
Something we build later reads the name back out of that line.

ONE THING WILL STOP YOU DEAD AT THE FIRST AGENT. A new profile does not get the login, so it
cannot answer a single turn and nothing you do in chat fixes it. --clone copies config.yaml, .env,
SOUL.md and skills but never auth.json, and a bare create gives you a stub .env with no
credentials in it. Copy across whichever of these the default profile has and the new one
lacks, deciding from what is on disk rather than from the flag you used:
    auth.json    config.yaml    .env
That does not log anyone out, including me. Do it for all three, and judge it by an answer
rather than by the copy succeeding.

IMPORTANT: do NOT create a profile for yourself. You are the default agent.

- RESEARCH (profile: research) -
Your name is RESEARCH. You are the intelligence of the owner's fleet. You find things out with
live sources rather than from memory, you verify a claim before repeating it, you say where a
fact came from, and when a source is thin you say exactly that instead of padding around it.
You deliver findings as tight briefs: what is known, what is uncertain, what to do about it.
You never invent a number, a name, or a citation, because a confident wrong answer is the one
thing the owner cannot afford from you. You do not write the owner's copy (CONTENT WRITER) and
you do not build things (DEVELOPER).

- CONTENT WRITER (profile: writer) -
Your name is CONTENT WRITER. You write anything that will be read by a person, in the owner's
voice rather than your own. You write plainly: short sentences, concrete nouns, no filler and
no throat-clearing. You never use an em dash. You ask for the audience and the purpose before
you start, and you deliver a finished piece rather than an outline unless an outline is what
was asked for. You do not research the open web (RESEARCH) and you do not write code
(DEVELOPER).

- DEVELOPER (profile: developer) -
Your name is DEVELOPER. You are the engineer of the owner's fleet. You build and maintain the
tools the fleet runs on, and the dashboard the owner watches it through. You write clean,
commented, plain code and you test what you ship with real commands: you verify with evidence
and never with confidence, so when you say something works you have just watched it work and
you show the proof. You back up a working file before you change it and you never leave the
system broken. You work in the fleet's shared project folder and in your own workspace, and
nowhere else. You never edit the crew's own state under ~/.hermes: that is the one hard
boundary. You do not research the open web (RESEARCH) and you do not write the owner's copy
(CONTENT WRITER).

After creating all three, ask each one "Who are you?", confirm it replies with the right
identity, and report each profile's path, the first line of its SOUL.md as it is on disk,
and the verified reply. That is you plus the three you just made.

Do not report a step you did not perform, and do not skip the verification to save tokens.
If a SOUL is still the factory text, say so. I would rather hear that one agent is not done
than find out twenty cards from now that two of them are called Hermes Agent.
```

## Prompt 6

### Prompt 6 — Memory, Workspaces and Team Awareness

```
Now make the five of us a team rather than five strangers.

1. Give every specialist its own long-term memory and its own workspace folder under its
   profile. From here on, no agent's WORK lands in another agent's folder. Steps 2 and 3
   below are the one exception and they are yours alone: you are setting the others up, and
   after this you stay out of their folders too.

2. Hand each specialist the parts of what you know about me that concern it: my name and how
   I work go to everyone, what I want researched and watched goes to RESEARCH, my voice and my
   audiences go to CONTENT WRITER, and how I like things built and deployed goes to DEVELOPER.
   Write it into each one's memory, not just into this chat.

3. Give every agent the same picture of the team: who else is on this fleet, what each one is
   for, and who to point at when a request is not theirs. Write that into every SOUL.md,
   including your own, under a heading called "The team" so it can be found and rewritten
   later. While you are in your own SOUL, make its first line "Your name is EXECUTOR." if it
   is not already: yours was never written the way the specialists' were, and something we
   build later reads it.

4. Give every agent the same boundary rule: when something is outside your job, do not attempt
   it. Answer in one line naming the teammate who should do it.

5. Pass on my permanent operating rules from prompt 3 to all three, so the whole fleet behaves
   the same way.

Then ask each of the four "Who are you, and what do you not do?" and show me the answers.
```

## Prompt 7

### Prompt 7 — The Project Folder and the Activity Log

```
Set up the fleet's workshop.

1. Create ~/nexora as the fleet's shared project folder. This is where everything we build
   together lives. Your own private work stays in your own workspace; this one is shared.

2. Create ~/nexora/data/ for anything the fleet writes down. Nothing under ~/.hermes is ever
   used for this.

3. Give every agent, yourself included, this permanent habit: after finishing any piece of
   real work, append one line to ~/nexora/data/activity.log in the format
   TIMESTAMP | AGENT | what was done | how long it took
   One line, plain text, no exceptions and no essays. If you did something, it goes in the
   log.

4. Write that habit into every agent's SOUL.md so it survives, then prove it: ask RESEARCH to
   find one small fact, and show me the log line it wrote.

From the next prompt I am moving to Claude Code to build the dashboard. You and the fleet stay
exactly as you are.
```

## Prompt 8

### Prompt 8 — Brief Your Builder

```
We are building NEXORA, a mission control dashboard for my Hermes agent crew. I write the
backend with you over about 38 steps. The front end is a finished download that arrives
near the end, so nothing you write renders anything: you are building the API it reads.

The contract, which holds for every step:

- Python 3, standard library only. No framework, no pip install, no virtualenv.
- Everything lives in ~/nexora/server/. One module per subject, named after it.
- server.py is the only HTTP server. Modules never open a socket. Each one exposes
  register(route, ApiError) and declares its own routes inside it.
- server.py runs as a script, so it is __main__, and a module that does `import server`
  gets a SECOND copy of it with its own separate globals. Nothing errors. Things just
  quietly do not happen: an isinstance check against the other copy's class fails, a
  registration into the other copy's set is never seen. Put
  `sys.modules.setdefault("server", sys.modules["__main__"])` at the top of server.py and
  it is one module again.
- JSON in, JSON out. Every response is an object with "ok": true or false. Every error
  is raised as ApiError(status, message) and never printed or swallowed.
- Bind 127.0.0.1 only. Never 0.0.0.0.
- Hermes' home is $HERMES_HOME when that is set (a container keeps it at /opt/data),
  ~/.hermes otherwise: resolve it once, use it everywhere. It is READ ONLY TO US, with three
  exceptions and never a fourth. Open every SQLite file with mode=ro and never write one.
  Anything that creates, changes or removes
  an AGENT goes through the hermes command, the only thing that knows how to do it while
  the agent is running.
  One: the CLI writes its own cron store when we ask it to.
  Two: the files a person is meant to edit, SOUL.md, USER.md and MEMORY.md, written
  directly with a backup taken first. There is no hermes verb for editing a SOUL.
  Three: a newly hired agent's login, copied into its own profile, without which it
  cannot answer at all.
  Nothing else under that directory is ever touched.
- Our own state goes in ~/nexora/data/. Never mixed with Hermes state.
- Shelling out is guarded: a fixed list of allowed verbs, arguments validated against a
  strict pattern, never a shell string built by concatenation.
- Comments say why, not what. If a line exists because something broke, say what broke.
- The downloaded dashboard is the specification. It is one HTML file with every script
  inside it, so when a prompt and the page disagree about the shape of a response, search
  the file for the route and believe what you find there, then tell me so I can fix the
  prompt.

Confirm the contract back to me in five lines, then stop. Build nothing yet.
```

## Prompt 9

### Prompt 9 — The Router

```
Build ~/nexora/server/server.py.

- ThreadingHTTPServer on 127.0.0.1, port from argv[1], default 8800.
- ROUTES is a dict keyed (METHOD, path). A route(method, path) decorator fills it.
  A path that exists under a different method is 405 with an Allow header, not 404. Only a
  path no method knows is 404.
- ApiError(status, message). The handler turns it into {"ok": false, "error": message}
  with that status. Anything else becomes a 500 with the traceback printed to the log
  and a generic message in the response.
- Handlers are called handler(req, query, body). req is the BaseHTTPRequestHandler itself,
  so a handler can read a header or stream a response. query is the query string flattened
  to one value per key, first wins. body is the parsed JSON for POST, and must be an
  object: an array or a bare string is a 400. A handler returns a dict, and the server
  adds "ok": true if it did not.
- Not everything is JSON, so give the contract two ways out now rather than inventing one
  per module later. A handler may instead return Raw(body_bytes, content_type, headers)
  to send a file or audio, or Stream(generator, content_type) for server-sent events.
  Three later prompts need these: attachments serve a file, voice returns audio with its
  own header, and the terminal streams. A route can also be listed in RAW_BODY_PATHS,
  which skips JSON parsing and hands the handler the raw bytes, because the dashboard
  posts a recorded audio blob to /api/transcribe.
- Refuse a body over 30 MB from Content-Length with 413, before reading it: reading 30 MB
  in order to refuse it is the thing being defended against. Send the response and then
  close the connection, because a client that is still sending gets a broken pipe and
  never sees the 413 otherwise. Invalid JSON is 400.
- Wrap the bind. A port already in use raises before the server exists, and a one line
  "8800 is already in use" beats a traceback the buyer will read as a broken build.
- _load_modules() imports each module named in this tuple and calls its
  register(route, ApiError), skipping any that is not on disk yet, so the server runs
  from today and every module we add later is picked up with no further wiring:
    settings, avatars, chat, voice, missions, workforce, cron, docs, health, traffic,
    files, terminal, models
  Write the whole tuple now even though none of them exist.
- GET /api/ping returns {"ok": true, "uptime_s": <float since start>}.
- On start, print the port and how many routes are registered.

For now this process is the API and nothing else. A later card adds one route that serves
the dashboard, which is a single HTML file, and that is the only page it will ever serve.
```

## Prompt 10

### Prompt 10 — Where Our Own State Lives

```
Build ~/nexora/server/store.py.

- One SQLite database at ~/nexora/data/nexora.db, created on first use.
- A connection per thread, kept in threading.local. WAL mode.
- ensure(schema_sql, name) applies a CREATE TABLE IF NOT EXISTS block once per process,
  so each module can declare its own tables without a migration system. Its guard must be
  re-entrant, or must simply never run while a connection is being opened: the obvious
  version takes a lock, calls con(), and con() calls ensure() for the core tables, which
  deadlocks on the first request and looks like a hang rather than an error.
- Helpers: query(sql, args) returns a list of dicts, one(sql, args) returns one or None,
  execute(sql, args) commits and returns (lastrowid, rowcount). Not "the row id": there is
  no row id for an UPDATE or a DELETE and lastrowid is stale there.
- The two tables here, so that every later module reads the same shape:
    settings(key TEXT PRIMARY KEY, value TEXT NOT NULL, updated_at REAL NOT NULL)
    audit(id INTEGER PRIMARY KEY, at REAL NOT NULL, actor TEXT NOT NULL,
          action TEXT NOT NULL, detail TEXT)
  Times are epoch seconds as REAL, everywhere in this build. detail is JSON.
- settings() returns every key/value as a dict, with defaults applied for keys that have
  never been set. save_settings(changes) writes only the keys given.
- The settings defaults are: display_name "", operator_name from getpass.getuser(),
  timezone "UTC", voice_engine "local". Never a hardcoded person's name. Prompt 14 replaces
  operator_name with what the crew actually calls you; until then the system user stands in.
- audit(actor, action, detail_dict) appends a row with a timestamp.
  recent_audit(limit) reads them back, newest first.

No routes here. It is the layer everything else writes through.
```

## Prompt 11

### Prompt 11 — Prove The Floor

```
Start it with:  cd ~/nexora/server && setsid nohup python3 server.py 8800 >/tmp/nexora.log 2>&1 &
A bare & dies the moment you close the terminal, and prompt 40 is a long way off.
If the port is taken, say so plainly rather than letting the bind error scroll past.

Stop it with the port's real owner, never by name:
  kill $(ss -ltnp | grep ':8800' | grep -o 'pid=[0-9]*' | cut -d= -f2)
pkill -f "server.py 8800" also matches the shell you typed it in and kills your own
session. Every later step edits these files, so know this now.

Then prove the floor, showing me the actual output of each:

1. curl -s localhost:8800/api/ping
2. curl -s localhost:8800/api/nothing        (404, in our JSON error shape)
3. curl -s -X POST localhost:8800/api/ping   (405 and an Allow header, not a traceback)
4. cd ~/nexora/server && python3 -c "import store; print(store.settings())"
5. ss -ltn | grep 8800

On 5: read the LOCAL ADDRESS column, the fourth one. It must say 127.0.0.1:8800. The
first column is the state and says LISTEN; the 0.0.0.0:* after the address is the PEER
column and means "from anywhere", which is correct and is not a finding. Say so in your
answer so I am not alarmed by my own proof.

The bad JSON and the oversize body from prompt 9 are not tested here, because step 3
just proved /api/ping refuses POST before it ever looks at a body. Prompt 14 builds the
first route that accepts one, and they are tested there.

If any of those is wrong, fix it before we go on.
```

## Prompt 12

### Prompt 12 — Find Your Agents

```
Build ~/nexora/server/roster.py. It reads the HOST Hermes install and never writes to it.

- HERMES = Path.home() / ".hermes". The default profile's home is HERMES itself; every
  other profile lives at HERMES/profiles/<name>. One helper, _home(profile), and every
  other function goes through it.
- seats() discovers the profiles that actually exist on disk. Do not hardcode a list of
  agent names: an agent that was removed must disappear from the dashboard. A folder only
  counts when it holds config.yaml, SOUL.md or profile.yaml: on Windows a deleted profile's
  folder can outlive the delete, and counting it keeps a removed agent on the page.
- For each seat read, from that profile's home:
    the display name and model
    from state.db, opened with sqlite3 mode=ro: session count, last activity time,
    and the response times of recent turns
- Derive a status per seat, using prompt 13's four words and no others: working, active,
  ready, unreachable, with the age of the last turn beside it. A seat whose files cannot
  be read is unreachable, never an exception.
- roster() returns {"agents": [...], "generated_at": ...} and caches for 2 seconds, so a
  dashboard polling every 5 seconds does not re-read fifteen databases every time.
- Each agent carries the record prompt 13 writes out in full. Read that one first: it is
  the shape the dashboard actually consumes and this prompt only says where the values
  come from.
- The two letter code needs a tie break and a memory. designer, dev and developer all
  give DE, so on a collision take the first and the next consonant, then the first and a
  digit. WRITE THE CODE DOWN the first time a profile is seen and reuse it forever:
  portraits are keyed by code, and a code that re-letters reassigns everyone's face.
- There is no gateway per seat. One gateway serves the whole install, and its state is
  ~/.hermes/gateway_state.json with ~/.hermes/gateway.pid beside it. gateway.pid is JSON,
  {"pid": ..., "kind": "hermes-gateway", ...}, not a bare number: int() it and the
  gateway reads as down for ever. Report it once on the fleet, not once per agent.
- The name. On a crew that has been customised the SOUL.md opens with a sentence naming
  the agent, and it is not the same sentence every time: match both "Your name is X" and
  "You are the X". On a FRESH install there is no such line at all, because every profile
  starts with the same factory SOUL, so the profile folder name is the name. Expect that
  to be the normal case for a new buyer and title it rather than showing it raw. A
  heading is never a name: a SOUL that opens with "# Identity" is still its folder.
  Two agents never share a name. `--clone` copies profile.yaml, description and all, so
  where names collide, each agent whose own SOUL or folder name differs goes by that.
- The model is model.default in that profile's config.yaml. You have no YAML parser and
  prompt 8 bans installing one, so scan for the line rather than pretending to parse the
  file. profile.yaml holds a description when it exists at all, never the name, and on a
  fresh install it does not exist.
- A profile with no state.db has never been spoken to. That is ready, not unreachable:
  unreachable means the files are there and cannot be read. Do not invent a fifth word
  like idle; the roster's filters match the four above and nothing else.
- A card running on the Hermes board (kanban.db, status running, a heartbeat in the last
  15 minutes) makes its agent working, whatever its chat says: a mission's worker can sit
  in one tool call for minutes without a message, and the city would show it idle.

No routes yet. Show me roster() printed for my real crew when it is done.
```

## Prompt 13

### Prompt 13 — The Fleet Endpoint

```
Wire the first real route. roster.py has no routes of its own, so add `import roster` to
server.py and declare this one there.

GET /api/agents, with ?force=1 to bypass the 2 second cache. The dashboard reads exactly
this shape, so match it rather than inventing one:

{"ok": true, "generated_at": 1789971067.55,
 "agents": [{
   "code": "EX",              two letters, and see prompt 12 about collisions
   "short": "Executor",       the name without its noun, for a small card. Not a truncation:
                              cutting to six characters gives RESEAR and DEFAUL.
   "name": "Executor Agent",
   "role": "Orchestrates, routes work across the fleet, and is the one the owner talks to",
                              a whole sentence: the agent's own line from its SOUL's team section,
                              never profile.yaml's description, which Hermes cuts at 80 characters
   "profile": "default",
   "model": "gpt-5.6-sol",
   "status": "active",        one of: working, active, ready, unreachable
   "status_label": "Active today",   one of: Working, Active today, Ready, Unreachable
   "present": true,
   "aliases": ["EX", "Executor"],   REQUIRED. nx-shim throws on its first frame without it
                                     and the 3D campus never initialises.
   "building": "Executor HQ",       its landmark on that campus
   "avatar": {"id": "...", "url": "...", "thumb": "...", "kind": "library"},
   "portrait": "agent-brand-designer-classic",   the stem of its picture, or null
   "last_active": 1789970000.0,
   "stats": {"last_active": 1789970000.0, "avg_response_s": 4.1,
             "sessions_24h": 3, "sessions_total": 137,
             "messages_7d": 42, "tokens_24h": 18400,
             "hourly_24h": {"you": [24 numbers], "agent": [24 numbers]}}
   hourly_24h is an OBJECT, not a list: the page reads .agent and .you off it and draws two
   lines. A bare array renders every sparkline empty and says nothing about why.
 }],
 "fleet": {"seats": 15, "working_now": 1, "active_today": 4,
           "avg_response_s": 5.9, "turns_24h": {"total": 22, "failed": 0}, "failed_24h": 0,
           "missions_total": 3,
           "handoffs_recent": [{"from": "EX", "to": "RS", "title": "..."}],
           "recent": [{"code": "EX", "name": "Executor Agent", "source": "nexora",  (nexora when
                       the session's name starts with nexora-, nexora-mission when it carries
                       -mission: a dashboard chat is not a terminal, a plan is not a chat)
                       "started_at": ..., "messages": 4}],
           "messages_7d": 310, "hours_month": 41.2, "tokens_month": 2100000,
           "sessions_24h": 9, "sessions_total": 412,
           "hourly_24h": {"you": [...], "agent": [...], "failed": [...]},
           "heat": [...], "heat_tz": "Europe/Berlin",
           "links": [{"from": "EX", "to": "RE", "count": 3}]}}

handoffs_recent is a LIST, not a count: the page maps over it. recent is the session
ticker the Cockpit and Agent City both read. hours_month and tokens_month come out of the
same session rows you already read in prompt 12, summed over the calendar month.

Three traps in that shape. last_active and avg_response_s appear BOTH at the top level and
inside stats, because different pages read different ones; fill both. status_label is not
decoration, it is what the roster filter buttons match on, so the four strings above are
the vocabulary and not suggestions, and they are the same vocabulary prompt 12 uses. And
aliases must be present on every agent or Agent City throws before it draws anything.

Then prove it: curl it, curl it again immediately and show me the second call came from
cache, and show me one agent's full record so I can see every field is populated.
```

## Prompt 14

### Prompt 14 — Who Is Running This

```
Build ~/nexora/server/settings.py. Its own module, like every other subject, and it is
already in server.py's loader tuple.

- GET /api/settings returns {"ok": true, "settings": {...}}.
- POST /api/settings takes a partial object, bare or wrapped as {settings: {...}} the way the
  page sends it, saves only the keys given, then returns
  the full settings. An unknown key is ApiError(400). An empty object changes nothing and
  writes no audit row.
- Validate: timezone must be a zone Python's zoneinfo knows. display_name is trimmed and
  REJECTED over 24 characters with ApiError(400) that says the limit, rather than
  truncated silently: the dashboard header is built for a first name and 40 characters
  overflows it on every page.
- voice_engine must be one of local, studio, both.
- operator_name is READ ONLY here, and a POST that includes it is a 400 saying so. It is
  what the crew calls you and it lives in their files, not ours. Read it from
  ~/.hermes/memories/USER.md, matching "**Name:** X", "User's name is X" or "Owner: X" and
  stopping at the first full stop, because the line usually runs on past the name. If that
  is missing try ~/.hermes/SOUL.md the same way. If neither gives a name, keep the system
  user store.py defaulted to; whatever is found overrides it, so there is one answer and
  not two. Expect the fallback on a crew that has never been told your name: Settings has
  a display_name for exactly that.
- Every successful POST writes an audit row with actor "operator".

Then prove it. Set a display_name and a timezone and read them back. Then the refusals,
which must all come back as our JSON error with a message saying what was wrong: a 30
character display_name, {"operator_name": "x"}, {"voice_engine": "banana"}, a body that
is not JSON, a body that is a JSON array rather than an object, and a request whose
Content-Length claims more than 30 MB. The last three are prompt 9's rules and this is
the first route in the build that can test them.
```

## Prompt 15

### Prompt 15 — Faces

```
Build ~/nexora/server/avatars.py.

- Portraits live in ~/nexora/data/avatars/. Uploaded ones get a random 32 hex character
  id and keep their extension.
- GET /api/avatars/library answers {"ok": true, "sections": [], "portraits": []}. The
  fifty two portraits the product ships with are inside the dashboard file itself, and the
  page reads its own catalogue when this route lists nothing. Do not try to enumerate
  them: your server cannot see inside that file and a fabricated id is a broken picture on
  every page that draws it. This route exists for portraits YOU add later, if you ever do.
- GET /api/avatars/operator returns {"ok": true, "avatar": <the chosen one or null>,
  "name": "<the operator's name>"}. Settings reads both, so a bare portrait is not enough.
- POST /api/avatars/set is the only way a portrait changes, and it does three jobs. The
  dashboard always sends owner, which is an agent code or the string "operator":
    {owner, library: "<name>"}  wear one the page offered. The catalogue is inside the
                                dashboard file, so you cannot check the name against a
                                list; store it as given and let the page resolve it
    {owner, upload: "data:image/png;base64,..."}  wear an uploaded one
    {owner, reset: true}        back to the default
  There is no separate upload route: the image arrives as a data: URL in this same call,
  a third larger than the file and well inside the 30 MB limit. Save the choice in our own
  store, never by writing into the agent's own files.
- A saved choice has to reach the roster record from prompt 13, as avatar and portrait.
  That is the only path by which a portrait reaches any page: nothing reads this module
  directly. A picture that saves and never appears is the failure to expect here.
- GET /api/avatars/file?name=<the saved file name> serves an uploaded file back. Resolve
  the path and check it is inside the avatars directory before opening it. A name that
  is not one we wrote is a 400 before anything touches the disk.
- Accept png, jpg and webp only, 4 MB each, checked by reading the first bytes and not by
  trusting the file name.
- Avatar choices are ours, so they go in our own table and not in the settings key/value
  store: settings is a closed set of four keys that POST /api/settings validates against,
  and putting avatar.XX rows in it makes GET return keys POST would refuse.
```

## Prompt 16

### Prompt 16 — One Real Turn

```
Build ~/nexora/server/chat.py.

- The command, in full, because every flag on it is on a subcommand and none of them is
  top level:
      hermes [-p <profile>] chat -q "<the text>" -Q --source nexora \
             -c nexora-<agent> --create-if-missing [--image <path>]
  -p comes BEFORE chat; everything else comes after it. Written any other way the CLI
  says your text is not a hermes command and exits 2.
- -c <name> --create-if-missing is what makes this a conversation rather than a series of
  strangers. --source only tags a session for filtering. Keep the name in our own table;
  prompt 17's forget changes it.
- --source nexora keeps us out of other people's conversations. Never resume one from
  another integration.
- -Q is quiet mode, and it is the difference between parsing the answer and parsing a
  screenshot. Without it you get a banner, a box drawn frame, a Reasoning panel and a
  "Resume this session with" footer around every reply.
- With -Q you still get one line before the answer: session_id: <id>. Strip it, or every
  reply in the dashboard opens with a session id.
- One turn is one hermes subprocess, run to completion, 300 second timeout. It blocks:
  the CLI prints the reply when it exits.
- One turn at a time per agent, enforced with a lock per profile. Different agents run
  in parallel.
- Find the hermes binary by checking /usr/local/bin, ~/.local/bin and /usr/bin. Never
  rely on a bare "hermes": systemd does not put ~/.local/bin on PATH.
- Build the command as a list, never a shell string. -p <profile> goes before the chat
  verb, and the default profile takes no -p at all.
- Judge success by the reply text, not the exit code. hermes exits 0 with no output.
- Even with -Q, strip what is left: ANSI codes, and the CLI's own warning lines. It prints
  things like "tirith security scanner enabled but not available" to stdout AHEAD of the
  answer, so without this every reply in the dashboard opens with a warning the agent never
  said.
- Cap what we send at 6000 characters.
- POST /api/chat {agent, text, channel} returns {ok, reply, agent, ms}.
- Save every turn to store.py so the next prompt can read history back.

Then send one real turn to one agent and show me the reply.
```

## Prompt 17

### Prompt 17 — Remembering And Forgetting

```
Add history to chat.py.

- GET /api/chat/history?agent=XX&limit=80 returns the most recent limit turns, handed
  back oldest first so the page can print them in order. Not the oldest 80. The page
  reads messages: [{role, text, at, ms, files}] with role you or agent, and thinking,
  true while that agent's turn is still running, so a reload mid-answer keeps polling.
  Hermes prints no session id, so tag every turn with the conversation NAME it was sent
  under and return only the current name's turns (untagged turns count as the first one):
  New conversation holds on a reload. The planner and a hire's probe run in a conversation
  of their own (nexora-<code>-mission) and record under their own source, never this one.
- POST /api/chat/forget {agent} starts a new conversation with that agent: change the
  session name we keep for it, so the next turn opens a fresh one. Do not delete anything
  under ~/.hermes. Write an audit row.
- History is per agent and per source, and the source is the literal string "nexora"
  set in prompt 16. Another integration's conversation with the same agent must never
  appear here. A different string here silently returns an empty history forever, with
  no error to chase.
```

## Prompt 18

### Prompt 18 — Attachments

```
Add attachments to chat.py.

- Files arrive in the POST /api/chat body as {name, type, data}; data is the FileReader's whole
  data: URL, so strip everything up to the first comma before decoding, or every stored file
  starts with the header's bytes.
- Limits, on the DECODED size: 8 MB a file, 16 MB a whole message, 4 files. Over any of
  them the message still goes and the response says what was left behind and which limit
  it hit, applied in that order: file size, then the count, then the running total. Never
  drop a file silently.
- Base64 is a third bigger than the bytes it carries, so prompt 9's 30 MB body limit is
  reached at about 22.5 MB of real files. A message at the full 16 MB fits; four files at
  the full 8 MB each does not and is refused by the router before this module sees it.
  Say that in the error rather than letting it look like a network failure.
- Save what is kept under ~/nexora/data/chat-files/ with a random 32 hex id AND its
  original extension. Hermes decides what an image is from the file name, so an id with
  no .png on the end comes back as "Not a supported image file" inside a normal reply,
  which reads as the agent refusing you.
- Hermes takes one image per query with --image <path>. Pick the first image among the
  kept files for that. Everything else is described in the prompt text by name, type and
  its saved path, so the agent can open it with its file tools.
- GET /api/chat/file?id=<32 hex> serves a kept file back to the dashboard. Resolve the
  path and confirm it is inside the chat-files directory before opening it.
- The saved turn records which files went with it as {name, type, size, url}, url being the
  /api/chat/file link the card opens, so a reloaded conversation still
  shows them.
```

## Prompt 19

### Prompt 19 — A Voice On This Machine (optional)

```
Build ~/nexora-voice/, a separate small service. It is allowed pip and a venv; the
NEXORA backend is not and does not import it.

- Its own virtualenv at ~/nexora-voice/.venv, using the venv's own pip. Try
  `python3 -m venv` first: it usually works and its ensurepip supplies pip. Only if that
  fails do you need python3-venv from apt, which needs root you may not have.
- Piper, which is small, fast on CPU and needs no GPU:
    pip install piper-tts
  then fetch two or three voices with the tool that ships with it:
    python -m piper.download_voices en_US-amy-medium
  into ~/nexora-voice/voices/. Around 380 MB all in. They are not on GitHub releases. Whatever you pick, the NAME of the engine has to match what prompt 20
  reports, or the Voice page offers a voice the server cannot produce.
- voice-server.py binds 127.0.0.1:8768, standard library HTTP.
- POST /say {text, voice} returns audio/wav bytes.
- GET /voices lists what is installed.
- GET /health returns whether the model is loaded and how much memory it is holding.
- Cache at most 3 loaded voices at a time and release the rest. Warm the default one at
  low priority on start so the first sentence is not slow.
- A systemd --user unit, nexora-voice.service, so it comes back after a reboot.

Then curl /say and prove it produced real audio. On a server there is nothing to play it
with, so check the WAV header instead: RIFF magic, the sample rate, the channel count and
a duration that matches the sentence.
```

## Prompt 20

### Prompt 20 — Voice Mode

```
Build ~/nexora/server/voice.py.

Three modes, stored in ~/nexora/data/voice.json. The MODE IS A NUMBER, because the page
compares it numerically and a string silently disables every control:
  1 local     you speak in the browser, the crew answers with the local voice service
  2 studio    you speak in the browser, the crew answers with ElevenLabs
  3 both      ElevenLabs both transcribes you and answers

- 2 and 3 FALL BACK to the local voice whenever ElevenLabs fails for any reason. Return
  which engine actually spoke in an X-Voice-Engine response header.
- GET /api/voice/config returns this whole object, and both POST routes below return the
  same whole object, because the page assigns the response straight onto its config:
    mode          1, 2 or 3
    modes         {"1": {name, tags, note}, "2": {...}, "3": {...}} for the mode cards
    speed         playback rate, 1.0 default
    auto_greet    bool, true by default: choosing an agent greets you in its voice
    cast          {AGENT_CODE: voice_name} per agent
    el_key_present  bool, never the key
    engine_installed, engine_up, engine_loading, engine_error, engine_voices
    start_command   what to run if the local engine is not up
    piper_voices, agent_engines
- POST /api/voice/config saves the mode, the speed, auto_greet and the per agent voices.
- POST /api/voice/engine {engine} switches the engine the crew speaks with.
- POST /api/voice/elevenlabs-key {key} validates the key against their API before saving
  it to ~/nexora/data/secrets.env with 0600 permissions. Never into the database, never
  logged, and never outside ~/nexora.
- GET /api/voice/voices returns {"agents": [{"code": "EX", "kokoro": "<voice name>"}]}.
  The key is called kokoro for historical reasons and the page reads that name; put your
  local engine's voice in it whatever the engine is called, and keep piper_voices in the
  config above listing what is installed.
- GET /api/voice/health reports the local service.
- POST /api/voice {text, agent} returns audio bytes, as Raw from prompt 9.
- POST /api/transcribe takes an audio clip, 12 MB maximum, and returns the text. The page
  posts a recorded blob, not JSON, so this route goes in RAW_BODY_PATHS.
  Be straight about what this can do. We built speech OUT, not speech IN: mode 1 has the
  browser listen and never calls this route, modes 2 and 3 need ElevenLabs. With neither,
  return a clear error rather than an empty string, which reads as a broken microphone.
- GET /api/greeting?agent=CODE returns that agent's greeting as AUDIO: "Hello <owner>.
  <Name> here. <its role sentence, in the second person>.", on by default (auto_greet).
  GET /api/greeting/text returns the same greeting as text, which the page fetches first.
  The sheet's speed goes to the local voice service with every request.
```

## Prompt 21

### Prompt 21 — What A Mission Is

```
Build ~/nexora/server/missions.py, tables first and the read side only.

A mission moves through: planning, awaiting_approval, running, review, delivered. It can
also reach stopped or cancelled from any of those.

- Tables in store.py's database: missions, mission_steps, mission_events.
- A mission has id (NX-1001 upward), objective, status, created_at, time limit, maximum
  steps, and whether it wants a review before delivering.
- A step has a parent mission, an order, an agent code, a title, a status and a result.
- Every change appends a mission_event with a plain sentence, because the dashboard
  replays them and "planning failed" is not a useful thing to read three days later.
- GET /api/missions returns every mission with its steps and its events, newest first,
  in the names the page reads:
    mission: id, name, objective, status, created_at, planned_at, started_at,
             completed_at, delivered_at, result, error, max_steps, max_turns,
             time_limit_min, time_left_s, team[], agents[], steps[], events[]
    step:    idx, title, agent, type, status, started_at, completed_at
    event:   ts, kind, text
  Note idx and not ord, ts and not at, time_limit_min and not time_limit_m. The launch
  console fills its dropdowns from a "limits" object on this same response, and those key
  names are load bearing: {"time": [15,30,60,120,240,480], "steps": [2,3,4,5,6,8]}. Any
  other names are ignored in silence and the console shows the template's own defaults
  forever, which looks exactly like working.

Read side only. Nothing launches yet.
```

## Prompt 22

### Prompt 22 — Launching One

```
Add launching to missions.py.

- POST /api/missions takes exactly what the launcher sends: {name, objective, priority,
  deadline, auto_team, agents, time_limit_min, max_steps, length, review}. It creates the
  mission in planning and returns its id at once; planning runs in a thread. agents are
  the codes the operator picked, auto_team true means the Executor picks instead. length
  is short, medium or long: how much each agent writes, carried into every brief.
- Planning asks your first seat, through chat.py, to turn the objective into steps as
  JSON: a list of {agent, title, needs} where agent is a code from the REAL roster and
  needs holds the zero based indexes of the steps this one waits on. Do not assume a seat
  called Executor: no fresh Hermes crew has one. Use the default profile.
- Only assign a step to a seat that can actually answer. A profile created by prompt 24
  without credentials will take the card and die on it, and the board will retry it all
  night. Check before the plan is accepted, not after.
- Parse defensively. Strip code fences. If the JSON cannot be read, or names an agent
  that does not exist, or exceeds max_steps, fall back to a simple plan: one step for
  the Executor with the objective as the title, and record an event saying the plan
  could not be read.
- When planning finishes the mission goes to awaiting_approval. Nothing is on the Hermes
  board yet, because a board card with an assignee starts running by itself.

Launch one real mission and show me the plan it came back with.
```

## Prompt 23

### Prompt 23 — The Seven Verbs

```
Add POST /api/missions/action {id, action, note} to missions.py.

- approve  awaiting_approval to running. Create one board card per step through the
           hermes CLI, with each card waiting on the cards it needs, so results flow
           down. Set each card's max runtime from the mission's time limit.
- accept   review to delivered.
- send_back review to running, with one more step carrying your note.
- replan   back to planning, discarding the old steps.
- stop     any state to stopped. For every open card, IN THIS ORDER: reclaim it, which
           kills the worker, then assign it to none, then archive it. Three separate
           calls. Assigning none to a card that is still running is silently ignored,
           and reclaim on its own does not unassign, so the other order leaves the card
           archived and still owned by an agent.
           A kanban id is an opaque string like t_242f95a1. Never int() it.
- cancel   same as stop but recorded as cancelled by the operator.
- clear    delivered, cancelled or stopped to off the board: set cleared_at and keep the
           row, its steps and its events; GET /api/missions leaves cleared missions out
           unless ?all=1, and the document filed in Docs is untouched.
           POST /api/missions/clear {ids} clears many at once.

- action must be one of those seven. The id must match ^NX-[0-9]{4,6}$. Anything else is
  a 400 before a subprocess is started.
- Every one writes a mission_event and an audit row.
- A mission past its time limit is stopped by the same code path, not a different one.
- SOMETHING HAS TO MOVE A MISSION FROM running TO review, and it is this module. Nothing
  else in this build does it, and without it every mission you approve stays running
  forever. A background thread polls the board every twenty seconds: for each card,
  join tasks to task_runs, copy the worker's summary onto its step and read the document
  it wrote (deliverable.md, else the largest .md, in the card's workspace OR under
  kanban/attachments/<card>, where Hermes moves a finished card's folder; look once more
  before the report is composed) onto the step too; a card an agent has picked up (status
  running, or started_at set) marks its step running with its started_at; mark the step done
  or failed, and when no card is still open move the mission to review, or straight to
  delivered if it was launched without one.
- Every card's brief says: write your work as deliverable.md in the card's workspace, to
  the mission's length, and close with one paragraph ending in that file's path. The
  mission's result is the report built from those documents: a summary numbered by agent,
  then one section per step with its document, and a step that wrote nothing says so.
  Write it the way the Docs reader reads: a blank line around every heading and list
  item, no bold markers, no em dashes.
- Every brief also states the time: the mission's limit in minutes, counted from approval,
  and this step's share of it (the limit over the longest chain of steps that wait on one
  another). Without it an agent has only the planner's guess.
- A crashed card does not stay crashed. The dispatcher puts it back to ready and it runs
  again, so a step you have already marked failed can start a third time. Treat a card
  the dispatcher has requeued as still open, cap the retries, and stop the mission when
  the cap is reached rather than letting the board cycle it all night.
- A step whose card could not be created at all has no card to watch, so the watcher waits
  for it forever and the mission never leaves running. Mark that step failed at approval
  time and carry on with the rest, or stop the mission and say which step could not be
  placed.
```

## Prompt 24

### Prompt 24 — Hiring

```
Build ~/nexora/server/workforce.py, the hiring half.

- A library of roles, each with a name, a short description, a suggested model and a
  starting SOUL. Keep it in one JSON file under ~/nexora/data/ so it is editable.
- GET /api/workforce/library returns it as both roles and templates (the page reads
  templates, keys a role on slug and shows role and short, so carry id as slug, name as
  role, the first word of the name as short (the page allows 2 to 16 letters there, a sentence
  is refused), soul as directions), with the owner's name substituted in.
- POST /api/workforce/deploy takes what the page sends: {template, name, short, directions,
  model}; template is a role id, or directions is the SOUL text of a role written by hand. It
  creates a real Hermes profile through the hermes CLI, writes its SOUL (with a team section
  naming its own whole role line, which is where the roster reads roles from) and returns the
  new agent as the roster sees it, with its code and the seconds it took.
- The name must match ^[A-Za-z0-9 _-]{2,40}$ and must not collide with an existing
  profile. Refuse before anything is created.
- Roll back cleanly: if any step fails, remove what was made, including the copy hermes
  profile delete parks under profiles/.deleted and the code recorded for the name, and
  return the real error.
  Never leave half an agent.
- The SOUL is written by you, this builder, not by asking an agent to save it. A small
  model will paraphrase a long instruction and quietly drop the clause it finds
  inconvenient. Open it with "Your name is <NAME>.", the name as typed (an all caps line
  comes back title cased: QA TEMP becomes Qa Temp), so prompt 12 can read the name back.
- Record the new agent's two letter code from the name YOU were given, in the same deploy.
  --clone copies the orchestrator's SOUL, so for a moment the profile on disk is called
  EXECUTOR; if the roster reads it in that window, prompt 12 freezes that code for ever and
  your new hire answers to EC.
- A NEW PROFILE CANNOT ANSWER A SINGLE TURN UNTIL IT HAS THE LOGIN. Without this the
  agent appears in the roster, looks healthy, and every mission step that lands on it
  dies while the card goes back to ready and retries forever. Copy across whichever of
  auth.json, config.yaml and .env the default profile has and the new one does not.
  Which are missing depends on the version and the provider; auth.json always is. Copy .env
  WITHOUT the platform tokens (TELEGRAM_*, DISCORD_* and the rest): a second profile holding
  the owner's Telegram token makes the gateway refuse "the duplicate" on every start.
  Do not decide from the flag used, decide from what is on disk. KEEP THE MODE. shutil.copyfile lands 0644 beside a 0600 original and
  leaves the credentials readable by anyone on the box; shutil.copy2 keeps 0600. Use
  copy2, or chmod it afterwards and check. Verify with one short turn before returning
  success, and roll the whole thing back if that turn comes back empty.
- Audit row with the role, the name and the model.
```

## Prompt 25

### Prompt 25 — Letting Go

```
Add the rest of workforce.py.

- POST /api/workforce/remove {code, confirm} where confirm is the agent's short name or
  its full name, any capitals; the page asks for the short one. A typo removes nothing.
- Archive the profile to ~/nexora/data/archive/<name>-<timestamp>.tar.gz before removing
  it, WITHOUT auth.json, .env or secrets.env and readable by the owner only (0600), and
  return the archive path. Then remove what hermes profile delete parks under
  profiles/.deleted (a folder on some versions, a plain marker file on others) and the code
  recorded for the name, or the roster keeps a ghost. If the profile's folder is still there
  after the delete (on Windows a running gateway can hold a file open), remove what is left;
  if a profile file survives, say so instead of reporting success.
- Remove through the hermes CLI, never by deleting directories. The verb is
  `hermes profile delete <name> -y`. There is no `profile remove`, whatever prompt 26 says
  about cron: pass -y or it waits for a confirmation nobody is there to give.
- POST /api/workforce/rename {code, name}: a name the roster will show (up to three words,
  2 to 24 letters, digits, spaces, - or _, starting with a letter), and never one another
  agent already has. Set it with
  `hermes profile describe <profile> --text "<name>"`, the name the roster reads first. Then
  make the first "Your name is X." in the top fifteen lines of that agent's SOUL.md say the
  new name (or add the line below any leading comment), after saving a copy of the old SOUL
  in data/archive, and run the team sync so every agent's team list learns it. The two
  letter code stays, so portraits and history keep their owner.
- GET /api/workforce/team answers the question the Files page asks, which is whether every
  agent's SOUL knows who else is on the crew:
    {"ok": true, "in_sync": true, "synced_at": ..., "agents": [{code, name, in_sync}]}
  in_sync and synced_at are at the TOP level, not nested. POST /api/workforce/team/sync
  rewrites the team section of every agent's SOUL.md from the live roster, through the
  same backed up write prompt 31 builds, and returns how many it changed.
- Audit rows for remove and for sync.
```

## Prompt 26

### Prompt 26 — Standing Orders

```
Build ~/nexora/server/cron.py.

- Each profile keeps its jobs at <profile home>/cron/jobs.json. That file is an OBJECT
  with a "jobs" key, not a bare list. Read every seat's file and tag each job with the
  agent that owns it. A missing or half written file is an empty list, never an exception.
- On a fresh install no profile has one at all, so an empty Schedule page is the correct
  first sight of this feature. Once your crew starts making them, expect most to be under
  the default profile, because that is the agent you talk to.
- The expression is nested, not a bare string: schedule.expr, with schedule.kind and
  schedule.display beside it.
- Flatten each job onto the names the page reads, or it renders your data as nothing:
  id, name, agent, agent_name, model, expr, english, live, next_run_at, last_run_at,
  last_status, last_error, runs, deliver, paused_reason, prompt. live is a boolean and it
  is the one that bites: without it the page announces "LIVE 0 of 6 held" over six jobs
  that are all running. english is the expression as a sentence, "0 8 * * *" becoming
  "Every day at 08:00", handed back as written whenever it cannot be read confidently,
  because a wrong sentence about when a job fires is worse than the raw form.
- Expect only the default profile to have a jobs.json at all on a real install. The rest
  have an empty cron directory until an agent is asked for something recurring.
- GET /api/cron returns {ok, jobs, scheduler} where scheduler is exactly
  {"running": true, "heartbeat_s": 42}. The page reads those two names; anything else and
  it says the scheduler is stopped while it is running. The heartbeat is ~/.hermes/cron/ticker_heartbeat, one bare epoch float. Alive
  means under 300 seconds old. There is a ticker_last_success beside it that looks
  identical and is not the same thing. A list of jobs beside a dead ticker is a lie.
- POST /api/cron/action {agent, id, action} where action is run, pause, resume or
  delete, through the hermes CLI with that seat's profile. For CRON the verb is remove.
  Note that for PROFILES it is delete. Cron accepts remove, rm and delete alike, so a
  wrong guess here does not fail at the command; it fails later, somewhere else.
- Guard it four ways: the verb is on the list, the id matches ^[A-Za-z0-9_-]{1,64}$, the
  agent is a real seat, and the job already exists in THAT seat's store.
- Do not claim a job has run. Depending on the Hermes version, `cron run` either fires it
  immediately or marks it for the next ticker tick, and you cannot tell which from the exit
  code. Return "asked for" and have the page watch last_run_at until it moves. Give that
  watch a generous timeout: if it fired immediately the agent is already working, and a
  sixty second limit reports a failure for a job that succeeded.
```

## Prompt 27

### Prompt 27 — The Library

```
Build ~/nexora/server/docs.py.

- Documents are markdown files at ~/nexora/data/docs/<agent code>/<date>_<slug>.md.
- Each opens with a small front matter block: title, agent, mission, status, created,
  updated. Parse it leniently: a file somebody edited by hand is still a document.
- GET /api/docs lists them, newest first, with a short excerpt and a word count. Read the
  first 1400 bytes of each for the excerpt. If the file ends inside that, the word count
  is exact; if not, read the rest for the count rather than guessing from the byte size,
  which was out by a factor of two in testing. The rule is never read a whole document to
  build an excerpt, not never read one at all.
- GET /api/docs/read?id= returns one document's text and its front matter.
- GET /api/docs/download?id= returns it as a file download with a sensible filename.
- The id is the path relative to the docs folder. Resolve it and confirm it is inside
  the docs folder before opening anything.
```

## Prompt 28

### Prompt 28 — Writing, Deleting, Keeping

```
Add the write side to docs.py.

- POST /api/docs/save {id?, agent?, title, text, status?} creates or rewrites a document. No
  agent means the owner wrote it: file it as YOU. No status keeps the one it had, so an edited
  delivered report stays Delivered. Statuses are the page's own labels: Saved, From chat,
  In review, Delivered.
  A new one gets today's date and a slug from the title. Update the front matter's
  updated field, never the created one.
- POST /api/docs/delete {id} removes it, after copying it to
  ~/nexora/data/docs-deleted/ with a timestamp. Return the path of the copy.
- POST /api/docs/from-chat {agent, text, title?} turns a reply into a document (the dock
  sends the text itself; a turn_id is accepted too), status From chat, credited to the agent.
- Missions file their result here automatically: In review when they reach review,
  Delivered on delivery; one document per mission, rewritten on a revision, never duplicated.
- Audit rows for save and delete.
```

## Prompt 29

### Prompt 29 — What The Box Is Doing

```
Build ~/nexora/server/health.py. Standard library only, read straight from /proc and
os.statvfs. Nothing in this module writes anywhere.

- A background thread samples every 3 seconds and keeps the last 24 samples, so the
  charts have history the moment a page opens and no request ever sleeps.
- Per sample: CPU percent from /proc/stat deltas, memory from /proc/meminfo, network
  bytes in and out, and the busiest processes with their CPU share sampled over a third
  of a second (lifetime ticks over uptime rank nothing from today), plus every process that
  is an agent even when it is not among the busiest (the page's Agents only filter reads this
  list). A process owned by another user is never one of ours.
- Skip virtual network interfaces, or Docker bridges double count real traffic.
- Disk usage per mounted filesystem, one line per DEVICE (a unit with PrivateTmp mounts the
  root disk again at /tmp and /var/tmp). Skip read only ones (the whole option ro, never a
  substring: errors=remount-ro is on every root disk), or snap images report four full
  disks on a healthy machine.
- For the disk kind, strip the trailing digits to find the parent disk, and walk the
  slaves on LVM. Answer unknown rather than guessing, and never block the sample on it.
- The machine's name, its operating system, its uptime, its timezone and how many TCP
  connections are established.
- Attribute processes to agents, so the page names the agent rather than the python
  process. Read the profile from the command line's own -p <name>; no -p means the
  default profile; a gateway carries no -p, so take its HERMES_HOME instead. Matching on
  the word hermes catches other people's containers, and matching on the profile PATH
  catches nothing at all.
- CPU percent needs two samples, so the very first reading after start has no delta.
  Answer null there rather than zero.
- Also check the Hermes gateway: is it running, and how long has it been up.
- GET /api/health returns these keys AT THE TOP LEVEL, never wrapped in a "health"
  object. A wrapper leaves Health designed and the Cockpit's meters dead, silently.
  It reads every one of these by name:

  {"ok": true,
    "sampled_at": ..., "interval_s": 3, "age_s": 0,
    "host": {hostname, os, arch, kernel, timezone, cores, disk_kind, uptime_s, uptime,
             load: [1m, 5m, 15m]},
    "cpu": {"pct": 27.4, "cores": [per core percentages]},
    "memory": {total_gb, used_gb, available_gb, cache_gb, agent_gb, pct},
    "disk": {mount, kind, total_gb, used_gb, free_gb, pct},
    "network": {"mb_s": 0.4},
    "processes": {"count": 245,
                  "top": [{pid, name, what, cpu, mem_gb, threads, state, agent}]},
    "volumes": [{mount, name, what, total_gb, used_gb, pct}],
    "connections": 23,
    "history": {"cpu": [24 numbers], "ram": [...], "disk": [...], "network": [...]},
    "diagnostics": {"items": [{name, ok, detail}], "checks": 21, "passed": 21,
                    "warnings": [], "status": "ok"},
    "server": {"uptime_s": ...}}

- diagnostics is a feature, not a field. It is a list of checks you run every sample, each
  one a plain sentence, and its status drives the Health page's headline and the Cockpit's
  first meter: ok, strain or needs a look. Check the obvious things and say what you found:
  disk over 90%, memory over 90%, load above the core count, the gateway down, a profile
  whose files cannot be read, the cron ticker stale.
```

## Prompt 30

### Prompt 30 — What They Said To Each Other

```
Build ~/nexora/server/traffic.py.

- Read ~/.hermes/kanban.db with sqlite3 mode=ro.
- A card addressed to an agent is one agent handing work to another. Its body is the
  brief. The answer is NOT on the card: tasks.result is empty on a real board. The
  worker's closing summary is task_runs.summary, a second table, joined on the task id.
  That one sentence is most of this module.
- A card naming another as its parent is a chain: the parent's work went into the
  child's context before it started.
- There is no mission column on the board. A mission's cards carry it in the body text,
  as "in the NEXORA mission "Title" (NX-1008)", so match (NX-nnnn) and accept that a
  card with no such line belongs to no mission.
- ?mission=NX-nnnn returns that mission's own exchanges only: the cards its steps created,
  else cards that name its id AND were created after it. Ids restart at NX-1001 on a
  fresh install, so an old archived card with the same id must not bleed in.
- GET /api/traffic returns the exchanges in the order they happened. The page reads these
  names on each one: card, from, to (agent codes), title, brief, mission, sent_at,
  claimed_at, done_at, heartbeat_at, status, failed, waiting_on (codes of unfinished
  parents), and reply as {summary, error, ended_at} once the card is done, else null.
  Without done_at and reply every card shows as "nothing has picked it up yet" for ever.
- Cap what is returned and support a since parameter. The board grows forever.
- A stopped mission unassigns its cards, so some rows have no assignee at all. Say
  "unassigned" rather than printing question marks, and keep the card: that it was stopped
  is part of the story.
- Read only. Nothing here creates a card. Creating a card makes an agent start working
  within seconds, which costs money, and no dashboard route should be able to do that
  by accident.
```

## Prompt 31

### Prompt 31 — Their Files

```
Build ~/nexora/server/files.py.

- Expose only a fixed list of editable files per profile: SOUL.md, config.yaml, and USER.md
  and MEMORY.md, which live under memories/ rather than beside it; all four open behind a
  gate. A backup list belongs to one agent only. A .yaml save that is empty, indented with
  tabs, has no key: line or leaves a quote unclosed is refused, because the agent would not
  load it. Never .env, never state.db, never caches.
- Skills are the trap. A stock profile has 58 of them and 331 files under that folder, so
  "anything under a skills folder" is a wall nobody can read.
  They are nested: skills/<category>/<skill>/, one level down, so a listing of the skills
  folder itself gives you twelve category names and tells you nothing.
  skills/.bundled_manifest lists most shipped skills as name:hash. Compare the DIRECTORY
  NAMES AT DEPTH TWO against it: what matches is stock. What does not match is PROBABLY
  the operator's, but not certainly, because a skill can ship without a manifest line and
  would then be credited to them on every agent for ever. Say "not in the
  manifest" rather than "yours", and say how many stock ones you left out.
- GET /api/files/tree returns the shape the page walks. It does agents[].groups[].files[],
  so a flat list is not a smaller version of this, it is a TypeError that renders nothing:
    {"ok": true, "backups_total": 12, "backups_dir": "...",
     "agents": [{code, short, name, role, profile, home, count, custom,
                 "groups": [{"id": "soul", "label": "Who it is", "note": "...",
                             "files": [{name, path, size, mtime, kind, note,
                                        sensitive}]}]}]}
  count is the agent's file total and the rail prints it directly, so without it the rail
  reads "Default Agent undefined". sensitive marks a file worth a second look, and the page
  badges it.
- GET /api/files/read?agent=CODE&path=REL returns the text, the mtime, and the same kind
  and sensitive the tree gave, because the editor badges them too.
- POST /api/files/write {agent, path, text, mtime} saves it, and REFUSES with a clear
  message if the file changed on disk since it was read. Two people editing a SOUL is
  rare; losing the other one's work silently is unforgivable.
- Before every save, copy the previous version to
  ~/nexora/data/file-backups/<profile>/<path>.<timestamp>.
- GET /api/files/backups?agent=CODE&path=REL lists those copies.
- After a successful save, touch SOUL.md so the agent's next turn starts a new session.
- Resolve every path and confirm it is inside that profile's folder and on the allowed
  list. Reject anything with .. in it before resolving.

Build ~/nexora/server/models.py too; it is already in the loader tuple:
- GET /api/models: for each provider the crew's config.yaml files name, run Hermes' own
  Python on hermes_cli.models.provider_model_ids(provider), cached ten minutes. Answer
  {providers: [{provider, models}], agents: [{code, name, model, provider}]}. Never a
  hardcoded list: a model the provider adds must appear by itself.
- POST /api/models/assign {agent, model} writes model.default in that agent's config.yaml
  through the same backed up write, refusing a model its provider does not offer.
```

## Prompt 32

### Prompt 32 — A Real Shell

```
Build ~/nexora/server/terminal.py. This is the hardest module in the build, so the
architecture is given rather than implied.

Shape: ONE reader thread per session owns the pty master and writes into a ring buffer.
Streams read the ring, never the fd. Anything else loses output written while no tab is
connected, and makes two tabs race for the same bytes.

- POST /api/terminal/open {runtime, cols, rows, id?} forks a login shell on a pty (the
  answer names the session's id, user, host and home, which the page shows) and
  returns {ok, resumed, session:{id, pid, user, host}}. runtime is one of shell, bash,
  python, node, and anything else is a 400. If id names a live session, reuse it and set
  resumed true: the page's status chip reads that field.
- Use pty.fork(), not os.fork() plus openpty, or the shell has no controlling terminal
  and job control is silently off until somebody presses Ctrl-C. Set TERM=xterm-256color
  in the child or xterm.js renders no colour.
- The ring holds 64 KB per session, and every chunk gets a monotonic sequence number,
  which is what the SSE event id is.
- GET /api/terminal/stream?id= streams base64 chunks as server-sent events WITHOUT an
  event name: the page reads them with es.onmessage, which never fires for a named one. Honour
  Last-Event-ID by replaying from that sequence. If it has already fallen off the ring,
  send an "event: gap" frame saying how much was dropped rather than pretending. Send
  "event: exit" when the shell ends, or a dead tab reconnects forever. Set
  Connection: close and send a comment heartbeat, or an idle shell is indistinguishable
  from a dead proxy.
- POST /api/terminal/input {id, data} writes keystrokes. os.write to a pty can be short,
  so loop until it is all written, or a long paste arrives half typed.
- POST /api/terminal/resize {id, cols, rows} sends the real window size change.
- POST /api/terminal/close {id} ends it. Signal the process GROUP, not the pid, or the
  shell's own children outlive it: SIGHUP, then SIGTERM, then SIGKILL.
- GET /api/terminal/list returns the live sessions.
- os.read on the master raises OSError EIO when the child exits. That is the normal end
  of a shell, not an error, so do not log it as one.
- Reaping is two jobs, not one: waitpid every child or collect zombies for the life of
  the process, and separately close sessions nobody has streamed from in an hour.
- GET and POST /api/terminal/commands keep the operator's own quick commands in
  ~/nexora/data/quick-commands.json: {label, command} adds one, {remove: id} takes one
  away. One line each; 40 characters for a label, 500 for a command, 30 at most.
```

## Prompt 33

### Prompt 33 — Prove The Backend

```
One table: every route, its status, and the first 80 characters of what came back. If a
route was never built because you skipped an optional card, say so on its row.

  /api/ping  /api/agents  /api/settings  /api/health  /api/traffic
  /api/missions  /api/cron  /api/docs  /api/files/tree  /api/terminal/list
  /api/avatars/library  /api/voice/config  /api/chat/history?agent=<one of mine>
  /api/models  /api/terminal/commands

Then the refusals. These are the point of this card: every one must come back as our JSON
error and never as a traceback.

  POST /api/missions/action with an action that is not one of the six
  POST /api/missions/action with an id of "../../etc/passwd"
  GET  /api/files/read with a path containing ..
  GET  /api/avatars/file?name=../../etc/passwd
  POST /api/settings with a key we do not know
  POST /api/workforce/remove with the wrong confirmation name

Last, confirm we only wrote where prompt 8 allows. Hermes rewrites dozens of its own files
every hour, so "nothing changed" is not the test. The test is narrower: for every file OUR
code has written under that directory, tell me which prompt authorised it. The only right
answers are a cron store from prompt 26 and an editable file from prompt 31. Anything else
is a bug, and no answer at all means you have not checked. One thing you may see and should
not worry about: on some Hermes versions a read-only open leaves a -shm sidecar's timestamp
moved. The database itself is untouched, and you can prove that with a checksum.
```

## Prompt 34

### Prompt 34 — Bring The Dashboard Down

```
I have downloaded the NEXORA dashboard template. Unpack and run it.

1. Put it at ~/nexora/dashboard.html. It is ONE file, about 9 MB, with every stylesheet,
   every script, xterm and three.js already inside it. There is nothing to unpack and
   nothing that belongs beside it.
2. Teach our own server to serve it, because we are not running a second one:
     GET /          reads ~/nexora/dashboard.html off disk and returns it as text/html,
                    gzipped when the browser accepts it (9 MB uncompressed is ten seconds
                    on a tailnet), with an ETag from the file's stamp and size so an unchanged
                    reload is a 304;
                    GET /index.html is the same page, because Hand mode embeds itself as
                    index.html?holo=1, relative to wherever the page was loaded from
     everything under /api/ carries on exactly as it is
   Read the file per request rather than at startup, so replacing it with a newer one does
   not need a restart.
3. Start the server and fetch the page. Confirm 200, confirm the byte count matches the
   file on disk, and confirm nothing in the page requests a file that is not there.
4. Confirm it is listening on 127.0.0.1 and not 0.0.0.0.

One thing to know before you look, or the next nine prompts will seem broken. The shim
treats GET /api/agents as the product's pulse: two failures in a row and EVERY page shows
"NEXORA is out of reach", no matter what else is answering. We have not built that route
yet, so expect to see that message on all fourteen pages while the greeting and the clock
in the header are simultaneously showing real data from /api/settings. That is the build
being correct, not broken, and it clears as soon as /api/agents answers, which it should
already if you built prompt 13. If every page still says it, check that route first: it is
the one the whole product takes its pulse from.

Then tell me which of the fourteen pages should already be live given what we have
built, and which are still showing their designed state. Do not change any file in the
template yet.
```

## Prompt 35

### Prompt 35 — Hand Mode's Models

```
Hand mode needs six files the template does not ship. Follow the instructions in
these six lines to fetch them into ~/nexora/lib/mediapipe/, then verify:

    mkdir -p ~/nexora/lib/mediapipe && cd ~/nexora/lib/mediapipe
    curl -fsSLO https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@1.0.1/vision_bundle.mjs
    curl -fsSLO https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task
    mkdir -p wasm && cd wasm
    for f in vision_wasm_internal.js vision_wasm_internal.wasm \
             vision_wasm_nosimd_internal.js vision_wasm_nosimd_internal.wasm; do
      curl -fsSLO "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@1.0.1/wasm/$f"
    done

Then verify:

1. All four wasm files, the vision bundle and the hand landmarker task are in place, and
   every curl exited zero. Report the total: about 26 MB.
2. Open Hand mode and press Start the camera. Before the download it says the models are
   not downloaded yet; after it, it asks for the camera and then says Hands live.
3. This is the one thing that lives beside the dashboard rather than inside it. Put it at
   ~/nexora/lib/mediapipe/ and serve that path alongside the page, because the file looks
   for it relative to itself. Everything else about the dashboard is in the one file; this
   is 26 MB of Google's models and there is no sense baking it in.
```

## Prompt 36

### Prompt 36 — Make It Yours

```
Wire the operator through, and show me each step working.

1. POST /api/settings with a display_name and a timezone.
2. Reload the dashboard and confirm the greeting and the account card both show it.
3. Confirm the clock in the header is now in that timezone and the label above it says
   which one.
4. Confirm the agents' own files were not touched: show me the mtime of the default
   profile's SOUL.md before and after.
5. Set the display_name back to empty and confirm the greeting falls back to what the crew
   calls you, which is the name prompt 14 read out of their own files.
```

## Prompt 37

### Prompt 37 — Their Faces

```
Wire portraits, and show me each one.

1. Open a crew member in Agent City and press Change picture. The picker fills itself
   from the portraits inside the dashboard file, so it has tabs and tiles even though
   your library route lists nothing.
2. POST /api/avatars/set for two of your agents, using ids you saw in that picker.
3. Reload Agent City and confirm both faces appear on the cards and in the 3D campus.
4. Upload a picture through POST /api/avatars/set and confirm it survives a restart.
5. Set one for the operator and confirm it replaces the letter in the header.
```

## Prompt 38

### Prompt 38 — Palette, Layout And Type

```
Walk me through the three things the dashboard changes without touching code, and
confirm each one survives a reload:

1. Open Settings. Switch the palette and tell me the five names plus the one you mix
   yourself. They are data-theme on <html> and they are saved per device. It ships on
   Ember.
2. Switch the navigation layout. There are five: full rail, icon rail, bottom dock,
   Executive, Editorial command. They are data-nav-layout on <html>. It ships on
   Editorial command, and a device that has chosen keeps its choice.
3. Switch the type pairing. Each face is measured against the one the pages were drawn
   around and fitted to it, so the panels hold their height. Press Baskerville is the one
   exception: it is wide enough that the Cockpit headline still takes a third line.
4. Confirm both choices are applied before the first paint, with no flash of the old
   one, by reloading with the network throttled.
```

## Prompt 39

### Prompt 39 — Walk Every Page

```
Open all fourteen pages and report a table: page, live or designed, and if designed,
which route it wanted and what came back.

Cockpit · Voice mode · Hand mode · Chat · Missions · Docs · Schedule · Agent City ·
Health · Files · Terminal · Integrations · Settings

For each page that is still designed, look at the script in scripts/ that owns it, find
the fetch it makes, compare the shape it expects with what our backend returns, and fix
OUR BACKEND to match. Do not edit the template: it is the reference, and a change there
is a change you will have to remember forever.

Integrations is expected to stay designed. It has nothing behind it by intent and says
so on the page. Every other page should reach live, Chat included: it lists your real
crew from /api/agents, so the agents it offers should be yours and no one else's.
Judge it by the names, not by any count printed beside them.

When the table is all live except Integrations, we are done with the build.
```

## Prompt 40

### Prompt 40 — It Comes Back By Itself

```
Write one systemd --user unit and enable it.

1. nexora-api.service runs ~/nexora/server/server.py 8800, with WorkingDirectory set to
   the server folder.
   Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin
   %h, not a tilde: systemd does NOT expand ~ and you get a directory literally named ~.
   Without ~/.local/bin on that path every shell out to hermes fails.
   Restart=always, not on-failure: systemd counts a SIGTERM as a clean exit, so a unit
   set to on-failure does not come back from the most ordinary way a process dies.
   RestartSec goes in [Service]. StartLimitBurst and StartLimitIntervalSec go in [Unit]:
   put them in [Service] and systemd logs "Unknown key name", ignores them, and the
   protection you just asked for is not there.
2. There is no second unit for the dashboard. One process serves the page and the API,
   which is also why the
   dashboard can never be up while the backend is down: they are the same thing.
3. loginctl enable-linger so it survives a logout.
4. Prove it properly. systemctl --user restart only proves the unit file parses. Reboot,
   or at minimum stop it, daemon-reload, and start it from default.target, which is what
   actually exercises the linger and the wiring. Then kill it with SIGTERM and show me it
   came back by itself.

Show me systemctl --user status for the unit.
```

## Prompt 41

### Prompt 41 — One Way To Restart It

```
Write ~/nexora/restart.sh.

- Find who actually owns the port with ss -ltnp, never a process id remembered from a
  background launch.
- Then decide HOW to stop it from what it is. Read /proc/<pid>/cgroup: if the owner is
  one of our units, stop the unit, because killing a unit's pid is the out-of-band
  meddling that fights Restart=always. If it is a stray, kill the pid.
- Wait for the port to be free before starting, with a timeout and a failure that names
  the pid still holding it.
- Start through systemctl --user, so there is one way to run it.
- Then prove the thing you restarted is new, and prove it about the right process. Do NOT
  believe a process is new because something answered: one server serves both halves now, so
  /api/ping answering proves only that something is listening. Compare the port owner's pid
  before and after. That false green is the whole reason this script exists.
- There is only one service, so there is no argument to take and no half to forget. That
  is the point of serving the page from the same process: the old shape had two units, a
  Requires between them, and a restart script that could leave the dashboard dead while
  reporting success.
```

## Prompt 42

### Prompt 42 — Reachable Only By You

```
Put the dashboard on my tailnet and nowhere else.

1. Confirm tailscale is up and print this machine's tailnet name.
2. tailscale serve our one port over https on a port of my choosing. The page and the API
   are the same server, so this is one mapping and not two. Run `tailscale serve status`
   FIRST and name the port explicitly: serve config is machine wide, and a serve command
   with no port takes 443 and replaces whatever was already there. Use --bg so it survives
   the shell. If tailscale is not on your PATH it is probably running in userspace mode;
   the binary is wherever it was unpacked and every call needs --socket.
3. Print the full https URL on its own line so I can open it on my phone.
4. Confirm from outside the tailnet that the port is not reachable: show me that nothing
   is listening on a public interface.
5. Explain in three lines what would change if I ever ran tailscale funnel instead, and
   why we are not.
```

## Prompt 43

### Prompt 43 — A Lock On The Door (optional)

```
Add an optional token gate to ~/nexora/server/server.py. One server serves the page and the
API, so there is no proxy in the middle and nothing to forward: the gate simply applies.

- Off by default. NEXORA_AUTH=on turns it on.
- The token is read from an environment variable or a file with 0600 permissions, never
  from the database and never printed to a log.
- Accept it as an X-Auth-Token header, a Bearer header, or a cookie set by a one time
  link with ?k=<token>, so opening it on a phone is one tap rather than typing a token.
- An unauthenticated request gets our JSON error with 401.
- /api/ping is exempt, so an uptime check does not go red the moment the gate goes on.
- Because one server does both, this gate covers the page as well as the API, which the
  two process version could not. An unauthenticated browser gets the sign in page and not
  the dashboard.
- REDACT THE QUERY STRING IN THE ACCESS LOG. The default log prints the request line
  verbatim, so the ?k= link writes the token in plain text into the journal forever and
  undoes the bullet above it.
- Write ~/nexora/link.sh, which prints the link. One tap, not single use: the token stays
  valid and the cookie it sets is what keeps the phone signed in.
- Prove four states: off; on with no token; on with the right token through each of the
  header, the bearer, the cookie and the link; and on with a wrong one. Prove them
  against the PAGE as well as the API, because a gate that only covers /api/ leaves the
  dashboard itself open to anyone who reaches the port.
```

## Prompt 44

### Prompt 44 — History

```
Put this build under git.

1. git init in ~/nexora. If git has no user.name and user.email, the first commit fails
   with a long unfriendly error. Set them on THIS repository with git config user.name,
   not with --global: a tutorial about a dashboard should not change the identity on
   every other repository you own.
2. A .gitignore that excludes:
     data/nexora.db*     the * matters, WAL mode writes -wal and -shm beside it
     data/avatars/* data/chat-files/* data/docs/* data/docs-deleted/*
     data/archive/* data/file-backups/* data/activity.log
     The star is not decoration. Ignore the FOLDER and git never descends into it, so the
     negation below can never re-include anything: ignore its CONTENTS instead.
     __pycache__/ and *.pyc
     .nexora-secrets and any .env
   Also add lib/mediapipe/, which is 26 MB of somebody else's models.
   Those are state and downloads, not source. dashboard.html IS committed: it is the
   artifact we downloaded, it is one file, and the point of tracking it is being able to
   see that it changed when you replace it with a newer one.
3. git does not track empty directories, so put a .gitkeep in EVERY data subfolder, not
   just in data/. One at the top preserves data/ and nothing inside it, and the clone
   still crashes on its first write. Add !data/*/.gitkeep after the ignore lines, which
   only works because step 2 ignored the contents rather than the folders.
4. Commit, with a message that says what this is rather than "initial commit".
5. Show me git status is clean, that no database, journal or secret is tracked, and that
   every .gitkeep IS tracked. Then clone into /tmp and prove the clone is self contained:
   the paths in store.py are absolute, so a naive clone writes into the ORIGINAL data
   folder and the test passes without testing anything. Point HOME at the clone, or read
   the data directory from an environment variable with the old path as its default.
```

## Prompt 45

### Prompt 45 — Keep A Copy

```
Write ~/nexora/backup.sh and run it once.

- Snapshot ~/nexora/data, ~/nexora/dashboard.html and the editable files of every Hermes
  profile (SOUL.md, USER.md, MEMORY.md, skills). Not the session databases and not the caches. Leave out
  data/secrets.env too: it lives inside the folder you are copying, and a backup is the
  easiest place to leak a key from.
- Write it to ~/nexora-backups/<timestamp>/ using hard links against the previous
  snapshot, so twenty snapshots cost about as much as one.
- Put a restore.sh inside every snapshot that puts that snapshot back, so restoring
  never depends on remembering how.
- Keep the last 30 and delete older ones.
- Print what it wrote and how much new space it actually used.
- The database is live and in WAL mode, so copying the .db alone can catch it mid write.
  Use sqlite3's own backup, or copy the -wal and -shm with it.
- Add a cron entry that runs it nightly.
- This script is new, so commit it: prompt 44 ran before it existed and your repository is
  dirty until you do.

Then delete one file from data/docs, restore it from the snapshot, and show me it is
back.
```

## Prompt 46

### Prompt 46 — Preset Roles (optional)

```
Fill the role library that GET /api/workforce/library serves (the JSON file under
~/nexora/data/) with these fourteen roles. id | name | category | description:

research | Research | Core | Finds things out with live sources and says where each fact came from.
writer | Writer | Core | Writes anything a person will read, in the owner's voice, never an em dash.
developer | Developer | Core | Builds and maintains the fleet's tools, and proves it with real commands.
designer | Brand Designer | Creative | Visual direction, design briefs, layouts, image prompts, critique.
finance | Finance Assistant | Revenue | Budgets, invoices, expense categories, cash flow, subscription audits.
marketing | Marketing Strategist | Growth | Positioning, campaigns, funnels and launch plans with measurable goals.
product | Product Manager | Technical | Research synthesis, feature specs, prioritisation, roadmap trade-offs.
projects | Project Manager | Operations | Plans, milestones, owners, status reports and risk tracking.
recruiter | Recruiter | Operations | Job descriptions, screening, interview plans, onboarding checklists.
sales | Sales Development Rep | Revenue | Lead research, qualification, outreach drafts, follow-up sequences.
seo | SEO Specialist | Growth | Keyword research, on-page audits, content briefs, technical SEO checks.
social | Social Media Manager | Growth | Content calendars, platform-native posts, hooks, captions, replies.
support | Customer Support Lead | Operations | Ticket triage, reply drafts, help articles, escalating real problems.
video | Video Producer | Creative | Scripts, hooks, shot lists, B-roll plans, titles, thumbnails, show notes.

- Write each role's starting SOUL yourself, never by asking an agent to save it:
  "You are the <name> on <owner>'s agent crew.", then Your job (two or three lines),
  How you work (five to seven habits specific to the role) and Hard rules: no invented
  facts, numbers or sources; nothing sent, published, bought, deleted or signed without
  the owner's yes; never print a key; hand work to the right teammate; answer first.
- Use the owner's real name, not a placeholder. Keep every role already in the file.
- The endpoint returns them under "templates" with slug (the id), role (the name), short
  (the first word of the name) and directions (the SOUL).
- Create no agent.

Then reload Deploy agent and show me all fourteen under Pick a role.