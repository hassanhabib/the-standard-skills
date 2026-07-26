# The Standard Skill Authoring: Validation Checklist

Run this over any authored skill before emitting it. Each item is binary: PASS or FAIL.

## STRUCTURE

- [ ] **auth-010** The skill has Definition and Requirements, Action, and Outcomes.
- [ ] **auth-011** Definition and Requirements states why it exists, what it is, and what it needs.
- [ ] **auth-012** Every outcome is measurable and observable.

## SCOPE AND SUPREMACY

- [ ] **auth-020** The skill has exactly one responsibility.
- [ ] **auth-021** No rule conflicts with the ethical skill.

## MODALITY

- [ ] **auth-030** Every rule carries an RFC 2119 keyword; none is unlabeled.

## LANGUAGE

- [ ] **auth-040** The Action is second-person, imperative, precise, and testable.
- [ ] **auth-041** No persuasion; any rationale is minimal and enabling.
- [ ] **auth-042** One name per concept, used consistently.
- [ ] **auth-043** No sentence two agents could act on differently.

## VALIDATION

- [ ] **auth-050** The draft was self-validated before emitting.
- [ ] **auth-051** The result is marked a draft pending review, with domain-qualified review
  required for high-stakes domains.

## RESULT

**Overall: PASS only when every row is PASS. Do not emit a skill that is not all PASS.**
