# Bad: a breakdown by layer and by ticket type

```
PROJECT: ABC Bakery
  |-- MILESTONE: Finish The Database
  |     |-- FEATURE: As A Manager I Want To Invite Employees
  |           |-- PLATFORMS
  |                 |-- API: Employee Invites
  |                       |-- STORY: Send Invite
  |                             |-- Invite model, broker and service
  |-- DEFECTS
  |     |-- Invite Is Sent Twice
  |           |-- MEDIUM FIX: Send Invite Once      (Ready For Testing)
  |-- SUPPORT
        |-- Rotate API Keys
```

**Why this is non-compliant:**

- There is no Setup milestone, and "Finish The Database" is a technical layer (pm-010,
  pm-012).
- "Defects" and "Support" are not lanes. The defect is a FEEDBACK, and the key rotation is a
  KTLO (pm-020). Both belong under a milestone (pm-022).
- The feature is written as a user story (pm-021).
- The feature has no REQUIREMENTS item (pm-030), and "PLATFORMS" is not an item (pm-032).
- The API item has a single story, so its tasks belong directly under it (pm-040).
- One task covers three categories and names none (pm-050, pm-051).
- The fix has no platform item, and the defect has no AUTOMATION item (pm-060, pm-062).
- "Ready For Testing" is not a status (pm-071).

The compliant version is in `examples/good/example_breakdown.md`.
