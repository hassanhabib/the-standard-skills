# The Standard Skill Authoring: Anti-Patterns

## AP-AUTH-001: The essay skill

**What it is:** A skill that argues why an approach is good instead of directing the agent
to do it.

**Why harmful:** Persuasion dilutes the directive and invites the agent to weigh whether to
obey (auth-000, auth-041).

**How to fix:** Delete the argument. State the behavior in the imperative.

## AP-AUTH-002: The god-skill

**What it is:** One skill that does four things (migrate, tune, back up, grant).

**Why harmful:** Four responsibilities, four blast radii, one certificate. It cannot be
certified or revoked cleanly (auth-020).

**How to fix:** Split it into single-responsibility skills.

## AP-AUTH-003: Unlabeled modality

**What it is:** Rules with no MUST, SHOULD, or MAY, so the agent cannot tell obligation from
option.

**Why harmful:** Ambiguity is exactly what a standard removes (auth-030).

**How to fix:** Put an RFC 2119 keyword on every rule.

## AP-AUTH-004: Untestable outcomes

**What it is:** Outcomes like "the user is satisfied" that cannot be observed.

**Why harmful:** An outcome that cannot be measured cannot be tested or judged (auth-012).

**How to fix:** Rewrite each outcome as an observable fact.

## AP-AUTH-005: Emitting without self-validation

**What it is:** Handing back a generated skill without running the checklist.

**Why harmful:** A skill that would fail structure or language validation is not done, and
the cost surfaces at runtime instead of authoring time (auth-050).

**How to fix:** Run the checklist; fix every failure; mark the result a draft pending review.
