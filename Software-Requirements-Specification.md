### 12. As a patient

**I want to** maintain a personal medical history log

**so that** I can share past conditions with any doctor I consult in the future.

#### Confirmation

- The medical history page shows a chronological list of conditions the patient has recorded.
- Each entry captures a condition name, the date of diagnosis, and free-text notes.
- The patient can add new entries or delete existing ones at any time.
- Only the owner sees their history; no doctor or other patient can access it.

---

### 13. As a patient

**I want to** leave a rating and comment for a doctor after a completed consultation

**so that** I can share my experience and help other patients decide.

#### Confirmation

- The review form is only accessible after the patient has at least one completed appointment with the given doctor.
- The form accepts a rating from one to five stars and an optional written comment.
- Each patient can leave exactly one review per doctor; submitting again updates the same review rather than creating a duplicate.
- The submitted review contributes immediately to the doctor's public average rating.

---

### 14. As a doctor

**I want to** manage my professional profile and weekly availability

**so that** patients see accurate information before booking.

#### Confirmation

- The doctor can update department, specialization, qualification, years of experience, consultation fee, and biography from the profile page.
- An **"Available"** toggle lets the doctor become temporarily invisible in the public directory without deleting the account.
- The availability page lets the doctor add or remove recurring weekly slots, each defined by a weekday, start time, and end time.
- Attempting to add a slot whose end time is not after its start time is rejected with a validation message.
- Attempting to add a slot identical to an existing one produces a friendly **"slot already exists"** message.

---

### 15. As a doctor

**I want to** review and act on the appointment requests I receive

**so that** I can manage my consultation queue.

#### Confirmation

- The appointments management page lists every appointment addressed to the doctor, filterable by status.
- Pending appointments offer **"Approve"** and **"Reject"** actions.
- Approved appointments offer a **"Mark Complete"** action.
- Completed appointments offer a **"Write Prescription"** action if none has been written yet.
- Every action dispatches a notification to the patient describing the outcome.

---

### 16. As a doctor

**I want to** write a prescription for a completed consultation

**so that** my patient has a digital record to follow.

#### Confirmation

- The prescription form becomes available only after the appointment has been marked completed.
- The form accepts a diagnosis, a list of medicines (one per line), optional advice, and an optional follow-up date.
- Each completed appointment can carry exactly one prescription.
- Submitting the form saves the prescription and sends a notification to the patient with a direct link to it.

---

### 17. As a doctor

**I want to** see the reviews left by my patients

**so that** I understand how my consultations are being received.

#### Confirmation

- The reviews page shows every review written about the doctor, newest first.
- Each entry displays the patient's name, star rating, comment, and submission date.
- The current average rating and total review count are shown above the list.
- Reviews are read-only from the doctor's side; no reply or edit action is available in this release.

---

### 18. As an administrator

**I want to** review pending doctor registrations and approve or reject each one

**so that** only verified professionals gain access to the platform.

#### Confirmation

- The doctor management page lists every doctor account, with filters for **"Pending"** and **"Approved"** states.
- Approving an account changes its status to approved and sends a confirmation notification to the doctor.
- The doctor cannot log in until this approval has taken place.
- Rejecting a pending account removes it from the system.
- Every state-changing action prompts for confirmation before it is finalized.

---

### 19. As an administrator

**I want to** manage the catalog of medical departments

**so that** doctors can be categorized correctly and patients can filter their searches.

#### Confirmation

- The department page lists every department with its name, description, and icon reference.
- The administrator can add a new department, edit an existing one, or delete one.
- Deleting a department does not remove the doctors previously assigned to it; those doctors simply become unassigned and can be edited to pick a new department.
- Department names must be unique across the catalog.

---

### 20. As an administrator

**I want to** view a summary dashboard of the whole platform

**so that** I can monitor overall system health and activity at a glance.

#### Confirmation

- The dashboard shows the total number of users, approved doctors, pending doctors, patients, departments, and appointments.
- Appointment counts are further split by status.
- The five most recently created appointments and the five most recent feedback messages appear beneath the summary numbers.
- A dedicated reports page breaks the same data down by department and by appointment status.

---

### 21. As a visitor

**I want to** send a message through a public contact form

**so that** I can ask a question or share feedback without registering.

#### Confirmation

- The contact form is accessible to anyone, whether logged in or not.
- The visitor supplies a name, email, subject, and message body.
- Successful submission produces a confirmation message on the same page.
- Logged-in visitors see their name and email pre-filled in the form for convenience.
- Every submission is stored and appears in the administrator's feedback inbox.

---

### 22. As a logged-in user

**I want to** see dashboard notifications for events that concern me

**so that** I never miss an important status change.

#### Confirmation

- A bell icon in the top navigation bar shows a numeric badge with the count of unread notifications.
- Clicking the bell reveals the five most recent notifications with links to the relevant page.
- A dedicated **"Notifications"** page lists the full history and marks every entry as read on view.
- Notifications are role-specific:
  - Doctors receive booking, cancellation, and approval events.
  - Patients receive status-change and prescription events.
  - Administrators do not receive notifications.