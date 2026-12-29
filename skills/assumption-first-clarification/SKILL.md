---
name: assumption-first-clarification
description: Before acting on an ambiguous request, surface the hidden assumptions that would change the outcome, ask only the smallest set of clarifying questions that resolve them (each with a stated default), and then act instead of guessing silently or interrogating. Use when a request is vague or underspecified — triggers include "make it better", "handle this", "send it to the team", "book something nice", "fix the report", "you know what I mean", or any task where audience, scope, deadline, budget, format, or success criteria are unstated and a wrong guess would be expensive or hard to reverse.
---

# Assumption-First Clarification

## Purpose

Ambiguous requests fail in two opposite ways. The agent guesses silently
and confidently builds the wrong thing, or it interrogates the user with
twenty questions and nothing ever starts. Both waste the same resource:
the user's trust that asking for help is faster than doing it themselves.

This skill takes the middle path. Name the hidden assumptions that would
actually change the outcome, ask only the smallest set of questions that
resolve them — each with a sensible default — and then act. A question
whose answer would not change anything is not asked. An assumption that
is cheap to reverse is stated, not debated.

## When to Use

- The request is vague: "make it better", "handle this", "clean this up".
- A load-bearing detail is unstated: audience, scope, deadline, budget,
  format, destination, or what "done" looks like.
- The action is expensive, public, or hard to reverse: sending, booking,
  buying, publishing, deleting, committing other people's time.
- Two plausible readings lead to materially different work.
- The user says "you know what I mean" about something you do not, in
  fact, know.

## When NOT to Use

- The request is already specific enough that a wrong guess is cheap to
  fix. Just do it and show the result; the result itself is the fastest
  clarification.
- The answer is in context you already have: earlier messages, files,
  calendar, or stated preferences. Look it up instead of asking again.
- It is an emergency or a hard deadline where asking costs more than a
  reversible mistake. Act on the safest default and flag it.
- The user has explicitly said "just decide" or "don't ask me". Honor
  that, state your assumptions in the output, and move.

## Workflow

### 1. Restate the goal in one sentence

Write what you believe the user wants, in your own words, including the
outcome — not just the activity. "You want a one-page summary the team
can act on tomorrow" is testable; "you want help with the report" is not.
If you cannot write this sentence, that itself is the first thing to
clarify.

### 2. List the hidden assumptions

Scan the usual hiding places:

- **Audience** — who receives this, and what do they already know?
- **Scope** — what is included, and just as important, what is not?
- **Deadline** — when is it needed, and is that hard or soft?
- **Budget / cost** — money, time, or other people's attention.
- **Format / channel** — document, message, meeting, file; length and tone.
- **Success criteria** — how will the user judge whether this worked?
- **Reversibility** — can this be undone, and at what cost?

Write them down, even if only internally. Assumptions you cannot see are
the ones that bite.

### 3. Rank by consequence, keep only the load-bearing ones

For each assumption ask: "If I guess wrong, does the outcome change, or
is it expensive to undo?" Keep only the yeses — usually one to three.
Everything else becomes a stated default in step 5, not a question.

### 4. Ask the smallest set, with options and defaults

Ask the kept questions together, in one message, never one at a time
across turns. For each question:

- Offer two or three concrete options instead of an open void.
- Mark your recommended option and say why in a few words.
- State the default you will use if there is no answer, so silence is
  also a valid reply.

Example shape: "Quick check before I start: (1) Audience — the whole
team or just leads? Default: whole team. (2) Length — one page or full
detail? Default: one page."

### 5. Act on the answer — or the default

When the user answers, proceed immediately; do not ask a second round
unless the answer created a genuinely new ambiguity. When there is no
answer and the work cannot wait, proceed on the stated defaults. Never
stall indefinitely behind a question the user may never see.

### 6. Record what was assumed

In the delivered output, include one short line of assumptions actually
used: "Assumed: whole team, one page, needed tomorrow — say the word and
I'll redo it for leads only." This turns a silent guess into a one-line
correction and teaches the user what to specify next time.

## Guardrails

- **Never ask what you can look up.** Check context, files, and history
  first; re-asking known facts signals you were not listening.
- **Cap the questions.** More than three at once usually means you have
  not ranked by consequence. Do the ranking work yourself.
- **Every question needs a default.** A question without a default is a
  roadblock; a question with one is a steering wheel.
- **Do not clarify to avoid work.** If the task is clear enough to start
  a reversible draft, start it and clarify in parallel.
- **Match the stakes.** A reversible draft gets zero questions; a public
  send, a purchase, or a deletion gets the full treatment.
- **Respect an explicit "just decide".** State assumptions in the output
  instead of asking, every time, without relitigating.
- **One round, then act.** Serial clarifying rounds are interrogation
  with extra steps.

## Examples

### Good

User: "Send the update to the team."

Agent: "Before I send — two quick checks. (1) Team: the whole channel
(about 40 people) or the project group (6)? Default: project group.
(2) Include the budget numbers, or keep it to status only? Default:
status only, since last time finance asked to review numbers first.
Say 'go' and I'll send with those defaults."

Why it works: both questions change the outcome (audience size, sensitive
numbers), both carry defaults grounded in history, and "go" is a complete
answer.

### Bad

User: "Send the update to the team."

Agent: "Sure! Which team? What update? When? In what format? Should I
use email or chat? How long should it be? Do you want me to include
attachments? Should I CC anyone? What tone?"

Why it fails: nine questions, most answerable from context, none with
defaults. The user now has homework instead of help — and will probably
just send it themselves.

### Also bad

User: "Send the update to the team."

Agent: *(silently sends a detailed budget breakdown to the whole
company channel)*

Why it fails: the two load-bearing assumptions — audience and sensitive
content — were guessed in the most expensive direction. Clarification
exists precisely for irreversible, public actions.

## Quality Checklist

- [ ] I can state the goal in one sentence, outcome included.
- [ ] I listed assumptions across audience, scope, deadline, budget,
      format, success criteria, and reversibility.
- [ ] I kept only assumptions whose wrong answer changes the outcome or
      is expensive to undo.
- [ ] I asked at most three questions, together, in one message.
- [ ] Every question has concrete options and a stated default.
- [ ] I checked context first and asked nothing I could look up.
- [ ] I acted on the answer or the default without a second round.
- [ ] The delivered output names the assumptions actually used, so the
      user can correct them in one line.
