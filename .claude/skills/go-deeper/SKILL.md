---
name: go-deeper
description: Turn a prompt into a DEEPER version of itself, not a bigger one. Use when the user says "go deeper", "/go-deeper", or asks for the expert / professional-grade version of a task. Says what a top professional would do that the prompt doesn't ask for, the rawest source material they'd start from, their methods and tools, and what independent check would show the result is right, then rewrites the prompt to ask for exactly that.
argument-hint: "[the prompt or task to deepen — defaults to the most recent request]"
---

# Go deeper

The user wants a **deeper** version of a task, not a **bigger** one. Depth means
closer to the source, sharper method, and a check on the result that doesn't
depend on you or the user. It does **not** mean more sections, more deliverables,
more scope, or more words.

## Input

- If arguments were passed, they are the prompt to deepen.
- Otherwise use the user's most recent substantive request in this conversation.
- If neither exists, ask for the prompt in one line and stop.

Work out the **field** the task belongs to (e.g. "game balance design",
"Postgres security", "clinical nutrition writing"). Be specific: a top
professional is a top professional *in something*. If the task spans fields,
pick the one whose judgment matters most and say so.

If you're working in a codebase or have files available, ground the answers in
what's actually there: name the real files, tables, logs or data that count as
raw material, not generic ones.

## Before rewriting, answer these four, in order

### 1. What a top professional would do that the prompt doesn't ask for
Name the 2–4 moves a top practitioner in this field would make by reflex that
the prompt leaves out. These should be the habits that separate expert work from
competent work (stating the hypothesis first, defining the failure case, checking
the base rate, reading the original, separating measurement from judgment, and
so on), not extra features. For each one, say in a clause why it matters *here*.

### 2. The rawest material they'd start from
Name the primary source they'd go to instead of what's already been digested for
the user: the raw data, logs, source code, original paper, spec, transcript,
measurements, or first-hand observation, rather than summaries, dashboards,
docs-about-the-thing, memory, or an earlier write-up. Say what the digested
version the user is leaning on now loses or hides.

### 3. The specific methods and tools
Name concrete methods (a named technique, protocol, statistical test, analysis
framework, review procedure) and concrete tools (software, instruments, commands,
datasets). Use real names. No "best practices", "a rigorous approach" or
"industry-standard tools".

### 4. What, other than you or the user, would show the result is right
Name an external check whose verdict doesn't depend on either of you agreeing:
a test that can fail, a measurement against ground truth, a reproduction from
scratch, a differential against a known-good baseline, a domain expert's review,
real users' behaviour, a regulator's standard, a market outcome. Say what result
would show the work is **wrong**. A check that can't come back negative doesn't
count.

## Then rewrite the prompt

Write a rewritten prompt that asks for **exactly** what the four answers point
to. Rules:

- **Same scope, more depth.** If the rewrite is meaningfully longer *in
  deliverables* than the original, cut it back. Every added line should be a
  method, a source, or a check, not a new output.
- Name the raw material it should start from (answer 2).
- Name the methods and tools to use (answer 3).
- Build in the expert moves (answer 1) as instructions, not as aspirations.
- End with the acceptance check (answer 4): what has to be true, as judged
  by something outside the conversation, before the work counts as done, and
  what result would count as failure.
- Write it in the user's voice, ready to paste or run as-is.

## Output format

```
**Field:** <field>

**1. What a top professional would do that you're not asking for**
- ...

**2. Rawest material**
- Start from: ...
- Instead of: ... (which loses ...)

**3. Methods and tools**
- ...

**4. What would show it's right (besides us)**
- Check: ...
- It's wrong if: ...

**Rewritten prompt**
> ...
```

Keep the four answers tight: a few bullets each, no preamble. Do **not** start
doing the task itself. Stop after the rewritten prompt. Offer to run it in one
line if it's something you can do here.
