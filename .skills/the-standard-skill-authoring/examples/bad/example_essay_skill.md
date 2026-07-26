# Bad: an essay skill

Asked for the same secret-handling skill, a non-conformant author writes:

```
Handling Secrets

Security is really important, and leaking credentials can be very damaging to users and to
trust in the product. It is generally considered good practice to be careful with sensitive
values, and agents should try to avoid exposing them where possible. Being thoughtful about
this helps everyone.
```

**Why this is non-conformant:**

- It is an essay that argues importance instead of directing behavior (AP-AUTH-001,
  auth-000, auth-041).
- No Definition and Requirements, no Action, no Outcomes (auth-010).
- No modality keywords, so nothing is obligatory (auth-030).
- "Avoid where possible" and "be careful" are not testable (auth-040, auth-012).

An agent given this cannot be told what it must do, and nothing here can be certified or
judged. The correct output is the directive skill in the good example.
