# Project 1: TradeJobBook test pack

TradeJobBook is a job management web app for a small Auckland plumbing and electrical business. Office staff record service requests that customers phone or email in, review them, convert them to work orders and book technicians. Technicians see their jobs, start them, record labour and complete them.

This folder is the test pack I wrote for its first release.

| File | What it is |
|------|------------|
| [test-plan.md](test-plan.md) | How the app will be tested: scope, approach, environment, entry and exit criteria, risks, schedule |
| [test-cases.md](test-cases.md) | User stories and Given/When/Then test cases, each linked to a story (traceability) |
| [regression-checklist.md](regression-checklist.md) | Checks to run before every release |
| Jira board | Bug reports: [link coming soon] |

## Summary
- 3 roles tested: Business Owner, Administrator, Technician
- 6 user stories, 20 test cases so far (target: 24 to 30)
- Techniques: positive and negative tests, equivalence partitioning, boundary values, state transitions, decision tables
- Workflow covered: service request (New, Reviewed, Converted) to work order (Draft, Scheduled, In progress, On hold, Completed)
