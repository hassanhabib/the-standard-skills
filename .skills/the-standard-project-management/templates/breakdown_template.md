# Breakdown Template

Replace every `[ ]`. Remove the optional items that are not needed. Remove the STORY level
on every platform that has one path.

## Purpose

- Business nature: [ ]
- Business goals: [ ]
- Future considerations: [ ]

## Breakdown

```
PROJECT: [Project Name]
  |-- MILESTONE: Setup
  |     |-- FEATURE: [Developer Capability]
  |           |-- REQUIREMENTS: [Developer Capability]
  |           |     |-- REQUIREMENTS: [Description Of Work]
  |           |-- [PLATFORM]: [Developer Capability]
  |                 |-- [CATEGORY]: [Description Of Work]
  |-- MILESTONE: [Business Goal]
        |-- FEATURE: [Feature Name]
        |     |-- REQUIREMENTS: [Feature Name]
        |     |     |-- REQUIREMENTS: [Description Of Work]
        |     |-- ARCHITECTURE: [Feature Name]            (optional)
        |     |     |-- DESIGN: [Description Of Work]
        |     |-- DESIGN UI/UX: [Feature Name]            (optional)
        |     |     |-- UI/UX: [Description Of Work]
        |     |-- [PLATFORM]: [Feature Name]              (one per platform)
        |     |     |-- STORY: [Path]                     (two or more, or none)
        |     |           |-- [CATEGORY]: [Description Of Work]
        |     |-- AUTOMATION: [Feature Name]              (optional)
        |           |-- ACCEPTANCE: [Description Of Work]
        |-- FEEDBACK: [Description]                       (as needed)
        |     |-- [PLATFORM]: [Description]               (one per platform)
        |     |     |-- [SIZE] FIX: [Description Of Work]
        |     |-- AUTOMATION: [Description]               (one per feedback)
        |           |-- ACCEPTANCE: [Platform] [Expected Result]   (one or more per platform)
        |-- KTLO: [Description]                           (as needed)
              |-- [PLATFORM]: [Description]               (one per platform)
                    |-- [SIZE] FIX: [Description Of Work]
                    |-- VERIFICATION: [Expected Result]
```

## Paths

One for every story, and one for every platform item that has no story.

```
[Item Title]
GIVEN [actor]
WHEN [interaction]
THEN [outcome]
```

## Problems

One for every feedback.

```
[Item Title]
NOW: [what happens now]
EXPECTED: [what should happen instead]
```

## Out of scope

- [Work left out because it falls outside the overall purpose]

## Open questions and assumptions

- [ ]
