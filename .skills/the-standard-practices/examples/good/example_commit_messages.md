# Good Example: Commit Messages (FAIL/PASS Discipline)

## Pattern for TDD Commits

```
[TestName] -> FAIL
[TestName] -> PASS
```

The FAIL commit holds the test, written and verified red. The PASS commit holds the
implementation that turns that same test green, and is named after the same test.

---

## Foundation Service Add — Full Commit Sequence

### Step 0: Happy path

```
ShouldAddStudentAsync -> FAIL
```
*Test is written, run, verified to fail (no implementation yet). Committed.*

```
ShouldAddStudentAsync -> PASS
```
*Minimum implementation to pass `ShouldAddStudentAsync`. All tests pass. Committed.*

---

### Step 1: Null validation

```
ShouldThrowValidationExceptionOnAddIfStudentIsNullAndLogItAsync -> FAIL
```
*Null check test written and verified to fail. Committed.*

```
ShouldThrowValidationExceptionOnAddIfStudentIsNullAndLogItAsync -> PASS
```
*`ValidateStudentIsNotNull` added. Test passes. All tests pass. Committed.*

---

### Step 2: Invalid fields validation

```
ShouldThrowValidationExceptionOnAddIfStudentIsInvalidAndLogItAsync -> FAIL
```
*Invalid fields test written for Id, Name, CreatedDate, UpdatedDate. Verified to fail. Committed.*

```
ShouldThrowValidationExceptionOnAddIfStudentIsInvalidAndLogItAsync -> PASS
```
*Continuous validation for all fields added. All tests pass. Committed.*

---

### Step 3: Dependency validation (BadRequest)

```
ShouldThrowDependencyValidationExceptionOnAddIfBadRequestErrorOccursAndLogItAsync -> FAIL
```

```
ShouldThrowDependencyValidationExceptionOnAddIfBadRequestErrorOccursAndLogItAsync -> PASS
```

---

## Non-TDD Commit (PATCH)

```
PATCH: Fix null reference in student name formatter
```

No FAIL/PASS suffix for non-TDD patches.

---

## Infrastructure Commit

```
INFRA: Initial project setup — solution, projects, CI pipeline
```

---

## Rules Reminder

- Every `-> FAIL` commit must be preceded by running the test and seeing RED.
- Every `-> PASS` commit must be preceded by running the FULL suite and seeing GREEN.
- Never combine multiple tests in one FAIL commit.
- Never combine multiple implementation units in one PASS commit.
- Never write `[FAIL]:` or `[PASS]:` as a prefix. The test name leads, the outcome follows.
