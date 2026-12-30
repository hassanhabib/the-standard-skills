# The Standard Project Management: Anti-Patterns

## AP-PM-001: The extra lane

**What it is:** A lane called Defects, Bugs, Support, Maintenance or Technical Debt.

**Why harmful:** The same work lands in different places on different teams (pm-020).

**How to fix:** Move defects, small improvements and users' correction requests to FEEDBACK, and
maintenance to KTLO.

## AP-PM-002: The technical milestone

**What it is:** A milestone named after a layer or a date, such as "Finish The Database".

**Why harmful:** It means nothing to the business on its own (pm-012).

**How to fix:** Name the business goal. Move work that no feature owns to Setup.

## AP-PM-003: The feature written as a story

**What it is:** `FEATURE: As A Manager I Want To Invite Employees`.

**Why harmful:** A feature can hold several stories and span several platforms (pm-021).

**How to fix:** Name the capability: `FEATURE: Employee Invites`.

## AP-PM-004: The lonely story

**What it is:** A platform item with exactly one story.

**Why harmful:** The platform item is already the story, so the level repeats it (pm-040).

**How to fix:** Move the tasks up to the platform item and remove the story.

## AP-PM-005: The two-category task

**What it is:** One task for a broker and a service.

**Why harmful:** It cannot be named, branched or reviewed as one category (pm-051).

**How to fix:** Split it into one task per category.

## AP-PM-006: The unverified fix

**What it is:** A feedback or a KTLO reported as done when only its fix is finished.

**Why harmful:** Nothing has confirmed that the change works on that platform (pm-063,
pm-065).

**How to fix:** On a feedback, add the test task under its AUTOMATION item. On a KTLO, add the
verification task under the platform item. Keep the item open until those tasks are DONE.

## AP-PM-007: Ready For Testing

**What it is:** A fifth status between development and testing.

**Why harmful:** Testing is made to wait for an implementation it can start without
(pm-071, pm-072).

**How to fix:** Start the test task from the contract. Set it to BLOCKED when its tests are
built and the implementation is not DONE.

## AP-PM-008: The invented requirement

**What it is:** An actor, an outcome or a platform that nobody mentioned.

**Why harmful:** The team builds something the business did not ask for (pm-002).

**How to fix:** Remove it, and ask the user.
