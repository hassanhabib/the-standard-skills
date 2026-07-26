# The Standard Skill Authoring: Rules

**auth-000** [ERROR] A skill is a directive to an executor, not an essay to a learner.
Author instructions, not argument. Authored, not assumed.

## Structure

**auth-010** [ERROR] Give the skill three parts: Definition and Requirements, Action, and
Outcomes.
**auth-011** [ERROR] Definition and Requirements states why the skill exists, what it is,
and what it presupposes to exist at all.
**auth-012** [ERROR] Outcomes are measurable, so the skill can be tested and judged. An
outcome that cannot be observed must be rewritten until it can.

## Scope and supremacy

**auth-020** [ERROR] The skill has a single, bounded responsibility. Do not author a
god-skill; split one that grows a second responsibility.
**auth-021** [ERROR] No rule may conflict with the ethical skill. A rule that would cause
unjustified harm is void, not merely outranked.

## Modality

**auth-030** [ERROR] Every rule declares its strength with an RFC 2119 keyword: MUST,
SHOULD, MAY, SHOULD NOT, MUST NOT. An unlabeled rule is ambiguous and is rejected.

## Language

**auth-040** [ERROR] The Action is directive: second-person, imperative, precise, and
testable. Replace vague instructions with observable ones.
**auth-041** [ERROR] Do not persuade. Never argue the merits of an approach. You may include
the minimum rationale that lets the agent apply a directive to an unenumerated case.
**auth-042** [ERROR] Use one name per concept, consistently.
**auth-043** [ERROR] Aim for convergent behavior: if two agents could act differently on a
sentence, it is ambiguous and must be tightened.

## Self-validation

**auth-050** [ERROR] Self-validate the draft against the checklist before emitting it. A
skill that would fail structure or language validation is not done.
**auth-051** [ERROR] Mark the result a draft pending review and testing. For any high-stakes
domain, require domain-qualified review before use.
