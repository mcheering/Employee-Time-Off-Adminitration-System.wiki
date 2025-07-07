# Model Tests
Performed by: Terry Thompson

MiniTest and SimpleCov were used to conduct unit tests. MiniTest is a popular Ruby testing framework that Ruby on Rails automatically installs. SimpleCov is a code coverage framework that identifies which lines of code are "hit" or not. Unit tests covered 100% model code. The following describes the tests conducted. You can view test coverage results [here](https://tt00193.github.io/cs6920-iteration2-tests/#_AllFiles).
## Fiscal Year Employees (_Additional Tests_)
Added a suite of tests to confirm the functionality of methods that calculate days taken for each of the time-off reason categories (PTO, vacation, jury duty, bereavement, unpaid, and other).  Each method passes parameters to a private helper method to do the actual calculation.

**test taken_pto_days equals 0.5 for fiscal_year_employee(:one)**

fiscal_year_employee :one submitted a request for two PTO days totaling 1.5 days.  The employee did not take the full day despite it being approved.  This test confirmed that only taken days are counted.

**test taken_jury_days equals 3.0 for fiscal_year_employee(:one)**

Confirms the method correctly sums days taken for jury duty.

**test taken_bereavement_days equals 2.0 for fiscal_year_employee(:one)**

Confirms the method correctly sums days taken for bereavement.

**test taken_other_days equal 2.0 for employee(:one)**

Confirms the method correctly sums days taken for other.

**test taken_vacation_days equals 5.0 for fiscal_year_employee(:one)**

Confirms the method correctly sums days taken for vacation.

**test taken_unpaid_days equals 3.0 for fiscal_year_employee(:one)**

Confirms the method correctly sums unpaid days taken.

The next set of tests confirms that the methods to calculate remaining vacation and PTO days are correct.

**test remaining_pto_days equal 8.5 for fiscal_year_employee(:one)**

The employee was allotted nine PTO days for the fiscal year and took 0.5 days. This test confirms the employee has 8.5 PTO days remaining.

**test remaining_vacation_days equals 10 for fsical_year_employee(:four)**

fiscal_year_employee :four earned 15 vacation days and took five.  This test confirms this employee has ten days remaining. 

## Time-Off Requests

**test should create time_off_request with valid data**
Confirms that errors are thrown when the fiscal_year_employee, submitted_by_id, request_date, and reason attributes are nil.

**test submitted_by_name equals employee name that matches submitted_by_id"**
Confirms that the method returns the correct name of the employee associated with the submitted_by_id value.

**test from_date equals 1/5/2025**
Confirms the method returns the earliest date contained in the time-off request.

**test to_date equals 1/6/2025**
Confirms the method returns the latest date contained in the time-off request.

The following tests confirm that the status method returns correct values based on certain conditions:
* test status equals decided when final_decision_date has a value.
* test status equals information needed when additional_information_date has a value.
* test status equals supervisor reviewed when supervisor_decision_date and additional_information_date and information_date_received have values
*test status equals information needed when supervisor_decision_date and additional_information_date have values and information_date_received does not.
* test status equals supervisor reviewed when supervisor_decision_date has a value.
* test status equals pending when requested_date has a value.


The following tests confirm that delegated attributes return the correct values:
* test employee_name equals fiscal_year_employee.employee_name
* test fiscal_year_caption equals fiscal_year_employee.fiscal_year_caption
* test supervisor_name equals supervisor.name

The following tests confirmed that method reason_caption returned an appropriate string when the reason attribute was set to certain values:

* reason_caption returns "bereavement" when reason equals bereavement
* reason_caption returns "jury duty" when reason equals jury_duty
* reason_caption returns "pto" when reason equals pto
* reason_caption returns "other" when reason equals other
* reason_caption returns "unpaid" when reason equals unpaid
* reason_caption returns "vacation" when reason equals vacation

## Time-Off
**test Time off must contain valid data**
Confirms that errors are thrown when the date and time_off_request_id attributes are nil.

**test decision default value equals pending"**
Confirms that decision equals pending for newly created TimeOff models.

**test was taken defaults to true**
Confirms that was_taken is true for newly created TimeOff models.

**test for_request returns two records**
Confirms that class method for_request returns all time-off records that have a matching time_off_request_id. 

The following tests confirm that decision_caption returns certain values based on the value of decision:
* decision_caption equals approved when decision is approved
* decision_caption equals denied when decision is denied


# Controller Tests
## Supervisors
### Test for show defaults to current fiscal year: 
#### Ensures that calling show with no fiscal_year_id parameter renders successfully and that selected_fy is set to the fiscal year covering today.

### Test for show respects fiscal_year_id param:
#### Verifies that when fiscal_year_id is passed, selected_fy matches that ID.

### Test for show filters by status:
#### Confirms that, for a given fiscal year and a non‐blank status (e.g. “decided”), the time_off_requests_payload only contains requests whose status matches.

### Test for show assigns selected_fy default to current:
#### ( Duplicate of first test) Double-checks that selected_fy falls back to the current fiscal year when no parameter is provided.

### Test for show assigns selected_fy from param:
#### Similar to “respects fiscal_year_id,” ensures selected_fy is correctly drawn from params when present.

### Test for employee_records loads correct records:
#### Checks that the fye_records array is populated and that each record includes a non-empty employee_name.

### Test for calendar data is grouped by date:
#### Verifies that calendar_data is a Hash keyed by Date, with each value an Array of entries.

### Test for show falls back to first fiscal year when no current exists:
#### After forcing all fiscal years outside today’s range, ensures selected_fy becomes the first in the list.

### Test for show handles supervisor with no team:
#### When a supervisor has no direct reports, asserts that time_off_requests_payload is an empty Array and calendar_data an empty Hash.

### Test for calendar data entries include required keys:
#### Confirms that each entry in calendar_data arrays includes all of :date, :employee_name, :reason, :amount, and :status.

### Test for time_off_requests_payload includes decision breakdown keys:
#### Ensures each payload item’s :decision_breakdown hash contains "approved", "denied", and "pending" keys.

### Test for fye_records is empty if no fiscal year param and no current FY:
#### After removing all FYEs for the selected (non-current) fiscal year, checks that fye_records is an empty Array.

### Test for show handles nonexistent fiscal_year_id param:
#### With an invalid fiscal_year_id, asserts selected_fy is nil, fye_records is empty, but time_off_requests_payload still returns some requests.

### Test for show filters by status with no matches yields empty payload:
#### Verifies that filtering on a non-existent status returns an empty time_off_requests_payload.

### Test for show does not filter by status when status param is blank:
#### Ensures that a blank status parameter does not apply any filtering and returns all requests.

## TimeOffRequests Controller Tests

### Test for should get new
#### Ensures that calling the new action with a valid fiscal_year_id renders successfully and assigns the correct fiscal_year_employee.

### Test for new redirects when no fiscal_year_employee
#### Verifies that, if no FiscalYearEmployee exists for the employee, the action redirects to the employee’s show page with an alert flash: “No fiscal year employee record found for this employee.”

### Test for should create time off request
#### Confirms that posting valid parameters to create increases TimeOffRequest.count by 1 and redirects to the employee’s show page.

### Test for create invalid params
#### Ensures that posting invalid parameters (e.g. missing reason) does not change the count, responds with :unprocessable_entity, and returns an errors payload in JSON.

### Test for create success
#### Verifies that posting valid parameters with as: :json responds with :created, returns success: true, and includes the newly created request’s attributes in the JSON response.

### Test for should show time off request
#### Checks that the show action renders successfully in HTML and assigns a non‐nil decision_breakdown.

### Test for show JSON format
#### Ensures that requesting show with as: :json responds with :success and includes a "decision_breakdown" key in the JSON body.

### Test for should get edit
#### Verifies that the edit action renders successfully for an existing TimeOffRequest.

### Test for should update time off request (HTML)
#### Confirms that patching valid parameters updates the record’s reason, redirects to the employee page, and persists the change.

### Test for update invalid params (JSON)
#### Ensures that patching invalid parameters with as: :json responds with :unprocessable_entity and returns an errors payload.

### Test for update success JSON
#### Verifies that patching valid parameters with as: :json responds with :ok, returns success: true, and includes the updated request in the JSON response.

### Test for should handle supervisor decision approve
#### Checks that PATCHing decision: "approve" sets all associated dates’ decision to "approved" and responds with success.

### Test for supervisor_decision deny
#### Verifies that PATCHing decision: "deny" sets each date’s decision to "denied" and responds with success.

### Test for supervisor_decision more_info
#### Ensures that PATCHing decision: "more_info" sets the request’s additional_information_date and responds with success.

### Test for supervisor_decision invalid
#### Confirms that PATCHing an invalid decision value responds with :unprocessable_entity and returns an error message "Invalid decision type" in JSON.

### Test for should update date decision
#### Checks that PATCHing update_date with decision: "denied" sets the specific date’s decision to "denied" and responds with success.

### Test for update_date invalid decision
#### Ensures that PATCHing update_date with an invalid decision responds with :unprocessable_entity and returns an error including "Invalid decision".

### Test for should update all dates decisions
#### Verifies that PATCHing update_all with decision: "approved" sets every associated date’s decision to "approved" and responds with success.

### Test for update_all invalid decision
#### Confirms that PATCHing update_all with an invalid decision responds with :unprocessable_entity and returns "Invalid decision" in the JSON error.

### Test for manage action for supervisor
#### Ensures that the manage action renders successfully, assigns the correct @supervisor, and assigns the requested @request.

# View Tests  
**Performed by:** Matthew Heering  

## Jest Unit Test Report  
### Goal of these tests is to verify components are rendering correctly. End-to-end (e2e) testing was the goal with this testing framework; however, e2e testing with Jest on React + Ruby on Rails tech stack proved to be impossible. The issue a React front poses for a Ruby on Rails application has to do with page re-renders. Testing workflows in Jest would fail every time the window pointed to a new route. Jest, in this tech stack, works best as a component tester, verifying the functionality of the component by itself, examining its rendering, and any conditional logic that affects the view based on the data sent from the model. Shared below is a report showing all tests created for each component that currently pass.  

**Environment Info:**

- **Test Runner:** Jest  
- **Total Test Suites:** 10  
- **Total Tests:** 27  
- **Snapshots:** 0  
- **Time:** 2.507 seconds  

---

## 🧪 Unit Test Results by Component

### `NewEmployeeForm.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `EmployeeTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `FiscalYearsTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `FiscalYearEmployeesTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `FiscalYearForm.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `AdminDashboard.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `AppHeader.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `EmployeeShow.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `SupervisorsTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `AdministratorsTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### 📊 Summary

| Metric        | Value     |
|---------------|-----------|
| Test Suites   | 10 passed |
| Total Tests   | 27 passed |
| Snapshots     | 0         |
| Time Elapsed  | 2.507 s   |
| 🧪 Result     | ✅ All Tests Passed |

---

# Cypress E2E Test Report  
### Cypress is a tool that allows e2e testing with our tech stack. It operates by spinning up a server for your application to run on, and by specifying elements in the view and actions to those elements, you can simulate a user interacting with the application to see if users can complete each workflow without breaking the application. In these tests' current iteration, the tests are fairly straightforward; however, further development of these tests is needed. While some tests are conducted when the user misuses the application, we can be more creative. Specifically, by conducting a test for each form that allows users to enter invalid data, ensure the form handles these errors in a user-friendly manner. Shared below is a report showing all tests created for each workflow currently passes.  

**Environment Info:**

- **Cypress Version:** 14.5.0  
- **Browser:** Electron 130 (headless)  
- **Node Version:** v24.1.0  
- **Specs Found:** 8  
- **Searched Pattern:** `cypress/e2e/**/*.cy.{js,jsx,ts,tsx}`  

---

## 🛠️ Admin Workflow - Create New Employee

**Description:**  
Validates that an admin can create a new employee successfully.

| Test Description                               | Status | Duration |
|-----------------------------------------------|--------|----------|
| Allows admin to create a new employee         | ✅     | 2970ms   |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 4 seconds  
- 📄 Spec: `admin_create_new_employee.cy.js`

---

## 🛠️ Admin Workflow - Manage Employee

**Description:**  
Validates that an admin can view and edit employee details.

| Test Description                               | Status | Duration |
|-----------------------------------------------|--------|----------|
| Allows admin to view and edit employee details | ✅     | 294ms    |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 1 second  
- 📄 Spec: `admin_manage_employee.cy.js`

---

## 🛠️ Edit Employee

**Description:**  
Validates editing an existing employee and updating their data.

| Test Description                               | Status | Duration |
|-----------------------------------------------|--------|----------|
| Edits an existing employee and updates data   | ✅     | 1696ms   |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 2 seconds  
- 📄 Spec: `edit_employee.cy.js`

---

## 🧾 Create New Employee (Alternate)

**Description:**  
Ensures a new employee can be created through the form.

| Test Description                               | Status | Duration |
|-----------------------------------------------|--------|----------|
| Successfully creates a new employee           | ✅     | 3217ms   |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 4 seconds  
- 📄 Spec: `employee_form.cy.js`

---

## 📋 Admin Workflow - Fiscal Year Employees Filter

**Description:**  
Verifies filtering employees by fiscal year updates the table and allows navigation to detail pages.

| Test Description                                                                 | Status | Duration |
|----------------------------------------------------------------------------------|--------|----------|
| Filters employees by each fiscal year and validates table results and navigation | ✅     | 4886ms   |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 6 seconds  
- 📄 Spec: `manage_fiscal_year_employees.cy.js`

---

## 📆 Admin Workflow - Manage Fiscal Years

**Description:**  
Confirms a new fiscal year can be added from the admin panel.

| Test Description                  | Status | Duration |
|-----------------------------------|--------|----------|
| Adds a new fiscal year successfully | ✅     | ~5s      |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 5 seconds  
- 📄 Spec: `manage_fiscal_years.cy.js`

---

## 📊 Supervisor Dashboard

**Description:**  
Validates that the supervisor dashboard loads requests and can update a request status.

| Test Description                                                 | Status | Duration |
|------------------------------------------------------------------|--------|----------|
| Loads time-off requests and updates a request status             | ✅     | 427ms    |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 1 second  
- 📄 Spec: `supervisor_dashboard.cy.js`

---

## 📝 Supervisor Manage Request

**Description:**  
Validates that a supervisor can approve a time-off request and see the status update.

| Test Description                         | Status | Duration |
|-----------------------------------------|--------|----------|
| Approves a request and verifies status | ✅     | 216ms    |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 1 second  
- 📄 Spec: `supervisor_manage_request.cy.js`

---

## 📊 Final Workflow Summary

| Spec File                             | Duration | Tests | ✅ Passing | ❌ Failing | ⏳ Pending | ⏭️ Skipped |
|--------------------------------------|----------|-------|------------|------------|------------|------------|
| `admin_create_new_employee.cy.js`    | 00:04    | 1     | 1          | 0          | 0          | 0          |
| `admin_manage_employee.cy.js`        | 00:01    | 1     | 1          | 0          | 0          | 0          |
| `edit_employee.cy.js`                | 00:02    | 1     | 1          | 0          | 0          | 0          |
| `employee_form.cy.js`                | 00:03    | 1     | 1          | 0          | 0          | 0          |
| `manage_fiscal_year_employees.cy.js` | 00:05    | 1     | 1          | 0          | 0          | 0          |
| `manage_fiscal_years.cy.js`          | 00:05    | 1     | 1          | 0          | 0          | 0          |
| `supervisor_dashboard.cy.js`         | 00:01    | 1     | 1          | 0          | 0          | 0          |
| `supervisor_manage_request.cy.js`    | 00:01    | 1     | 1          | 0          | 0          | 0          |

**✅ All specs passed!**  
⏱️ **Total Duration:** ~00:24  
🧪 **Total Tests:** 8  
🎉 **All Passed:** Yes