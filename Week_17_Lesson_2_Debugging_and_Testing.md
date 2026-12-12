# Debugging & Testing
## Week 17 · Lesson 2 of 2

**Course:** Web Systems and Technologies (WST)  
**Project:** Week 12 API  
**Local project:** `C:\xampp\htdocs\week12`  
**Local URL:** `http://localhost/week12/`  
**Git branch:** `week17-debugging`

---

## Lesson Overview

This lesson practices three debugging and testing skills:

1. Reproducing a bug and narrowing down its cause with Git.
2. Using browser Developer Tools and PHP error logs to investigate failures.
3. Writing automated tests and a manual test checklist.

> **Evidence integrity:** The Git baseline and source-code inspection are confirmed from the terminal output shared during this work. The later activities are documented below, but must only be marked complete after they have actually been performed and their evidence has been captured.

---

# Task 1 — Break It, Then Find It

## Objective

Introduce controlled regressions on a separate Git branch, observe their effects, and use Git history to locate the changes that caused them.

## Project and Git preparation

The project folder was initialized as a Git repository.

Commands used:

```powershell
cd C:\xampp\htdocs\week12
git init
git branch -M main
git add .
git status
```

The baseline commit was created:

```powershell
git commit -m "chore: establish Week 12 debugging baseline"
```

A separate debugging branch was created:

```powershell
git switch -c week17-debugging
```

### Confirmed Git state

The terminal showed:

```text
week17-debugging
9267357 (HEAD -> week17-debugging, main) chore: establish Week 12 debugging baseline
On branch week17-debugging
nothing to commit, working tree clean
```

This confirms that the baseline commit exists and that the working tree was clean at that point. The branch and `main` both pointed to the baseline commit when checked.

## Source code inspected

File: `api/students.php`

The endpoint handles:

- GET requests for student records.
- Pagination through `page` and `per_page`.
- Prepared SQL statements.
- POST requests for creating students.
- Validation of name, email, and year level.
- Duplicate-email handling.
- Unsupported HTTP methods.

The original student query used ascending ID order:

```php
'SELECT id, name, email, year_level FROM students ORDER BY id ASC LIMIT :limit OFFSET :offset'
```

## Bug investigation record

Use this table to record each deliberate change and its observed result. Do not invent results.

| Step | Expected behavior | Actual observation | Finding |
|---|---|---|---|
| Baseline | Student records load in ascending ID order. | [Record the actual result.] | [Record whether the baseline worked.] |
| Bug 1 | Student records remain in ascending ID order. | [Record the actual result after the change.] | [Identify the cause.] |
| Bug 2 | [Describe the expected behavior.] | [Record the actual result.] | [Identify the cause.] |
| Bug 3 | [Describe the expected behavior.] | [Record the actual result.] | [Identify the cause.] |

### Reproduction and debugging notes

For every bug, record:

1. **Reproduction:** The exact URL, action, or request that causes the problem.
2. **Expected result:** What should happen.
3. **Actual result:** What happened instead.
4. **Narrowing:** Which file, function, request, or line was investigated.
5. **Hypothesis:** The suspected reason for the failure.
6. **Test:** The change or check used to confirm the hypothesis.
7. **Resolution:** The correction and the result after retesting.

### Git bisect commands

After there are known-good and known-bad commits, Git can identify the commit that introduced a regression.

```powershell
git log --oneline
git bisect start
git bisect bad
git bisect good 9267357
```

At each commit selected by Git, reproduce the same test and mark the result:

```powershell
git bisect good
```

or:

```powershell
git bisect bad
```

When Git identifies the first bad commit:

```powershell
git bisect reset
```

**Important:** `git bisect` is meaningful only after multiple commits exist and a repeatable test can distinguish good from bad behavior. The baseline commit alone is not enough to identify a regression.

### Task 1 completion evidence

- [ ] Three deliberate bugs were introduced in separate commits on `week17-debugging`.
- [ ] Each bug has a written reproduction procedure.
- [ ] Expected and actual results were recorded.
- [ ] Git bisect was used to identify a faulty commit.
- [ ] The identified cause and correction were documented.
- [ ] The application was retested after correction.

**Evidence to attach:** terminal screenshots of the commits and bisect result, plus the reproduction notes.

---

# Task 2 — Browser Developer Tools and PHP Error Logs

## Objective

Use browser Developer Tools to inspect the Console, Network, Elements, Sources, and Application panels, then investigate a controlled server-side HTTP 500 error through the PHP/Apache error log.

## Application under test

```text
http://localhost/week12/app.html
```

API endpoint:

```text
http://localhost/week12/api/students.php
```

The API is protected by the `X-API-Key` request header. Do not include a real API key in screenshots or submitted documentation.

## Evidence checklist

### 1. Console panel

**What to do:**

1. Open the application in Chrome.
2. Press `F12`.
3. Select **Console**.
4. Reproduce a controlled JavaScript error in the test environment.
5. Capture the error message and relevant source location.

**Observation:** [Write the exact error and explain what caused it.]

**Screenshot:** `[Insert Console screenshot here]`

### 2. Network panel

**What to do:**

1. Open Developer Tools and select **Network**.
2. Reload the application.
3. Perform an action that calls the students API.
4. Select the API request.
5. Record its HTTP status and inspect the Response tab.

**Observation:**

- Request: [Record request URL or endpoint.]
- HTTP status: [Record actual status.]
- Response body: [Record a safe, relevant excerpt.]

**Screenshot:** `[Insert Network screenshot showing status and response here]`

### 3. Elements panel — CSS specificity

**What to do:**

1. Select **Elements**.
2. Inspect an element whose style is being overridden.
3. Look at the Styles panel.
4. Identify the winning CSS declaration and the crossed-out declaration.
5. Record the selectors and explain why one declaration wins.

**Observation:** [Record the selectors, declarations, and reason for the specificity result.]

**Screenshot:** `[Insert Elements screenshot here]`

### 4. Sources panel — breakpoint and Scope

**What to do:**

1. Select **Sources**.
2. Open the JavaScript file used by the page.
3. Set a breakpoint inside a function.
4. Trigger the function.
5. When execution pauses, inspect the **Scope** panel and record the relevant local variables.

**Observation:** [Record the function, breakpoint line, and useful Scope values.]

**Screenshot:** `[Insert Sources screenshot showing paused execution and Scope here]`

### 5. Application panel — session cookie

**What to do:**

1. Select **Application**.
2. Expand **Storage** and select **Cookies** for the local site.
3. Inspect the cookie information, if the application creates a session cookie.
4. Record the actual `HttpOnly`, `Secure`, and `SameSite` values.
5. Do not copy session-cookie values into the report.

**Observation:**

- Cookie name: [Record name only, not its value.]
- HttpOnly: [Actual value.]
- Secure: [Actual value.]
- SameSite: [Actual value.]
- If no session cookie exists, state that no session cookie was present.

**Screenshot:** `[Insert Application screenshot with cookie flags visible; hide cookie values.]`

## Controlled PHP HTTP 500 investigation

**Safety:** Perform this only on the local XAMPP project and on the debugging branch. Back up the target file first. Do not introduce the error on a live or public server.

**Procedure:**

1. Identify a local PHP endpoint used by the application.
2. Back up the file before changing it.
3. Introduce one temporary, controlled PHP error.
4. Request the endpoint locally.
5. Confirm that the response is HTTP 500.
6. Open the Apache/PHP error log in the XAMPP installation.
7. Find the matching error entry and record its timestamp, message, file, and line.
8. Restore the original PHP file.
9. Request the endpoint again and confirm that it works.

Common XAMPP Apache error log location:

```text
C:\xampp\apache\logs\error.log
```

PowerShell command to inspect recent entries:

```powershell
Get-Content C:\xampp\apache\logs\error.log -Tail 50
```

**Actual HTTP status:** [Record the observed status.]  
**Actual log entry:** [Paste a sanitized log line.]  
**PHP file and line:** [Record the actual file and line.]  
**Root cause:** [Explain the actual cause.]  
**After restoring the file:** [Record the retest result.]

**Screenshot:** `[Insert HTTP 500 evidence and relevant error-log evidence here.]`

### Task 2 completion evidence

- [ ] Console error captured and explained.
- [ ] Network request status and response body captured.
- [ ] Elements CSS specificity conflict captured and explained.
- [ ] Sources breakpoint paused with Scope visible.
- [ ] Application cookie flags inspected and recorded.
- [ ] A controlled local PHP HTTP 500 was reproduced.
- [ ] The corresponding error-log entry and PHP source line were identified.
- [ ] The temporary error was removed and the endpoint retested.

---

# Task 3 — Automated Tests and Manual Test Checklist

## Objective

Choose a logic-heavy function, write at least six automated tests using a `check()` pattern, include boundary and invalid inputs, observe at least one failing test, correct the defect, and create `TESTS.md` with an 8–12-row manual checklist.

## Selected function

Suggested function: student input validation in `api/students.php`.

The endpoint currently validates:

- Name must be a non-empty string.
- Name must not exceed 100 characters.
- Email must be valid and no longer than 120 characters.
- Year level must be an integer from 1 to 5.

For a cleaner unit-testing exercise, move the validation logic into a standalone function in a separate file, then include that file from the endpoint. Keep the function independent of the database so it can be tested without inserting records.

## Suggested test cases

The final test cases must match the actual function signature and behavior.

| Test | Input category | Expected result |
|---|---|---|
| 1 | Valid student data | Accepted |
| 2 | Empty name | Rejected |
| 3 | Zero year level | Rejected |
| 4 | Blank email string | Rejected |
| 5 | Invalid email format | Rejected |
| 6 | Wrong-type name, such as an array | Rejected |
| 7 | Year level above the allowed maximum | Rejected |
| 8 | Name longer than 100 characters | Rejected |

The task requires at least six tests. The eight cases above provide additional boundary coverage.

## Example `check()` pattern

Use a small test helper that counts passed and failed checks. Adapt the tested function name and expected values to the implementation.

```php
<?php
declare(strict_types=1);

require __DIR__ . '/validation.php';

$passed = 0;
$failed = 0;

function check(string $label, bool $condition): void
{
    global $passed, $failed;

    if ($condition) {
        echo "[PASS] {$label}\n";
        $passed++;
    } else {
        echo "[FAIL] {$label}\n";
        $failed++;
    }
}

// Add tests that call the real validation function here.
// Example format:
// check('Rejects an empty name', !validate_student_input('', 'a@example.com', 1));

echo "\nPassed: {$passed}\n";
echo "Failed: {$failed}\n";

exit($failed === 0 ? 0 : 1);
```

Run the test file from PowerShell:

```powershell
php tests.php
```

If PHP is not available in the terminal PATH, use the XAMPP PHP executable:

```powershell
C:\xampp\php\php.exe tests.php
```

**Failing test and bug found:** [Record the test that failed on the first run and the actual defect it revealed.]  
**Correction:** [Describe the code change.]  
**Final test result:** [Record the actual passing/failed totals.]

## Manual test checklist — `TESTS.md`

Create a file named `TESTS.md` in the Week 12 project root.

Use this 10-row checklist and mark each item only after performing it:

| # | Manual test | Expected result | Actual result / notes | Done |
|---:|---|---|---|:---:|
| 1 | Open the Week 12 application. | Page loads without a fatal error. | [Record result.] | [ ] |
| 2 | Load the student list. | Student records are displayed. | [Record result.] | [ ] |
| 3 | Request a single existing student. | Correct student data is returned. | [Record result.] | [ ] |
| 4 | Request a student ID that does not exist. | A suitable not-found response is returned. | [Record result.] | [ ] |
| 5 | Submit valid student data. | Student is created successfully. | [Record result.] | [ ] |
| 6 | Submit a blank student name. | Request is rejected with a validation response. | [Record result.] | [ ] |
| 7 | Submit an invalid email. | Request is rejected with a validation response. | [Record result.] | [ ] |
| 8 | Submit an already registered email. | Duplicate is rejected without creating another record. | [Record result.] | [ ] |
| 9 | Request a protected endpoint without an API key. | Request is unauthorized. | [Record result.] | [ ] |
| 10 | Request a protected endpoint with a valid API key. | Request succeeds. | [Record result.] | [ ] |

Do not put a real API key in `TESTS.md`, screenshots, or Git commits.

## Commit the test documentation

After completing and checking the manual test rows:

```powershell
git add tests.php validation.php TESTS.md
git commit -m "test: add student validation tests and manual checklist"
```

Only include files that actually exist. If the validation function is kept in a different filename, stage that actual filename instead.

### Task 3 completion evidence

- [ ] At least six automated tests were written.
- [ ] Tests include empty, zero, blank-string, and wrong-type inputs.
- [ ] At least one test failed on the first run.
- [ ] The bug was corrected.
- [ ] All automated tests pass after the correction.
- [ ] `TESTS.md` contains 8–12 manual test rows.
- [ ] Every manual test row was performed and checked.
- [ ] The test files and `TESTS.md` were committed.

---

# Final Verification

Run these commands after all tasks have been completed:

```powershell
cd C:\xampp\htdocs\week12
git status
git log --oneline --decorate -10
php tests.php
```

If needed, use:

```powershell
C:\xampp\php\php.exe tests.php
```

## Final submission checklist

- [ ] Task 1 debugging record completed.
- [ ] Three bug-introduction commits documented.
- [ ] Git bisect result recorded.
- [ ] Task 2 has five DevTools screenshots.
- [ ] PHP HTTP 500 error-log evidence recorded.
- [ ] Temporary PHP error removed.
- [ ] Automated tests pass.
- [ ] `TESTS.md` contains 8–12 completed manual checks.
- [ ] Final Git history reviewed.
- [ ] No credentials, API keys, or session-cookie values are included in the submission.

## Reflection

Complete these statements using your actual experience:

1. The most difficult bug to locate was: [Your answer.]
2. The clue that helped identify its cause was: [Your answer.]
3. The Developer Tools panel I found most useful was: [Your answer.]
4. The automated test that caught a defect was: [Your answer.]
5. One debugging habit I will use in future projects is: [Your answer.]

---

**End of Week 17 · Lesson 2 documentation**

This document is a complete activity record structure. Replace every bracketed note with the actual result and attach the required screenshots before submitting it as completed work.
