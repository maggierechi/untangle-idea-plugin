# Changelog

Bump the version in `.claude-plugin/plugin.json` whenever a change affects how the research, verdict or drawings behave.

## 1.0.0

First release.

- One skill, `app-research`, started with `/start-app-research`. It writes no app code.
- Three stops: the brief, the verdict and the plan. Everything between them runs on its own.
- Four research agents work in parallel on users, competitors, science and UX. A fifth, `idea-critic`, argues against the idea before the verdict.
- Every fact is labelled Read, Snippet or Assumption.
- UX rules that keep the result from looking AI-made.
- The MVP is drawn as a grey wireframe first. The clickable prototype is made only on request.
