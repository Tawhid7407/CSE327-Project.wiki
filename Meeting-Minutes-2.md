# Meeting Minutes 2

## Date/Location

[14-AUG-2026], Google Meet (Online)

---

## Attendees

- [Towhidul Islam] ([TI])
- [Md. Al-Amin] ([AA])
- [Subaita Maryam] ([SM])
- [Atika Sharmin] ([AS])

**Start Time:** [9:30 pm]  
**End Time:** [10:30 pm]

---

## Decisions

- Discussed the importance of **Unit Testing** for the MediConnect project.
- Python's built-in **`unittest`** framework was selected for writing and running unit tests.
- Agreed that unit testing will focus on small, independent, and testable units of functionality within the project.
- Each team member will be responsible for writing unit tests for the features or modules they implement.
- Test cases should use descriptive names beginning with `test_`.
- Unit tests should verify expected behavior and important failure or edge cases where applicable.
- Members agreed to run their unit tests before considering their assigned feature complete.
- Unit test results and the overall testing approach will be documented in the GitHub Wiki.
- Existing project functionality was reviewed to identify suitable areas for unit testing, including user role helpers, model string representations, and other feature-specific logic.

---

## Actions

- Identify testable functions and model methods within each assigned feature.
- Write unit tests using the `unittest` framework.
- Run the tests locally and verify that all relevant test cases pass.
- Fix any failing tests or related implementation issues.
- Push the completed unit test files to the GitHub repository.
- Review unit tests written by other team members when necessary.
- Document the unit testing process and results in the GitHub Wiki.

---

## Task Allocation

| Action | Allocated Team Member(s) | Deadline |
|---|---|---|
| Write unit tests for Accounts / User functionality | [AA] | [18-AUG-2026] |
| Write unit tests for Doctor functionality | [AS] | [18-AUG-2026] |
| Write unit tests for Appointment functionality | [SM] | [18-AUG-2026] |
| Write unit tests for Notifications / Feedback / Reports / Departments | [TI] | [18-AUG-2026] |
---

## Next Steps

- Complete the assigned unit tests within the agreed deadline.
- Run the complete test suite and verify the results.
- Address any failing test cases.
- Push the final test implementation to GitHub.
- Discuss testing progress and remaining issues in the next meeting.

---