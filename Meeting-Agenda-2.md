# Meeting Agenda 2

## 📅 Date/Location

[14-AUG-2026] — Google Meet (Online)

---

## 📝 Information Updates/Reminders (10 mins)

The team will discuss the importance of **Unit Testing** for the MediConnect (Doctor Appointment Management System) project.

All members should understand the purpose of unit testing and how it will be applied to the project's Django codebase.

Each team member will be responsible for writing and maintaining unit tests for the features or modules they implement.

The team will use Python's built-in `unittest` framework for testing individual units of functionality.

---

## ✅ Decisions Needed (20 mins)

- Finalize the unit testing framework to be used for the project.
- Decide which features and modules require unit tests.
- Assign each feature/module to the corresponding team member for unit test implementation.
- Decide on the basic testing standards, including test naming conventions and test structure.
- Discuss how unit tests will be executed and verified before code is considered complete.
- Agree that new features should include relevant unit tests before being finalized.

---

## 📌 General Items (15 mins)

- Review the existing features and identify suitable functions, model methods, and business logic for unit testing.
- Each member will write unit tests for the features they are responsible for.
- Test cases should cover both expected successful behavior and important failure/edge cases where applicable.
- Use descriptive test method names beginning with `test_`.
- Keep tests independent and focused on one behavior at a time.
- Run the unit test suite before pushing major changes to GitHub.
- Document the testing approach in the GitHub Wiki.
- Review unit tests written by other members when necessary.

---

## 🧪 Unit Testing Task Allocation

| Task / Feature Area | Allocated Team Member(s) | Deadline |
|---|---|---|
| Accounts / User-related functionality | [AA] | [14-AUG-2026] |
| Doctor-related functionality | [AS] | [14-AUG-2026] |
| Appointment-related functionality | [SM] | [14-AUG-2026] |
| Medical History / Reviews | [SS] | [14-AUG-2026] |
| Notifications / Feedback / Reports / Departments | [TI] | [14-AUG-2026] |

---

## 🚀 Action Items & Next Steps (10 mins)

- Each member will identify the testable functionality within their assigned feature.
- Write and run the required unit tests using the agreed testing framework.
- Commit and push the unit test files to the GitHub repository.
- Review the test results and fix any failing tests.
- Discuss the overall unit testing progress in the next meeting.
- Update the GitHub Wiki with the final unit testing approach and results.

---

💡 **Ensure that every team member tests the functionality they are responsible for and keeps the unit tests updated when the corresponding feature changes.**