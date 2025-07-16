Click [here](https://tt00193.github.io/cs6920-iteration3-tests/) to see a graphical representation of unit and integration test results for application models and controllers.

# Controller Tests
### Administrator Controller

- **Dashboard assigns employees array of hashes**  
  Verifies that the `dashboard` action responds successfully and assigns `@employees` as an array of hashes containing the administrator and the three sample employees (by their IDs).

- **Dashboard assigns fiscal years as hash list**  
  Ensures the `dashboard` action assigns `@fiscal_years` as an ordered array of hashes, each with the expected keys (`id`, `start_date`, `end_date`, `is_open`, `caption`) matching the persisted records.

- **Dashboard assigns fiscal_year_employees array of hashes**  
  Checks that `@fiscal_year_employees` is an array of hashes including entries for each employee fixture, and that each hash includes the correct `employee_id`, `employee_name`, and `fiscal_year_id`.

### Employee Controller

- **Index renders HTML with React table placeholder**  
  Verifies that the HTML `index` action responds successfully and includes the `#employees-react-table` element for client-side rendering.

- **Index returns JSON array of employees**  
  Ensures the JSON `index` action responds with an array of employee objects, each containing `"id"`, `"first_name"`, `"last_name"`, and `"email"` keys.

- **New action loads successfully with supervisors list**  
  Checks that the `new` action responds with success and assigns a non-empty `@supervisors` collection for the form.

- **Create employee via HTML increases count and redirects**  
  Confirms posting valid employee params creates a new record and redirects to the show page for the newly created employee.

- **Invalid HTML create renders form with errors**  
  Verifies that posting invalid employee data does not change the record count, returns `422 Unprocessable Entity`, and re-renders the `#new-employee-form`.

- **Create employee JSON success returns created status**  
  Asserts that a valid JSON POST returns `201 Created` and the response body contains the new employee’s first name.

- **Create employee JSON failure returns error details**  
  Ensures that an invalid JSON POST returns `422 Unprocessable Entity` and a non-empty error object in the response body.

- **Show employee HTML assigns payload, summary, and years**  
  Tests that the `show` HTML action responds successfully and assigns `@time_off_payload`, `@summary`, and `@fiscal_years`.

- **Show employee JSON includes time_off_payload and summary**  
  Checks the JSON `show` action returns those keys in the response body for a valid employee.

- **Show nonexistent HTML redirects with alert**  
  Verifies that requesting a missing employee ID redirects to the index and sets `flash[:alert]` to “Employee not found.”

- **Show nonexistent JSON redirects to index**  
  Ensures the JSON `show` on a missing ID returns a `302 Found` redirect to the employees list.

- **Edit action loads successfully with supervisors list**  
  Confirms the `edit` action for an existing employee responds with success and assigns a non-empty `@supervisors`.

- **Edit nonexistent redirects with alert**  
  Tests that editing a missing employee ID redirects to the index and sets the not-found alert.

- **Update employee HTML persists valid changes**  
  Asserts that patching a valid attribute updates the record, redirects to the show page, and reflects the new value after reload.

- **Invalid HTML update re-renders form without changes**  
  Verifies that patching with invalid data returns `422 Unprocessable Entity` and does not modify the employee.

- **Update employee JSON success returns OK and updated data**  
  Checks that a valid JSON patch returns `200 OK` and the updated attribute in the response body.

- **Update employee JSON failure returns validation errors**  
  Ensures an invalid JSON patch returns `422 Unprocessable Entity` and includes error details.

- **Destroy employee HTML decreases count and redirects**  
  Confirms that deleting an existing employee removes one record and redirects to the index.

- **Destroy nonexistent HTML does nothing and redirects with alert**  
  Verifies that deleting a missing ID does not alter the count, redirects to the index, and sets the not-found alert.

- **Destroy employee JSON returns no content**  
  Asserts that deleting via JSON for an existing employee returns `204 No Content` and removes the record.

- **Show summary empty when no FiscalYearEmployee exists**  
  Tests that when an employee has no associated FiscalYearEmployee, the HTML `show` assigns an empty summary hash.

- **Show summary numeric when FiscalYearEmployee exists**  
  Ensures that for an employee with a FiscalYearEmployee, the HTML `show` summary contains the expected numeric keys.

- **Show JSON returns numeric summary keys**  
  Checks the JSON `show` response includes the same numeric summary fields for an employee with a FiscalYearEmployee.

- **Destroy nonexistent employee JSON returns redirect**  
  Verifies that deleting a non-existent employee via JSON responds with a redirect to the index.

- **Show JSON empty summary when no FiscalYearEmployee exists**  
  Ensures the JSON `show` returns an empty `"summary"` object if the employee has no FiscalYearEmployee.

- **Populate attention_requests excludes pending requests without info**  
  Confirms that when a pending TimeOffRequest exists for information, the HTML `show` action assigns an empty `@attention_requests` array.  

### Fiscal Year Controller

- **Successful creation of a new fiscal year**  
  Verifies that posting valid `start_date` and `end_date` via JSON increases the `FiscalYear` count by one, responds with `201 Created`, and returns the correct `"caption": "2026"`.

- **Prevention of overlapping fiscal years**  
  Ensures that attempting to create a fiscal year with dates that overlap an existing record does not change the count, returns `422 Unprocessable Entity`, and includes an overlap validation error on `"start_date"`.

- **Updating an existing fiscal year**  
  Confirms that patching an existing fiscal year’s `end_date` via JSON returns `200 OK`, updates the record’s `end_date`, and updates the `"caption"` to match the new year.

- **Reject invalid date order on update**  
  Checks that setting the `start_date` after the `end_date` via JSON returns `422 Unprocessable Entity` and includes a validation error stating the `start_date` must be before the `end_date`.  

### Fiscal Year Employee

- **Valid fixture records**  
  Confirms that the loaded `fiscal_year_employee(:one)` fixture is valid according to model validations.

- **Delegates `employee_name` to the employee’s `name`**  
  Verifies that calling `employee_name` on the `FiscalYearEmployee` returns the associated `Employee`’s `name`.

- **Delegates `fiscal_year_caption` to the fiscal year’s `caption`**  
  Ensures that `fiscal_year_caption` on the `FiscalYearEmployee` mirrors the associated `FiscalYear`’s `caption`.

- **Calculates `years_of_service` for a fixture hire date**  
  Tests that a newly hired fixture yields `0` years of service.

- **Determines `earned_vacation_days` at tier thresholds**  
  Checks that the base-level fixture has the correct earned vacation days (0 for the initial tier).

- **Computes `allotted_pto_days` for a mid-year hire**  
  Asserts that a mid-year hire fixture returns a numeric value for prorated PTO allotment.  

### Supervisors Controller

- **Show defaults to current fiscal year**  
  Verifies that the `show` action responds successfully, assigns `@time_off_requests_payload` as an array, and sets `@selected_fy` to the fiscal year covering today when no `fiscal_year_id` param is provided.

- **Show respects fiscal_year_id param**  
  Ensures that passing a `fiscal_year_id` in the request params selects that specific fiscal year as `@selected_fy`.

- **Show filters by status**  
  Confirms that when both `status` and `fiscal_year_id` are provided, only time-off requests matching the given status (“decided”) are included in `@time_off_requests_payload`.

- **Show assigns selected_fy default to current**  
  Tests again that, without a `fiscal_year_id` param, `@selected_fy` falls back to the current fiscal year.

- **Show assigns selected_fy from param**  
  Verifies that providing a `fiscal_year_id` param correctly overrides the default and sets `@selected_fy` to that year.

- **Employee records loads correct records**  
  Checks that `@fye_records` is an array of hashes and each record includes a non-empty `:employee_name` key.

- **Calendar data is grouped by date**  
  Ensures that `@calendar_data` is assigned as a Hash with Date keys mapping to arrays of entries.

- **Show falls back to first fiscal year when no current exists**  
  Tests that if no fiscal year spans the current date, `@selected_fy` defaults to the first entry in `@fiscal_years`.

- **Show handles supervisor with no team**  
  Verifies that a supervisor without direct reports receives an empty `@time_off_requests_payload` and an empty `@calendar_data`.

- **Calendar data entries include required keys**  
  Confirms that each entry in `@calendar_data` arrays includes the keys `:date`, `:employee_name`, `:reason`, `:amount`, and `:status`.

- **Time off requests payload includes decision breakdown keys**  
  Ensures each payload hash in `@time_off_requests_payload` contains a `:decision_breakdown` with `"approved"`, `"denied"`, and `"pending"` keys.

- **FYE records is empty if no fiscal year param and no current FY**  
  Verifies that when there is neither a current fiscal year nor any `FiscalYearEmployee` records for the selected year, `@fye_records` is an empty array.

- **Show handles nonexistent fiscal_year_id param**  
  Checks that providing an invalid `fiscal_year_id` results in `@selected_fy` being `nil`, `@fye_records` empty, and `@time_off_requests_payload` still populated.

- **Show filters by status with no matches yields empty payload**  
  Ensures that filtering by a nonexistent status returns an empty `@time_off_requests_payload`.

- **Show does not filter by status when status param is blank**  
  Confirms that supplying a blank `status` param leaves `@time_off_requests_payload` unfiltered, returning all requests for the fiscal year.  

### Time Off Requests

- **New action assigns fiscal year employee and responds success**  
  Verifies that `new` renders successfully and assigns `@fiscal_year_employee` matching the given employee and fiscal year.

- **New redirects when no fiscal year employee exists**  
  Ensures that requesting `new` without a matching `FiscalYearEmployee` record redirects to the employee page with an appropriate flash alert.

- **Create time off request increases count and redirects**  
  Confirms that posting valid parameters creates a new `TimeOffRequest`, increments the record count by one, and redirects to the employee’s show page.

- **Create with invalid params returns JSON errors**  
  Checks that posting invalid parameters as JSON does not change the database, returns `422 Unprocessable Entity`, and includes an `"errors"` key in the response body.

- **Create success JSON returns created status and payload**  
  Verifies that a valid JSON `POST` returns `201 Created`, includes `"success": true`, and echoes back the new request’s attributes.

- **Show time off request assigns decision breakdown**  
  Tests that the HTML `show` action responds successfully and assigns a non-nil `@decision_breakdown`.

- **Show JSON includes decision breakdown key**  
  Ensures that the JSON `show` response contains `"decision_breakdown"` in its top-level keys.

- **Edit action responds successfully**  
  Verifies that the `edit` action for an existing request renders without error.

- **Update time off request (HTML) persists changes**  
  Confirms that patching valid HTML parameters updates the request’s `reason`, redirects to the employee page, and persists the change on reload.

- **Update with invalid params (JSON) returns errors**  
  Checks that an invalid JSON `PATCH` returns `422 Unprocessable Entity` and includes error messages in the response body.

- **Update success JSON returns OK and updated data**  
  Verifies that a valid JSON `PATCH` returns `200 OK`, includes `"success": true`, and reflects the updated `reason`.

- **Supervisor decision “approve” sets all dates to approved**  
  Ensures that invoking the supervisor’s `approve` decision marks every associated date as `"approved"` and responds successfully.

- **Supervisor decision “deny” sets all dates to denied**  
  Confirms that invoking the supervisor’s `deny` decision marks every date `"denied"` and returns a success status.

- **Supervisor decision “more_info” sets additional information date**  
  Tests that choosing `more_info` populates `additional_information_date` on the request and responds successfully.

- **Supervisor decision invalid returns error**  
  Verifies that an unrecognized decision value returns `422 Unprocessable Entity` with an `"Invalid decision type"` error.

- **Update single date decision persists change**  
  Checks that the `update_date` endpoint updates one date’s `decision`, responds successfully, and persists on reload.

- **Update date with invalid decision returns error**  
  Ensures that patching an invalid decision on a date returns `422 Unprocessable Entity` with an error message.

- **Update all dates decisions marks every date**  
  Confirms that the `update_all` endpoint applies a valid decision to all dates and responds successfully.

- **Update all with invalid decision leaves previous state**  
  Tests that supplying an invalid decision to `update_all` returns `204 No Content` and retains the existing date decisions.

- **Manage action for supervisor loads request and supervisor**  
  Verifies that the supervisor’s `manage` view responds successfully and assigns both `@supervisor` and `@request`.

- **Create redirects HTML when fiscal year employee invalid**  
  Ensures that posting with a non-existent `fiscal_year_employee_id` via HTML redirects back with a “Invalid fiscal year selected.” alert.

- **Create returns JSON 422 when fiscal year employee invalid**  
  Checks that the same invalid `fiscal_year_employee_id` via JSON returns `422 Unprocessable Entity` and includes the selection error.

- **Update invalid params through JSON returns errors**  
  Tests that a JSON `PATCH` with nil reason and no days returns `422 Unprocessable Entity` with error details.

- **Update date rejects “waiting_information” as invalid enum**  
  Confirms that passing an invalid enum (`waiting_information`) to `update_date` raises an `ArgumentError`.

- **Admin manage page loads for administrators**  
  Verifies that the admin’s `manage` action responds successfully and assigns the correct `@request`.

- **Admin bulk approve (update_all) returns no_content and updates all**  
  Checks that the admin’s `update_final_all` with `"approved"` returns `204 No Content`, sets every date to approved, and updates both `request_status` and `final_decision`.

- **Admin bulk deny with non-approved decision still works**  
  Ensures that supplying an invalid final decision returns `204 No Content`, marks dates denied, and updates status and final_decision accordingly.

- **Admin can update single date and finalize on update_date**  
  Confirms that the admin’s `update_final_date` sets a date decision, populates `final_decision_date`, and marks `request_status` and `final_decision`.

- **Model `status_caption` covers all branches**  
  Tests the human-readable `status_caption` method for `pending`, `waiting_information`, `supervisor_reviewed`, and `decided` states.

- **Model `final_decision_caption` enum mapping**  
  Verifies that the `final_decision_caption` method returns correct strings for `approved`, `denied`, and `undecided`.

- **Model `ready_for_final_decision?` logic**  
  Checks that the request is ready for final decision only when supervisor-reviewed and not yet decided, and false otherwise.

- **Model `update_status!` covers all date-decision combinations**  
  Ensures that `update_status!` correctly calculates `request_status` and `final_decision` for various mixes of pending, approved, and denied dates.

- **Model validation rejects dates outside fiscal year**  
  Confirms that adding a date before the fiscal year’s start makes the request invalid and adds an appropriate base error.  

# View Tests
To test the views, end-to-end testing was performed using Cypress. By specifying the HTML elements and actions, you can simulate how a user would interact with the application, and catch any errors in testing due to unexpected behaviors caused by issues with the view, login, controller logic, or models. 


**Environment Info:**
- **Cypress Version:** 14.5.0  
- **Browser:** Electron 130 (headless)  
- **Node Version:** v24.1.0  
- **Specs Found:** 3  
- **Searched Pattern:** `cypress/e2e/**/*.cy.{js,jsx,ts,tsx}`  

---

## 🧪 Specs Run Results

| Spec File                    | Duration | Tests | ✅ Passing | ❌ Failing | 🔄 Pending | ⏭️ Skipped |
|-------------------------------|----------|-------|------------|------------|------------|------------|
| `admin_dashboard.cy.js`       | 00:45    | 1     | 1          | 0          | 0          | 0          |
| `employee_dashboard.cy.js`    | 00:07    | 1     | 1          | 0          | 0          | 0          |
| `supervisor_dashboard.cy.js`  | 00:03    | 1     | 1          | 0          | 0          | 0          |

**✅ All specs passed!**  
⏱️ **Total Duration:** 00:56  
🧪 **Total Specs:** 3  
🎉 **All Passed:** Yes
