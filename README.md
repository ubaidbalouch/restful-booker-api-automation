# Restful Booker API Automation

![API Tests](https://github.com/ubaidbalouch/Restful-Booker-API-Automation/actions/workflows/newman.yml/badge.svg)

Automated API testing project built with **Postman** and **Newman** against the public [Restful Booker](https://restful-booker.herokuapp.com) practice API. It covers a full end-to-end booking workflow with chained requests, plus data-driven authentication and booking tests powered by CSV files.

> **Note:** Restful Booker is a public API built for testing practice. The `admin / password123` credentials used here are the demo credentials from its official documentation, not real secrets.

## Highlights

- **Chained E2E workflow** with 11 requests that pass data between steps (`auth_token`, `booking_id`, `original_booking`) using environment variables
- **Data-driven testing** with Newman iterations and external CSV files
- **Regression-style checks** that confirm a PATCH changes only the intended field and leaves all other fields untouched
- **Negative and security testing**, including a DELETE attempt with an invalid token and a check that the booking still exists afterwards
- **Full lifecycle coverage:** create, read, update, delete, then confirm the deleted booking returns 404
- **HTML reports** generated through Newman
- **CI-ready:** runs automatically on GitHub Actions

## Tech stack

| Tool | Purpose |
|------|---------|
| Postman | Collection design and test scripting (JavaScript / Chai assertions) |
| Newman | Command-line runner for the collection |
| newman-reporter-html | HTML report generation |
| Node.js | Runtime for Newman |
| GitHub Actions | Continuous integration |

## Project structure

```text
Restful-Booker-API-Automation/
├── Collections/
│   └── Restful Booker API Automation.postman_collection.json
├── Environments/
│   └── Restful Booker QA.postman_environment.json
├── TestData/
│   ├── login-data.csv
│   └── booking_test_data.csv
├── Reports/
│   └── E2E-Report.html
└── README.md
```

## Test coverage

### 1. E2E Workflow

One fresh booking is created per run and passed through the whole flow using environment variables.

| # | Request | What it verifies |
|---|---------|------------------|
| 01 | Authenticate | Returns 200 and a non-empty token, saved as `auth_token` |
| 02 | Create Booking | Returns 200, a numeric booking ID and the correct booking details; saves `booking_id` |
| 03 | Get Original Booking | Retrieves the booking and stores a baseline copy for later comparison |
| 04 | PATCH Firstname | Updates only `firstname` |
| 05 | Verify Firstname | Firstname changed; lastname, price, deposit, dates and needs are unchanged |
| 06 | PATCH Totalprice | Updates only `totalprice` |
| 07 | Verify Totalprice | Price changed; all other fields are unchanged |
| 08 | DELETE with Invalid Token | Request is rejected with 403 |
| 09 | Verify Booking Still Exists | The booking and its data survived the unauthorized delete |
| 10 | DELETE with Valid Token | Returns 201 |
| 11 | Verify Deleted Booking | GET on the deleted booking returns 404 |

**Latest report:** 11 requests, 23 assertions, 0 failures. See [`Reports/E2E-Report.html`](Reports/E2E-Report.html).

### 2. Login Data-Driven

Runs the `/auth` request once per row in `TestData/login-data.csv`.

| Case | Username | Password | Expected |
|------|----------|----------|----------|
| 1 | admin | password123 | success, token returned |
| 2 | user1 | wrongpass | failure, "Bad credentials" |
| 3 | user2 | password456 | failure, "Bad credentials" |
| 4 | admin | password3 | failure, "Bad credentials" |
| 5 | uswer | password123 | failure, "Bad credentials" |

### 3. Booking Data-Driven

Runs the create-booking request once per row in `TestData/booking_test_data.csv`. The JSON body is built in a Pre-request Script so numbers, booleans and strings are sent with the intended types.

| Test case | Scenario | Expected |
|-----------|----------|----------|
| valid_booking | Complete, valid payload | success (200 with booking ID) |
| missing_firstname | `firstname` removed from payload | not accepted as a 200 |
| missing_bookingdates | `bookingdates` removed from payload | not accepted as a 200 |
| invalid_totalprice_type | `totalprice` sent as a string | not accepted as a 200 |
| valid_booking_2 | Second complete, valid payload | success (200 with booking ID) |

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org) (v18 or later recommended)

```bash
npm install -g newman newman-reporter-html
```

### Clone the repository

```bash
git clone https://github.com/ubaidbalouch/Restful-Booker-API-Automation.git
cd Restful-Booker-API-Automation
```

## Running the tests

Run all commands from the project root.

**E2E workflow**

```bash
newman run "Collections/Restful Booker API Automation.postman_collection.json" \
  -e "Environments/Restful Booker QA.postman_environment.json" \
  --folder "E2E Workflow" \
  -r cli,html --reporter-html-export "Reports/E2E-Report.html"
```

**Login data-driven tests**

```bash
newman run "Collections/Restful Booker API Automation.postman_collection.json" \
  -e "Environments/Restful Booker QA.postman_environment.json" \
  --folder "Login Data-Driven" \
  -d "TestData/login-data.csv" \
  -r cli,html --reporter-html-export "Reports/Login-Data-Driven-Report.html"
```

**Booking data-driven tests**

```bash
newman run "Collections/Restful Booker API Automation.postman_collection.json" \
  -e "Environments/Restful Booker QA.postman_environment.json" \
  --folder "Booking Data-Driven" \
  -d "TestData/booking_test_data.csv" \
  -r cli,html --reporter-html-export "Reports/Booking-Data-Driven-Report.html"
```

> **Windows (cmd):** put each command on a single line, or replace the trailing `\` with `^`.

## Continuous integration

The workflow in `.github/workflows/newman.yml` runs the E2E suite on every push and pull request, then uploads the HTML report as a build artifact so results can be downloaded from the Actions tab.

## API behaviors observed

These behaviors are encoded in the assertions and are worth knowing when reading the results:

- A failed login returns **HTTP 200** with `{"reason": "Bad credentials"}` instead of a 401, so the login tests check the response body rather than only the status code.
- A successful DELETE returns **201**, not 200 or 204.
- A DELETE with an invalid token returns **403**.
- The endpoint is `/booking` (singular).

The booking negative tests assert only that invalid payloads are not accepted as a successful 200 booking. If the API accepts one of them, that test fails and exposes the behavior. A `500` on invalid input is counted as a non-success here, but it should be reviewed against the API contract before being treated as acceptable validation.

## Notes

- `auth_token`, `booking_id` and `original_booking` are filled in at runtime. Nothing sensitive is stored in the environment file.
- The E2E folder does not use CSV iterations. Run the data-driven folders only with their matching CSV files.
- Reports are regenerated each time a Newman command runs.

## What I learned

- Chaining requests and sharing state across a workflow with environment variables
- Writing assertions that check both the changed field and the fields that must stay unchanged
- Driving one request with many datasets through CSV iterations
- Testing negative paths, including unauthorized actions and invalid input
- Running API tests in a CI pipeline

## Author

**Ubaid Ur Rehman**
QA Engineer,API testing and test automation

- GitHub: [@ubaidbalouch](https://github.com/ubaidbalouch)
- LinkedIn: [Ubaid-Ur-Rehman](https://www.linkedin.com/in/ubaid-ur-rehman-11012244b/)
