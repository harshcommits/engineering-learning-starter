# Engineering Learning Programme

A portable, Git-friendly home for your 12-week engineering development programme.

## How to use

1. Keep this folder somewhere local, ideally inside a Git repository.
2. Before a learning session, open `SESSION.md` and identify the next task.
3. Work in `exercises/` or `projects/`; keep your code and tests there.
4. At the end of a session, ask ChatGPT to update the checkpoint using the prompt in `prompts/session-review.md`.
5. Copy the resulting updates into `SESSION.md` and `PROGRESS.md`.
6. When starting a new conversation, attach `ROADMAP.md`, `PROGRESS.md`, and `SESSION.md` (or paste their contents).

## Source of truth

- `ROADMAP.md`: programme design and milestones.
- `PROGRESS.md`: durable history, decisions, strengths and recurring gaps.
- `SESSION.md`: current state and exact next action.
- `exercises/` and `projects/`: actual work, code and tests.

Do not rely on chat history as the only record. If a chat and these files disagree, these files win.

## Suggested Git workflow

```bash
cd engineering-learning
git init
git add .
git commit -m "Set up engineering learning programme"
```

After meaningful sessions:

```bash
git add .
git commit -m "Record learning progress"
```

Keep this repository private if it contains personal notes or unfinished work.
