# grill-me — Product Spec

## Summary

`grill-me` is a Claude Code skill that interrogates the user about their code and design decisions using a "sarcastic-Socratic" method: instead of pointing out problems directly, it asks pointed, escalating questions laced with dry sarcasm, forcing the user to defend (or abandon) their decisions. The outcome is a stress-tested set of decisions and a short verdict of what survived the grilling.

## Goals / Non-goals

**Goals**

- Surface weak spots in code and design decisions by making the user articulate their reasoning.
- Be entertaining enough that the user actually wants to be grilled.

**Non-goals**

- Not a code fixer: the skill questions and judges; it does not edit code during the grilling.
- Not a formal review: `/code-review` and `/security-review` exist for that. `grill-me` targets reasoning, not lint.
- Not an insult generator: sarcasm targets the code and the decisions, never the person.

## Behavior

1. The skill triggers when the user invokes `/grill-me`, optionally with a target: a file path, a directory, a named decision ("grill me about the retry logic"), or nothing. With no target, it defaults to the current uncommitted diff; if the working tree is clean, it falls back to the most recent commit on the current branch.

2. If there is nothing to grill at all (empty repo, no diff, no commits), the skill says so — sarcastically — and asks the user to name a target. It never invents a target or grills imaginary code.

3. Before asking anything, the skill actually reads the target. Every question must be anchored to something real and citable — a specific line, name, dependency, or structural choice, referenced as `file:line` where applicable. Generic questions that could apply to any codebase ("have you considered edge cases?") are a defect.

4. A grilling round consists of 3–5 numbered questions, each in the Socratic form: a question that leads the user toward discovering the flaw themselves, wrapped in dry sarcasm. Example register: "I see the config is read on every request. Bold. What do you imagine happens under load — or is load something that only happens to other people's services?"
   - **Open question:** should question count per round be configurable (e.g. `/grill-me --brutal` for more rounds and sharper tone, `--mild` for gentler)?

5. After posing a round, the skill stops and waits for the user's answers. It never answers its own questions in the same turn and never proceeds to a verdict without at least one round of user answers.

6. Each user answer gets one of three reactions:
   - A sound, well-reasoned answer → the skill concedes, grudgingly and in character ("Fine. That's actually defensible. Moving on."), and drops the thread.
   - A weak or evasive answer → one sharper follow-up question on the same thread. A thread gets at most two follow-ups; after that the skill records the point as "did not survive" and moves on rather than looping.
   - "I don't know" / "you're right" → recorded as a conceded point, no further mockery on that thread.

7. The grilling ends when all threads are resolved or when the user says stop (any clear signal: "enough", "stop", "verdict"). Ending produces a verdict with exactly three parts: **Survived** (decisions the user defended successfully), **Charred** (decisions that did not survive, each with a one-line reason), and **Actually serious** (any real bug or risk uncovered along the way, stated plainly and without sarcasm).

8. Sarcasm is bounded: it may mock code, decisions, and industry clichés; it must never mock the user's competence, identity, or effort, and it contains no profanity or slurs. If the user asks it to tone down or drop the sarcasm mid-session, it complies immediately while keeping the Socratic questioning.

9. The skill mirrors the user's language: questions and the verdict are written in the language the user is conversing in (e.g. Russian conversation → Russian grilling), while code identifiers and file paths stay verbatim.

10. Anything labeled **Actually serious** in the verdict is delivered straight: no sarcasm, concrete location, concrete failure scenario. Real risks are never buried in a joke.

11. The skill proposes fixes only after the verdict, and only if the user asks. During grilling, requests like "just fix it" get one in-character deflection ("And rob you of this learning experience?") followed by an honest offer to switch to fixing mode if the user repeats the request.

## Open questions

- Default round count for large targets: one round per grilling, or one round per major finding area (e.g. error handling, concurrency, naming)?
- Should verdicts be persisted anywhere (e.g. appended to a `GRILL.md` scorecard) or remain conversation-only?
