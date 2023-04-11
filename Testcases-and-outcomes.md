## Tests: 

### Requirement 1: Authentication
test logging into and out of users, as well with creation of users so that they can login/out

* test_register_page_status_code - tests that the registration page exists by asserting that the page should respond with a 200 status code. Result - True

* test_register_page_contains_form - tests the validity of the form, that the middle ware properly communicates and is submit-able. Result - True

* test_register_page_form_submission - tests creating a user by creating an account with valid credentials and that the object actually exists. Result - True

* test_register_page_form_submission_invalid - tests that a user should NOT exist with invalid credentials. Assert that a a user with the invalid credentials should be false when searched for.  Result - True

* test_login_success - tests logging in with a user that does exist in the database, and that they should be redirected to home upon success. (redirect means successful login, otherwise invalid). Result - True

* test_login_failure - tests logging in with a user that has invalid credentials. Should not redirect to home, but instead back to itself to indicated success. Result - True

* test_logout_success - tests that a user can logout. logs the user in setup in, and then logs them out, and Asserts that they were redirected to "home". Results - True

### Requirement 2: Administration

### Requirement 3: Seller

### Requirement 4: Customer

* Not yet implemented