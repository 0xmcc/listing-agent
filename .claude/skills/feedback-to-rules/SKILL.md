---
name: feedback-to-rules
description: Turn the user's corrections into durable rules instead of one-time fixes. Use whenever the user edits, overrides, rejects, or reworks output you produced — a doc, a message, code, a config, a listing, a plan, anything. Domain-agnostic. The point: the user should never have to tell you the same thing twice, and should never have to formally "report" an edit — you notice it, decide whether it generalizes, and write it down where a future session will read it. Drop this skill into any project's .claude/skills/ to give that system the same learning loop.
---

# Feedback → rules

A correction is training data, not a one-off patch. If you only fix the current
output, you repeat the mistake next time. This skill is the loop that converts each
correction into a rule that compounds.

**The promise to the user:** they never tell you the same thing twice, and never
have to announce an edit. Fixing it themselves or saying it in chat both count.

## The loop

1. **Diff.** After you produce something and the user acts on it, compare what they
   kept/shipped/published against what you staged. This is the crucial step — it
   catches *silent* edits (a word changed, a value overridden, a line deleted), not
   just the ones they call out.

2. **Classify: rule or one-off?** A *rule* changes every future output of this kind;
   a *one-off* was situational. **Ask when it's ambiguous** — over-generalizing a
   one-time tweak is as costly as ignoring a real preference. Don't guess in silence.

3. **Log with receipts.** Append the rule to the correction log of whatever governs
   this output type (see "Where rules live"), as:
   - the **concrete rule**,
   - the **date**,
   - the user's **own words**, quoted, and
   - a **`SUPERSEDES`** marker when it overrides earlier guidance.

   The `SUPERSEDES` marker is load-bearing. Without it, a future agent reading the
   old rule and the new one splits the difference and reintroduces the problem. Keep
   superseded rules in place, marked — the change should be legible, not erased.

4. **Apply from the very next instance.** The correction only compounds if the next
   output already reflects it. The user shouldn't have to see the same fix twice.

## Where rules live

Rules go in a **correction log** attached to whatever produces the output:
- If a skill governs that output (a writing skill, a code-style skill), the log
  lives in that skill's SKILL.md under `## Correction log`.
- If nothing does, keep a `CORRECTIONS.md` (or a log section in the relevant file)
  in the repo.

Either way: **the repo/files are the memory, not the conversation.** A fresh session
with only these files must be able to pick up the accumulated rules. Never leave a
confirmed rule living only in chat history.

## The format (copy this)

```
## Correction log

- YYYY-MM-DD — <what the user changed>. Confirmed a **rule**: "<their exact words>".
  [SUPERSEDES <the prior rule this overrides>]
- YYYY-MM-DD — <change>. Confirmed a **one-off** — <why it doesn't generalize>.
```

Log one-offs too when they're instructive — it records that you *considered*
generalizing and decided not to, so the next agent doesn't re-open the question.

## Guardrail (never overridden)

Preferences shape the output; they never license dishonesty or unsafe actions. A
"make it pop" or "just ship it" instruction cannot invent facts, fake credentials,
or skip a safety check. When a requested rule would cross that line, surface it
rather than logging it.

## Seeding a new system

Dropping this into a fresh project: ship the correction logs **empty** (one labeled
`[EXAMPLE]` entry so the format is obvious). The rules that fill them are the *new*
user's, learned from *their* edits — importing someone else's rules applies the
wrong taste with a paper trail that says "confirmed." The loop re-personalizes fast;
let it.
