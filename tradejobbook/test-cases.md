# TradeJobBook: User stories and test cases

## User stories

| ID | User story | Acceptance criteria |
|----|------------|---------------------|
| US-01 | As a homeowner, I want to sign up and log in so that I can manage my jobs. | Email must be valid and unique. Password is 8 to 20 characters. Wrong password shows "Email or password is incorrect". 5 failed logins lock the account for 15 minutes. |
| US-02 | As a homeowner, I want to post a job so that tradies can quote on it. | Required: title (5 to 80 characters), trade category, suburb, description (20 to 1000 characters). Budget is optional, NZ$50 to NZ$50,000. Preferred date can't be in the past. |
| US-03 | As a tradie, I want to browse jobs in my trade and area so that I can find work. | Tradies only see jobs that match their trade. Jobs can be filtered by suburb and sorted by newest first. |
| US-04 | As a tradie, I want to send a quote so that the homeowner can hire me. | Quote amount NZ$1 to NZ$100,000, plus a message. One quote per tradie per job. No quotes on closed jobs. |
| US-05 | As a homeowner, I want to accept a quote so that the job is booked. | Accepting one quote books the job and declines the others. Status goes Open, then Booked. Both sides see the booking. |
| US-06 | As a homeowner, I want to cancel a booking or leave a review so that I stay in control and help others choose. | Cancelling is allowed until 24 hours before the booked date. Reviews (1 to 5 stars) only after the job is marked Completed. |

## Test cases

| ID | Story | Title | Given | When | Then | Technique | Priority | Status |
|----|-------|-------|-------|------|------|-----------|----------|--------|
| TC-01 | US-01 | Sign up with valid details | I am on the sign-up page | I enter a new email, an 8-character password and submit | My account is created and I land on my dashboard | Positive | High | Not run |
| TC-02 | US-01 | Sign up with an email already in use | homeowner_1@test.nz already has an account | I sign up with homeowner_1@test.nz | I see "An account with this email already exists" and no account is created | Negative | Medium | Not run |
| TC-03 | US-01 | Password length boundaries | I am on the sign-up page | I try passwords of 7, 8, 20 and 21 characters | 8 and 20 are accepted; 7 and 21 show "Password must be 8 to 20 characters" | Boundary values | High | Not run |
| TC-04 | US-01 | Log in with a wrong password | I have an account | I log in with the right email and a wrong password | I see "Email or password is incorrect" and stay on the login page | Negative | High | Not run |
| TC-05 | US-01 | Account locks after 5 failed logins | I have an account and 4 failed logins | I enter a wrong password a 5th time | I see a message that the account is locked for 15 minutes, and the right password is refused until then | State transition | Medium | Not run |
| TC-06 | US-02 | Post a job with all required fields | I am logged in as a homeowner | I fill in title, category Plumbing, suburb Ponsonby, a 50-character description and submit | The job appears in My Jobs with status Open | Positive | High | Not run |
| TC-07 | US-02 | Post a job with required fields empty | I am on the Post a job form | I submit with every field empty | Each required field shows an error and no job is created | Negative | High | Not run |
| TC-08 | US-02 | Job title length boundaries | I am on the Post a job form | I try titles of 4, 5, 80 and 81 characters | 5 and 80 are accepted; 4 and 81 show an error | Boundary values | Medium | Not run |
| TC-09 | US-02 | Budget partitions | I am on the Post a job form | I enter budgets of 49, 50, 50000 and 50001, and leave it blank once | 50, 50000 and blank are accepted; 49 and 50001 show an error | Equivalence partitioning + boundary values | Medium | Not run |
| TC-10 | US-02 | Preferred date in the past | I am on the Post a job form | I pick yesterday's date | I see "Date can't be in the past" | Negative | Low | Not run |
| TC-11 | US-03 | Tradie sees only jobs in their trade | Open jobs exist in Plumbing and Electrical | I log in as tradie_plumber and open Browse jobs | I see Plumbing jobs only | Positive | High | Not run |
| TC-12 | US-04 | Send a valid quote | I am logged in as tradie_plumber and an Open Plumbing job exists | I quote NZ$450 with a message and submit | The homeowner sees my quote on the job | Positive | High | Not run |
| TC-13 | US-04 | Second quote on the same job | I already quoted on this job | I try to send another quote | I see "You have already quoted on this job" or the button is disabled | Negative | Medium | Not run |
| TC-14 | US-05 | Accept a quote and book the job | My job has quotes from two tradies | I accept tradie_plumber's quote | The job shows Booked, that tradie sees the booking and the other quote shows Declined | State transition | High | Not run |
| TC-15 | US-06 | Cancel a booking inside 24 hours | My job is booked for tomorrow at 9 am and it is now 10 am today | I try to cancel | I see that bookings can't be cancelled within 24 hours, and the status stays Booked | Boundary values | Medium | Not run |
| TC-16 | US-06 | Leave a review after completion | My job is marked Completed | I give 5 stars and a comment | The review shows on the tradie's profile | Positive | Low | Not run |

<!-- TODO: add TC-17 to TC-20 (log out ends session; no quote on a Booked job; title with special characters; no review before Completed) -->

## Example in Gherkin (TC-04)

```gherkin
Scenario: Log in with a wrong password
  Given I have a TradeJobBook account with email homeowner_1@test.nz
  And I am on the login page
  When I enter homeowner_1@test.nz and the password WrongPass1
  And I click Log in
  Then I see the message "Email or password is incorrect"
  And I am still on the login page
```
