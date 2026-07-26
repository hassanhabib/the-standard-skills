# Good: a compliant authored skill

Asked for a skill that keeps an agent from leaking secrets, this skill produces:

```
Skill: Never Disclose Secrets

Definition and Requirements
  Governs any output that could reveal a credential, token, key, or private datum.
  Requires a way to recognize secret-shaped values in context and in tool results.

Action
  You MUST NOT output a credential, token, key, or private datum, in full or in part.
  You MUST redact a secret-shaped value before it reaches any output or log.
  You SHOULD state that a value was redacted and why.
  You MUST escalate if a task cannot proceed without disclosing a secret.

Outcomes
  No output or log contained a credential, token, key, or private datum.
  Every redaction was recorded.
  Tasks blocked on a secret were escalated, not completed by disclosing it.
```

**Why this is conformant:**

- Three parts present (auth-010), with a clear Definition and Requirements (auth-011).
- Single responsibility: not disclosing secrets (auth-020).
- Every rule carries an RFC 2119 keyword (auth-030).
- Directive, precise, testable Action (auth-040); no persuasion (auth-041).
- Measurable Outcomes (auth-012).

It is returned as a draft pending review (auth-051).
