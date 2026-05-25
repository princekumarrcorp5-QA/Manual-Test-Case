# Scenario
You are testing the login functionality of a web application. The login page contains:
- Username field
- Password field  
- Login button
- An error message displayed for invalid login attempts
- A "Remember Me" checkbox
- A "Forgot Password" link

# Task
Write 5-10 test cases for the login functionality, covering both positive and negative scenarios.

Use the following template for each test case:

## Test Case Template
- **Test Case ID:** A unique identifier for the test case
- **Title:** A brief description of the test case
- **Pre-conditions:** Any setup required before running the test
- **Test Steps:** Step-by-step instructions to execute the test
- **Expected Result:** The expected outcome for the test
- **Actual Result:** Leave this blank (to be filled during actual execution)
- **Priority:** Assign a priority (High/Medium/Low)
- **Remarks:** Any additional comments

# Solution
TODO: Your solution goes below
<!-- <Write your solution here> -->

<!TC_001: valid credential-> Login
  successful, dashboard load , High
  
  TC_002: Wrong password->Error"Invalid credential" , High
  
  TC_003:Empty username->Error"username required",High
  
  TC_004:Empty password->Error "Password required", High
  
  TC_005:Remembered me checked-> Auto-login on browser reopen, Medium
  TC_006:Click forget password-> Reset email sent, High
  TC_007:Invalid email format-> error" Invalid email", Medium
  TC_008:3 Wrong attempts->Account locked, High
  TC_009:SQL injection attempt->Login fails,secure ,High
  TC_010:15 min idle-> Session timeout,rediect to login, Medium>
