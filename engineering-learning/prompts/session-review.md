# Reusable prompts

## End-of-session checkpoint update

Copy this into ChatGPT at the end of a learning session:

> Update my engineering-learning checkpoint based on this session. Produce complete replacement contents for `SESSION.md` and any necessary additions to `PROGRESS.md`.
>
> Record:
> - What I completed (distinguish completed from attempted)
> - Important reasoning and design decisions
> - Bugs, misconceptions, and how they were diagnosed
> - Tests written and gaps remaining
> - Feedback and capability evidence
> - The precise next task, including a useful stopping condition
>
> Preserve prior durable history. Do not invent scores, completion, or understanding. Keep `SESSION.md` concise and operational. Keep `PROGRESS.md` chronological.

## Start a fresh conversation

> Continue my 12-week engineering learning programme. The attached `ROADMAP.md`, `PROGRESS.md`, and `SESSION.md` are the source of truth. Read them before proposing work. Resume from the exact next task; don't repeat completed material unless a quick diagnostic shows it's needed. Act as a rigorous technical mentor: hints before solutions, independent implementation, direct feedback, and a sustainable workload.

## Ask for a hint

> Don't give me the solution yet. Ask one question or give one graduated hint that helps me make progress while preserving the learning value.

## Request a code review

> Review this as production-minded Go code. Be specific about correctness, edge cases, API design, error handling, concurrency safety if relevant, complexity, readability, and test coverage. Separate blockers from improvements. Don't rewrite the whole implementation unless I ask.

## Timed exercise review

> Review my performance as a timed assessment. Evaluate requirement understanding, prioritisation, implementation, debugging discipline, test strategy, and time allocation. Distinguish what the evidence shows from what you cannot know. Identify the single highest-value change for the next attempt.
