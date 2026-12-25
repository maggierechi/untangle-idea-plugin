# App Research Plugin

A Claude Code plugin for people with more app ideas than time. Explain an idea in your own words, as messy as it comes. It untangles the idea, researches whether it could work, tells you honestly, then plans the MVP and draws its wireframe.

It never writes app code.

One command: `/start-app-research`.

## Why

Every new idea needs the same work before the first line of code: who is it for, who already does it, does it make sense, how many people could want it, what goes in the first version. Doing that by hand for each idea is slow, so it gets skipped, and weak ideas get built.

This plugin does the repeated work and leaves you the three decisions that matter.

## How it works

```mermaid
flowchart TD
  IDEA["/start-app-research<br/>your idea, in your words"] --> BRIEF["Untangle<br/>a short brief"]
  BRIEF --> S1{{"Stop 1<br/>Is this what you mean?"}}
  S1 --> U["user-researcher"] & C["competitor-researcher"] & S["science-researcher"] & X["ux-researcher"]
  U & C & S & X --> K["idea-critic<br/>argues against it"]
  K --> S2{{"Stop 2<br/>Go, test first or drop?"}}
  S2 -- "go" --> PLAN["MVP plan"]
  PLAN --> S3{{"Stop 3<br/>Is this the right MVP?"}}
  S3 --> W["Wireframe"]
  W -. "only when you ask" .-> P["Clickable prototype"]
```

## What you get

| Step | Result |
|------|--------|
| Untangle | The problem, the one thing the app must do well, and the extra ideas saved for later |
| Research | Users and how many there could be, competitors and their complaints, what the science supports, UX findings |
| Verdict | Go, test first or drop, with the biggest risk and the cheapest way to test it |
| Plan | What is in the MVP, its screens, the look, and the build order |
| Wireframe | Every MVP screen on one page, in grey, with real words |
| Prototype | A version you can tap through on your phone, once you ask for it |

Files are saved in `concepts/<idea>/`, or in `docs/concept/` inside an app's own repo. `concepts/README.md` lists all your ideas with their verdicts, so you can compare them.

## What it is careful about

- **Sources.** Every fact is labelled **Read** (the page was opened), **Snippet** (seen only in search results) or **Assumption**.
- **Numbers.** The number of possible users is a low, likely and high estimate with its steps shown. It is not a forecast.
- **Bad news.** One agent's only job is to argue against the idea.
- **Looking AI-made.** The look has to come from the app's own subject, and [ux-rules.md](skills/app-research/ux-rules.md) lists what to avoid.

It is desk research. It does not replace talking to real users, and health, legal or financial claims still need a professional.

## Install

```text
/plugin marketplace add maggierechi/app-research-plugin
/plugin install app-research-plugin@app-research-plugin
```

Needs web search. Results are better when Claude can also open web pages.

## What's inside

| Path | Role |
|------|------|
| `commands/start-app-research.md` | Entry point |
| `skills/app-research/SKILL.md` | The steps, the three stops and the shared rules |
| `skills/app-research/*.md` | One file per step, plus the UX rules |
| `skills/app-research/templates/` | Concept file, wireframe and prototype |
| `agents/` | Four researchers and the critic |

## Related

- [Product Build Copilot](https://github.com/maggierechi/product-build-copilot) interviews a feature for gaps and writes its spec.
- [App Build Copilot](https://github.com/maggierechi/app-build-copilot) builds Android screens from Figma and an agreed spec.

## Contributing

Change behavior in one place only: shared rules in `SKILL.md`, steps in their own files, what each researcher looks for in `agents/`. Bump the version and add a line to [CHANGELOG.md](CHANGELOG.md).
