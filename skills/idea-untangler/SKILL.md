---
name: idea-untangler
description: >-
  Takes a rough app idea from messy description to MVP wireframe. Untangles
  the idea into a brief, researches users, competitors, scientific evidence,
  UX, how people would find it and how it could earn money, hears the case for and against it, gives a
  go / test first / drop verdict, plans
  the MVP and draws a wireframe. Builds a clickable prototype only when asked.
  Use when someone has a new app idea, asks whether an app could work, who
  would use it or how many, how it could make money, or wants an MVP plan for something with no
  designs yet. Not for adding a feature to an existing app. Writes no app code.
user-invocable: false
---

# Untangle Idea

The person has an idea in their head, not a specification. Do the work for them and stop only where their judgement is needed.

## The steps

Read only the file for the step you are in.

| Step | Read | Ends with |
|------|------|-----------|
| 1. Untangle | [untangle.md](untangle.md) | **Stop 1:** they OK the brief |
| 2. Research | [research.md](research.md) | Runs on into step 3 |
| 3. Verdict | [verdict.md](verdict.md) | **Stop 2:** they choose go, test first or drop |
| 4. Plan | [plan.md](plan.md) | **Stop 3:** they OK the plan |
| 5. Wireframe | [wireframe.md](wireframe.md) | They see the MVP and give feedback |
| 6. Prototype | [prototype.md](prototype.md) | Only when they ask for it |

Continue from the **Status** in `concept.md` if one exists for this idea:

| Status | Next step |
|--------|-----------|
| `untangling` | 1 |
| `brief agreed` | 2 |
| `researched` | 3 |
| `go` | 4 |
| `test first` | Ask for the test result, then return to 3 |
| `plan agreed` | 5 |
| `wireframe` | Feedback on the wireframe, or 6 if they ask |
| `prototype` | Feedback on the prototype |
| `dropped` | Ask what changed, then 1 |

## Shared rules

1. **Exactly three stops.** At a stop, end the turn and wait. A stop is passed only by a clear yes. If the reply changes something, update the file, show what changed and ask again. Between stops, do not ask anything: make a sensible choice and write it down as an assumption.
2. **Never run ahead.** No research before the brief is agreed, no wireframe before the plan is agreed, no prototype until they ask.
3. **Honest beats encouraging.** A clear "drop it" is a good result. Do not soften bad news or invent good news.
4. **Show where every fact comes from.** Label each one:
   - **Read:** you opened the page and it says so. Link it.
   - **Snippet:** you saw it only in search results. Link it.
   - **Assumption:** your own estimate. Say what it is based on.

   Never invent a source, a quote, a rating or a number. "Not found" is a valid answer.
5. **Plain language.** Short sentences and everyday words. Explain any business, design or science term the first time, or leave it out.
6. **How to ask.** Use the question picker (AskUserQuestion) where there are clear choices, with your suggestion first. Always leave room for an answer in their own words.
7. **Any app, any platform.** Do not assume a platform, a business model or a country. No product names or details from a real project in this skill.

## Files

One folder per idea. Use `docs/concept/` when the current folder is already this app's repo, otherwise `concepts/<idea-slug>/`.

| File | Holds |
|------|-------|
| `concept.md` | Status, brief, verdict and plan, from [templates/concept.md](templates/concept.md). The source of truth |
| `research.md` | Full findings with their sources |
| `wireframe.html` | The MVP wireframe |
| `prototype.html` | The clickable version, once asked for |

With `concepts/`, also keep `concepts/README.md`: one table row per idea with its name, status, verdict and next step, so several ideas can be compared at a glance.

**Credit.** End `concept.md`, `research.md` and `concepts/README.md` with this line, once per file:

`_Generated using the [Untangle Idea plugin](https://github.com/maggierechi/untangle-idea-plugin)._`

The HTML templates already carry it: as a small footer in the wireframe, and as a hidden comment in the prototype so it never looks like part of the app. Keep it when you replace the samples. If the person does not want it, leave it out of every file and do not bring it up again.

Update the files as you go, not at the end. If the session runs in the cloud and the folder is not in a repo, say at the first stop that the files will be lost unless they are saved. Commit or push only when the person says so, and if the repo is public, tell them their idea and research will be public too.
