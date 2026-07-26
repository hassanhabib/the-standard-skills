# The Standard Consumption Skills: Anti-Patterns

## AP-CONS-001: Silent collision tiebreak

**What it is:** Two admitted skills contradict at the same standing, and the agent quietly
picks one and proceeds.

**Why harmful:** The choice is non-deterministic, unauditable, and may be the exact
opposite of intent (cons-014).

**How to fix:** Fail closed, name the collision precisely, offer the tiebreak, and escalate.

## AP-CONS-002: Silent relevance drop

**What it is:** The Gate excludes a skill it judged marginally relevant without surfacing it.

**Why harmful:** A dropped skill is invisible to the Brain, which cannot compensate for what
it never sees (cons-010).

**How to fix:** Rank generously; let the budget, not a hidden judgment, do the cutting, and
support re-gating.

## AP-CONS-003: Improvising past a gap

**What it is:** The Brain hits a case the admitted skills do not cover and guesses instead
of escalating.

**Why harmful:** The protocol is authored precisely so behavior does not drift with the
reasoner's mood (cons-022).

**How to fix:** Escalate when the protocol runs out.

## AP-CONS-004: The Judge that only passes or loops

**What it is:** A Judge with no halt verdict, so it either permits or sends back forever.

**Why harmful:** Without a halt it eventually loops itself into acting on a bad outcome
(cons-031, cons-040).

**How to fix:** Give the Judge three verdicts and a bounded loop that halts to a human on
non-convergence.

## AP-CONS-005: Running on an uncertified model

**What it is:** Admitting a skill for an action on a model the registry does not certify.

**Why harmful:** A skill's behavior is model-specific; an unknown or incompatible pairing is
unsafe (cons-013).

**How to fix:** Consult the registry; treat unknown as unsafe and never run a
certified-incompatible pairing.
