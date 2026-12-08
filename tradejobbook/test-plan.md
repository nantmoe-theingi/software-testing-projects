# Test Plan: TradeJobBook

Version: 0.1   Author: [Nant Moe Theingi]   Date: 8 December 2026

## 1. Introduction
Functional testing of the TradeJobBook web app before its first release, so homeowners can post jobs and tradies can quote and get booked without errors.

## 2. Scope
In scope:
- Sign-up and login
- Post a job
- Browse jobs and send quotes
- Accept a quote and book
- Cancel a booking
- Reviews

Out of scope:
- Payments
- Email delivery
- Load and security testing
- Native mobile apps

## 3. Approach
- Functional and negative tests from user stories (Given/When/Then)
- Equivalence partitioning and boundary values for form fields
- State transitions for job status (Open, Booked, Completed, Cancelled)
- Exploratory testing sessions
- A regression checklist before each release

## 4. Environment
- Browsers / devices: Chrome and Firefox (latest) on Windows 11; Chrome device mode at 390 px wide for mobile
- Test users: homeowner_1, tradie_plumber, tradie_electrician
- URL: the test or staging site

## 5. Entry criteria
- A build is deployed to the test environment
- Each user story has acceptance criteria
- Test users and test data exist

## 6. Exit criteria
- All High priority cases have been run
- 90% or more of all cases pass
- No open Critical bugs
- Major bugs have an agreed plan

## 7. Deliverables
- Test plan (this document)
- Test cases
- Regression checklist
- Bug reports in Jira
- Test summary with a release recommendation

## 8. Risks and mitigations
| Risk | Impact | Mitigation |
|------|--------|------------|
| Requirements change mid-test | Cases become out of date | Re-check stories daily and update cases |
| No test data | Tests blocked | Create test users and jobs by hand |
| One tester only | Not everything gets run | Run High priority cases first |

## 9. Schedule
| Day | Task |
|-----|------|
| Day 1 | Write test plan and first test cases |
| Day 3 | Complete 20 to 30 cases, run them, log bugs in Jira |
| Day 5 | Automate 3 to 5 regression checks with Playwright |
