# Good: a developer's task and a tester's task side by side

| Step | `CONTROLLERS: POST Invite` | `ACCEPTANCE: Send And See Invite` |
|------|----------------------------|-----------------------------------|
| The contract is agreed | TO DO | TO DO |
| Both tasks are being built | IN PROGRESS | IN PROGRESS |
| The tests are built, the implementation is not | IN PROGRESS | BLOCKED |
| The implementation is finished | DONE | IN PROGRESS |
| The tests pass | DONE | DONE |

**Why this is compliant:**

- The tests start from the contract and do not wait for the implementation (pm-072).
- The test task is BLOCKED only after it has started (pm-073, pm-074).
- No status other than the four is used (pm-070).
