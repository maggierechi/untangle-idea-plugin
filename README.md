# App Research Plugin

A Claude Code plugin for people with more app ideas than time. Explain an idea in your own words, as messy as it comes. It untangles the idea, researches whether it could work, tells you honestly, then plans the MVP and draws its wireframe.

It never writes app code.

One command: `/start-app-research`.

## Why

Every new idea needs the same work before the first line of code: who is it for, who already does it, does it make sense, how many people could want it, what goes in the first version. Doing that by hand for each idea is slow, so it gets skipped, and weak ideas get built.

This plugin does the repeated work and leaves you the three decisions that matter.

## How it works

```mermaid
flowchart LR
  subgraph Entry["Entry"]
    C["/start-app-research<br/>your idea, in your words"]
  end

  R{"SKILL.md<br/>Check status"}

  subgraph Steps["Steps"]
    UNT["1. untangle.md<br/>plays it back, asks questions"]
    RES["2. research.md<br/>starts six agents"]
    VER["3. verdict.md<br/>go, test first or drop"]
    PLAN["4. plan.md<br/>MVP and its screens"]
    WIRE["5. wireframe.md<br/>every screen, in grey"]
    PROTO["6. prototype.md<br/>clickable version"]
  end

  subgraph Agents["Agents"]
    TEAM["user-researcher<br/>competitor-researcher<br/>science-researcher<br/>ux-researcher<br/>reach-researcher"]
    FIN["financial-researcher"]
    SIDES["idea-champion<br/>idea-critic"]
  end

  subgraph Folder["Your idea's folder"]
    B[("concept.md<br/>brief")]
    FIND[("research.md")]
    V[("concept.md<br/>verdict")]
    P[("concept.md<br/>plan")]
    WF[("wireframe.html")]
    PF[("prototype.html")]
  end

  C --> R
  R -- "new idea" --> UNT
  R -- "brief agreed" --> RES
  R -- "researched" --> VER
  R -- "go" --> PLAN
  R -- "plan agreed" --> WIRE
  R -. "you ask for it" .-> PROTO
  RES -- "runs at once" --> TEAM
  TEAM -- "numbers, prices" --> FIN
  VER -- "for and against" --> SIDES
  UNT -- "writes" --> B
  TEAM -- "findings" --> FIND
  FIN -- "revenue" --> FIND
  SIDES -- "verdict" --> V
  PLAN -- "writes" --> P
  WIRE -- "writes" --> WF
  PROTO -- "writes" --> PF
```

The **Status** in `concept.md` keeps the steps connected: nothing is researched until you agree the brief, and nothing is drawn until you agree the plan.

It stops for you three times: to agree the brief, to choose go, test first or drop, and to agree the plan.

## The parts

Three kinds of parts, each with one job:

- **Command:** the button you press. It only starts the skill.
- **Skill:** the project manager. It talks to you, decides what happens next and writes the files.
- **Agents:** the specialists. Each one gets the brief, works separately and reports back to the skill. They never talk to you.

### The agents

| Agent | Question it answers | Runs |
|-------|---------------------|------|
| `user-researcher` | Who are they, is the problem real, and how many could use it? | Step 2 |
| `competitor-researcher` | What exists already, and what do people complain about? | Step 2 |
| `science-researcher` | Do studies support the way this app is meant to help? | Step 2 |
| `ux-researcher` | What works, what annoys people, and what could it feel like? | Step 2 |
| `reach-researcher` | How would people find it, and where do the first 100 users come from? | Step 2 |
| `financial-researcher` | How could it earn money, and roughly how much a year? | Step 2, after the other five |
| `idea-champion` | Why would this work? | Step 3, after the research |
| `idea-critic` | Why would this fail? | Step 3, at the same time as the champion |

### Who writes what

| File | Written in | Holds |
|------|------------|-------|
| `concept.md` | Steps 1, 3 and 4 | Status, brief, verdict and plan. The skill reads the status to continue where you left off |
| `research.md` | Step 2 | Everything the six researchers found, with sources |
| `wireframe.html` | Step 5 | Every MVP screen, in grey |
| `prototype.html` | Step 6 | The clickable version |

## What you get

| Step | Result |
|------|--------|
| Untangle | The problem, the one thing the app must do well, and the extra ideas saved for later |
| Research | Users and how many there could be, competitors and their complaints, what the science supports, UX findings, how people would find it, and how it could earn money |
| Verdict | Go, test first or drop, with the case for and against it, the biggest risk and the cheapest way to test it |
| Plan | What is in the MVP, its screens, the look, and the build order |
| Wireframe | Every MVP screen on one page, in grey, with real words |
| Prototype | A version you can tap through on your phone, once you ask for it |

Files are saved in `concepts/<idea>/`, or in `docs/concept/` inside an app's own repo. `concepts/README.md` lists all your ideas with their verdicts, so you can compare them.

## What it is careful about

- **Sources.** Every fact is labelled **Read** (the page was opened), **Snippet** (seen only in search results) or **Assumption**.
- **Numbers.** The number of possible users is a low, likely and high estimate with its steps shown. The revenue is a hypothesis built on the same numbers. Neither is a forecast.
- **Bad news.** One agent's only job is to argue against the idea. Another argues for it, and neither sees the other's answer.
- **Looking AI-made.** The look has to come from the app's own subject, and [ux-rules.md](skills/app-research/ux-rules.md) lists what to avoid.

It is desk research. It does not replace talking to real users, and health, legal or financial decisions still need a professional.

## Install

In Claude Code in a terminal, run these one at a time:

```text
/plugin marketplace add maggierechi/app-research-plugin
/plugin install app-research-plugin@app-research-plugin
```

`/plugin` is not available in cloud chats. There, add the plugin to your Claude account and start a new chat.

Needs web search. Results are better when Claude can also open web pages.

## What's inside

```text
app-research-plugin/
├── .claude-plugin/              name, version and install listing
├── commands/
│   └── start-app-research.md    the command
├── skills/app-research/
│   ├── SKILL.md                 the order, the stops and the shared rules
│   ├── untangle.md … prototype.md   one guide per step
│   ├── ux-rules.md              how to avoid an AI-looking app
│   └── templates/               concept, wireframe and prototype
└── agents/                      six researchers, the champion and the critic
```

## Related

- [Product Build Copilot](https://github.com/maggierechi/product-build-copilot) interviews a feature for gaps and writes its spec.
- [App Build Copilot](https://github.com/maggierechi/app-build-copilot) builds Android screens from Figma and an agreed spec.

## Contributing

Change behavior in one place only: shared rules in `SKILL.md`, steps in their own files, what each researcher looks for in `agents/`. Bump the version and add a line to [CHANGELOG.md](CHANGELOG.md).
