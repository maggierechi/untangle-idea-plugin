# Changelog

Bump the version in `.claude-plugin/plugin.json` whenever a change affects how the research, verdict or drawings behave.

## 1.3.0

- Every generated file now credits the plugin: one line at the end of the documents, a small footer in the wireframe and a hidden comment in the prototype. Ask for it to be left out if you do not want it.
- Only `/untangle-idea` shows in the `/` menu. The `idea-untangler` skill behind it is hidden there, and works as before.

## 1.2.1

- Renamed from App Research Plugin to Untangle Idea. The command is now `/untangle-idea`.

## 1.1.0

- Added `financial-researcher`: how the app could earn money, and a rough yearly revenue hypothesis built on the user estimate.
- Added `reach-researcher`: how people would find the app, and a plan for the first 100 users.
- Added `idea-champion`: the strongest honest case for the idea. It runs at the same time as `idea-critic`, and neither sees the other's answer.
- The verdict now includes the money, how to reach people, and both sides.
- `science-researcher` also covers privacy and law.

## 1.0.0

First release.

- One skill, `app-research`, started with `/start-app-research`. It writes no app code.
- Three stops: the brief, the verdict and the plan. Everything between them runs on its own.
- Four research agents work in parallel on users, competitors, science and UX. A fifth, `idea-critic`, argues against the idea before the verdict.
- Every fact is labelled Read, Snippet or Assumption.
- UX rules that keep the result from looking AI-made.
- The MVP is drawn as a grey wireframe first. The clickable prototype is made only on request.
