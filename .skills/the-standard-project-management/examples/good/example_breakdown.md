# Good: a full breakdown

```
PROJECT: ABC Bakery
  |-- MILESTONE: Setup
  |     |-- FEATURE: CI/CD
  |           |-- REQUIREMENTS: CI/CD
  |           |     |-- REQUIREMENTS: Build And Test Every Pull Request
  |           |-- API: CI/CD
  |                 |-- INFRA: Create Build Pipeline
  |-- MILESTONE: Employee Onboarding
        |-- FEATURE: Employee Invites
        |     |-- REQUIREMENTS: Employee Invites
        |     |     |-- REQUIREMENTS: Send And See Invites
        |     |-- ARCHITECTURE: Employee Invites
        |     |     |-- DESIGN: Invite Services
        |     |-- DESIGN UI/UX: Employee Invites
        |     |     |-- UI/UX: Invite Screens
        |     |-- API: Employee Invites
        |     |     |-- STORY: Send Invite
        |     |     |     |-- DATA: Add Invite Model
        |     |     |     |-- BROKERS: Insert Invite
        |     |     |     |-- FOUNDATIONS: Add Invite
        |     |     |     |-- CONTROLLERS: POST Invite
        |     |     |-- STORY: See Invite
        |     |           |-- BROKERS: Select Invite By Id
        |     |           |-- FOUNDATIONS: Retrieve Invite By Id
        |     |           |-- CONTROLLERS: GET Invite By Id
        |     |-- WEB: Employee Invites
        |     |     |-- BROKERS: Post Invite
        |     |     |-- FOUNDATIONS: Add Invite
        |     |     |-- VIEWS: Add Invite View
        |     |     |-- COMPONENTS: Invite Form
        |     |     |-- PAGES: Invite Page
        |     |-- MOBILE: Employee Invites
        |     |     |-- STORY: Send Invite
        |     |     |     |-- BROKERS: Post Invite
        |     |     |     |-- FOUNDATIONS: Add Invite
        |     |     |     |-- VIEWS: Add Invite View
        |     |     |     |-- PAGES: Send Invite Page
        |     |     |-- STORY: See Invite
        |     |           |-- BROKERS: Get Invite By Id
        |     |           |-- FOUNDATIONS: Retrieve Invite By Id
        |     |           |-- VIEWS: Retrieve Invite View
        |     |           |-- PAGES: See Invite Page
        |     |-- AUTOMATION: Employee Invites
        |           |-- ACCEPTANCE: Send And See Invite
        |-- FEEDBACK: Invite Is Sent Twice
        |     |-- API: Invite Is Sent Twice
        |     |     |-- MEDIUM FIX: Send Invite Once
        |     |-- MOBILE: Invite Is Sent Twice
        |     |     |-- MINOR FIX: Disable Send Button While Sending
        |     |-- AUTOMATION: Invite Is Sent Twice
        |           |-- ACCEPTANCE: API Sends Invite Once
        |           |-- ACCEPTANCE: Mobile Sends Invite Once
        |-- FEEDBACK: Show When Invite Was Sent
        |     |-- WEB: Show When Invite Was Sent
        |     |     |-- MINOR FIX: Add Sent Date To Invite
        |     |-- AUTOMATION: Show When Invite Was Sent
        |           |-- ACCEPTANCE: Web Shows Sent Date
        |-- KTLO: Rotate API Keys
              |-- API: Rotate API Keys
                    |-- MINOR FIX: Replace API Keys
                    |-- VERIFICATION: API Accepts Only New Keys
```

**Why this is compliant:**

- Setup comes first, and the other milestone names a business goal (pm-010, pm-012).
- A defect and a small improvement are both feedbacks, and key rotation is KTLO (pm-020).
- API and MOBILE have two paths, so they have stories. WEB has one path, so it has none
  (pm-040, pm-041).
- Each feedback has its fixes under the platforms they belong to, and one AUTOMATION item
  that covers all of those platforms (pm-061, pm-062).
- The KTLO has a fix and a verification under its platform (pm-064).
