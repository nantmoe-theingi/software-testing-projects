# Test Plan: TradeJobBook

Version: 0.2   Author: Nant Moe Theingi   Date: 8 December 2026

## 1. Introduction
Functional testing of the TradeJobBook web app before its first release, so office staff can record, review, convert and schedule jobs, and technicians can see and complete their jobs without errors.

TradeJobBook is an office tool for a small Auckland plumbing and electrical business. Office staff record jobs that customers phone or email in, turn them into work orders, and book their own technicians. Technicians record the work from their My jobs screen.

## 2. Scope
In scope:
- Sign-in, passwords and role-based access
- New service requests, including photos
- Reviewing requests and converting them to work orders
- Technicians: skills, working hours and time off
- Scheduling and cancelling appointments
- My jobs: start job, record labour, complete job, needs another visit

Out of scope:
- Invoicing
- Customer-facing screens
- Email or SMS notifications
- Load and penetration testing
- Native mobile apps

## 3. Approach
- Functional and negative tests from user stories (Given/When/Then)
- Equivalence partitioning and boundary values for form fields (passwords, title length, photo size and type, appointment duration)
- State transition tests for request status (New, Reviewed, Converted) and work order status (Draft, Scheduled, In progress, On hold, Completed)
- Decision tables for technician availability (active, qualified, working hours, time off, already booked)
- Exploratory testing sessions
- A regression checklist before each release

## 4. Environment
- Browsers / devices: Chrome and Firefox (latest) on Windows 11; Chrome device mode at 390 px wide for mobile
- Test users: a Business Owner account, tech_plumber (all Plumbing skills), tech_electrician (all Electrical skills)
- URL: local development build (frontend and API with Swagger)
- Time zone: all dates and times are New Zealand time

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
| No test data | Tests blocked | Create customers, technicians and requests by hand |
| Time-based rules (start time, 15-minute steps, NZ time) | Results depend on when tests run | Book appointments relative to "now" and record the run time |
| Test data contains real credentials | Passwords leak in screenshots or bug reports | Crop or blur screenshots; never commit them to Git |
| One tester only | Not everything gets run | Run High priority cases first |

## 9. Schedule
| Day | Task |
|-----|------|
| Day 1 | Write test plan and first 20 test cases |
| Day 3 | Complete 24 to 30 cases, run them, log bugs in Jira |
| Day 5 | Automate 3 to 5 regression checks with Playwright |
