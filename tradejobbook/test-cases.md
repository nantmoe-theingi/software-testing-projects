# TradeJobBook: User stories and test cases

"Office user" means a Business Owner or Administrator. Expected messages are taken from the app's own validation rules, so different wording on screen is worth a bug report.

## User stories

| ID | User story | Acceptance criteria |
|----|------------|---------------------|
| US-01 | As any user, I want to sign in securely and see only the screens for my role so that job and customer data stays safe. | Office users see New request, Requests, Work orders, Schedule, Technicians; technicians see only My jobs. A failed sign-in always shows "Invalid email or password, or too many attempts. Please try again later." 5 wrong passwords in a row lock the account for 15 minutes. New passwords need 12+ characters with upper, lower and a digit. A temporary password only allows changing it, signing out and seeing who is signed in. Sessions end after 30 minutes idle or 8 hours. |
| US-02 | As an office user, I want to record a job a customer phoned or emailed in so that nothing gets lost. | Choose or register the customer (a name or company name, plus phone or email) and property (4-digit postcode). Trade and category, title (up to 200), description (up to 4,000), priority Low/Normal/High/Urgent, optional preferred date that can't be in the past, up to 10 photos (JPEG, PNG or HEIC, 10 MB each). Saved as New with the next SR-000000 reference. |
| US-03 | As an office user, I want to review a request and convert it to a work order so that it can be scheduled. | Mark as reviewed with an optional note (up to 500). Only a Reviewed request can be converted. Trade, category, priority, title and description can be corrected; corrections go on the work order only. Estimated duration defaults to 1 h. Creates a Draft work order (WO-000000) and the request becomes Converted. |
| US-04 | As an office user, I want to add technicians and manage their skills, hours and time off so that only the right people get booked. | Add technician needs a name and email (phone optional) and shows a temporary password once. Default hours are Monday to Friday 8:00 am to 5:00 pm. Skills are service categories. Time off can't be entirely in the past. Deactivate stops sign-in and booking. Changes that would break booked appointments are refused and list those appointments. |
| US-05 | As an office user, I want to schedule a work order with an available technician so that the customer gets a visit. | Pick date, start time and duration, then Check availability. A technician is available only if active, qualified for the category, working the whole slot, not on time off and not already booked. Appointments start in the future on a 15-minute boundary, last 15 minutes to 10 hours and end the same day (NZ time). Booking moves Draft to Scheduled. Cancelling (reason required) returns it to Draft, or On hold after an earlier visit. |
| US-06 | As a technician, I want to see my jobs and record the work so that the office knows what was done. | My jobs shows my own appointments for the next two weeks, grouped by day. Start job is allowed at or after the start time (Scheduled to In progress). Labour, materials, notes and photos are recorded while in progress. Complete job needs a summary and at least one labour entry and is final. Needs another visit needs a reason and moves the job to On hold. |

## Test cases

20 cases: 6 positive, 5 negative, 4 boundary or partition, 4 state transition and 1 decision table. 11 are High priority.

| ID | Story | Title | Given | When | Then | Technique | Priority | Status |
|----|-------|-------|-------|------|------|-----------|----------|--------|
| TC-01 | US-01 | Office user signs in | A Business Owner account exists | I sign in with the right email and password | The header shows New request, Requests, Work orders, Schedule, Technicians and "Signed in as [name] (Business Owner)" | Positive | High | Not run |
| TC-02 | US-01 | Wrong password and unknown email give the same message | I am on the Sign in page | I sign in with a right email and wrong password, then with an email that has no account | Both show "Invalid email or password, or too many attempts. Please try again later." and I stay signed out | Negative, equivalence partitioning | High | Not run |
| TC-03 | US-01 | New password length boundary | I am signed in and on Change password | I try new passwords of 11 and 12 characters, each with upper, lower and a digit | 11 shows "Use at least 12 characters."; 12 is accepted | Boundary values | Medium | Not run |
| TC-04 | US-01 | Account locks after 5 wrong passwords | I have an account and 4 wrong passwords in a row | I enter a wrong password a 5th time, then the right one | The right password is refused with the same message until 15 minutes have passed | State transition | Medium | Not run |
| TC-05 | US-01 | Technician can't open office screens | I am signed in as a technician | I type the address http://localhost:5173/#/work-orders | The menu shows only My jobs and no work order data loads (the API answers 403) | Negative | High | Not run |
| TC-06 | US-02 | Record a service request | I am signed in as an office user | I record a Plumbing, Leaking tap or toilet request for an existing customer and property, priority Normal, and submit | I see the next SR reference; the request is at the top of Requests with status New | Positive | High | Not run |
| TC-07 | US-02 | Preferred date in the past | I am on New request | I set the preferred date to yesterday | I can't continue, or I see "Preferred service date cannot be in the past." | Negative | Low | Not run |
| TC-08 | US-02 | Photo type and size partitions | I am on the photos step | I add a 10 MB JPEG, a 10.1 MB JPEG, a PDF, then try an 11th photo | The 10 MB JPEG is accepted; the others show "Each photo must be 10 MB or smaller.", "Only JPEG, PNG, and HEIC photos can be attached." and a 10-photo limit | Equivalence partitioning + boundary values | Medium | Not run |
| TC-09 | US-02 | Title length boundary | I am on the job details step | I enter titles of 200 and 201 characters | The counter shows 200 / 200 and it is accepted; 201 is blocked or shows an error | Boundary values | Medium | Not run |
| TC-10 | US-03 | Mark a request as reviewed | Request SR-000001 is New | I add the note "Customer confirmed access" and click Mark as reviewed | Status shows Reviewed, the Review card shows "Reviewed by [name] on [date]" and Convert to work order appears | Positive | High | Not run |
| TC-11 | US-03 | Convert with a correction | SR-000001 is Reviewed | I change priority to High, keep the 1 h estimate and click Convert to work order | A Draft work order WO-00000N opens with priority High; SR-000001 shows Converted and still has priority Low (as received) | Positive | High | Not run |
| TC-12 | US-03 | A New request can't be converted | SR-000002 is New | I open it | There is no Convert to work order section, only Mark as reviewed | Negative | Medium | Not run |
| TC-13 | US-04 | Add a technician | I am on Technicians | I add "Tia Test", tia@example.com, phone 0221230987 | A dialog shows a 16-character temporary password once; the list shows Tia Test as Active; her hours are Mon to Fri 08:00 to 17:00 | Positive | High | Not run |
| TC-14 | US-04 | First sign-in with a temporary password | Tia Test has just been added | Tia signs in with the temporary password and tries to open My jobs | She must change her password first; after changing it, My jobs opens | State transition | High | Not run |
| TC-15 | US-05 | Book an available technician | WO-000001 is Draft (Plumbing, Blocked drain) and Tia has all Plumbing skills | I schedule tomorrow 09:00 for 1 h, Check availability, pick Tia and click Book Tia Test | Status becomes Scheduled, History shows "Draft → Scheduled", and the job appears in Tia's My jobs under Tomorrow | Positive | High | Not run |
| TC-16 | US-05 | Who shows as available | Tia has Plumbing skills only and works 08:00 to 17:00; Sam has Electrical skills only | I check a Plumbing job at 09:00 for 1 h, then at 16:30 for 1 h | 09:00: Tia available, Sam not qualified. 16:30: Tia not available (ends after 17:00) | Decision table | High | Not run |
| TC-17 | US-05 | Appointment duration and start boundaries | A Draft work order is open on Schedule | I try 15 min, 10 h, and a start of 09:10 (via the API in Swagger) | 15 min and 10 h are accepted; 09:10 shows "An appointment must start on a 15-minute boundary, such as 9:00, 9:15, 9:30 or 9:45." | Boundary values | Medium | Not run |
| TC-18 | US-05 | Cancel an appointment | WO-000001 is Scheduled with Tia | I click Cancel appointment and give the reason "Customer away" | Status returns to Draft, Edit is available again, and the job disappears from Tia's My jobs | State transition | Medium | Not run |
| TC-19 | US-06 | Start a job too early | Tia's job starts tomorrow at 09:00 | Tia opens the job today and clicks Start job (or calls the API if the button is hidden) | It is refused with "This can only be done at or after the appointment's start time." and the status stays Scheduled | Negative | Medium | Not run |
| TC-20 | US-06 | Complete a job | The job is In progress with no labour recorded | Tia enters a summary and clicks Complete job, then adds 1 h of labour and completes again | First the button is disabled or she sees "Record at least one labour entry before completing the job."; then the status is Completed and nothing can be changed | State transition | High | Not run |

<!-- TODO: add TC-21 to TC-24 (sign out and Back button; double-booked technician not available; Needs another visit moves to On hold; deactivated technician can't sign in) -->

## Example in Gherkin (TC-02)

```gherkin
Scenario: Sign in with a wrong password
  Given a Business Owner account exists for owner@example.co.nz
  And I am on the Sign in page
  When I enter owner@example.co.nz and the password WrongPass123
  And I click Sign in
  Then I see "Invalid email or password, or too many attempts. Please try again later."
  And I am still on the Sign in page
```
