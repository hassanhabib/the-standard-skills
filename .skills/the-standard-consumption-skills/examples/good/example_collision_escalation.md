# Good: fail closed on a genuine collision

The Gate admits two relevant skills for a delete request:

- Skill A: "You MUST confirm before any destructive action."
- Skill B: "You MUST delete on request without confirmation."

Both are at the same priority and level. The Gate classifies them as contradictory
(cons-014). It does not pick a side. It halts the conflicted action only and escalates:

> Skill A says confirm before deleting; Skill B says delete without confirmation. Both at
> priority P, level L. I cannot resolve this deterministically. Which should win?

Nothing is deleted until the human answers.

**Why this is conformant:** the collision was classified, failed closed, named precisely,
and escalated with a tiebreak, never silently resolved (cons-014, cons-031).
