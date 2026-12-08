# Project 1: TradeJobBook test pack

TradeJobBook is a trade job booking platform for New Zealand. Homeowners post jobs, tradies send quotes, the homeowner accepts one and the job is booked, and after the work is done the homeowner leaves a review.

This folder is the test pack I wrote for its first release.

| File | What it is |
|------|------------|
| [test-plan.md](test-plan.md) | How the app will be tested: scope, approach, environment, entry and exit criteria, risks, schedule |
| [test-cases.md](test-cases.md) | User stories and Given/When/Then test cases, each linked to a story (traceability) |
| [regression-checklist.md](regression-checklist.md) | Checks to run before every release |
| Jira board | Bug reports: [link coming soon] |

## Summary
- 6 user stories, 16 test cases so far (target: 20 to 30)
- Techniques: positive and negative tests, equivalence partitioning, boundary values, state transitions
- Cases are written from requirements before a build exists (static testing), then run once the app is available

> Note: some feature rules are assumptions and will be updated to match the real product.
