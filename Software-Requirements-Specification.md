# Chapter 3

## Requirements

### 3.1 Functional Requirements

### 1. As a Patient

**I want to** register for a new account on **MediConnect**

**So that** I can start booking appointments and managing my health records.

#### Confirmation

- The user provides:
  - Username
  - Full Name
  - Email Address
  - Phone Number
  - Password
  - Confirm Password
- The email address must be unique.
- The password must satisfy the minimum security requirements.
- After successful registration:
  - A patient account is created.
  - The user is redirected to the Login page.
- The patient can log in immediately without administrator approval.

---

### 2. As a Doctor

**I want to** register for a doctor account

**So that** I can begin providing consultations after administrator verification.

#### Confirmation

- The doctor completes the registration form.
- Selects the **Doctor** role.
- The account remains **Pending** until approved by an administrator.
- The system displays a pending approval message.
- Login is restricted until approval.

---

### 3. As a Registered User

**I want to** log in and log out securely

**So that** only I can access my dashboard and personal records.

#### Confirmation

- Enter username and password.
- Invalid credentials display a generic error message.
- Successful login redirects the user to the correct dashboard.
- Logout immediately ends the current session.


### 4. As a Registered User

**I want to** reset my forgotten password via email

**So that** I can recover access without needing to contact an administrator.

#### Confirmation

- The user enters the email address associated with the account on the **Forgot Password** page.
- If the email matches a registered account, the system sends a one-time password reset link to the user's email.
- Clicking the reset link opens a page where the user can create a new password.
- The new password must meet the same security requirements as during registration.
- After successfully resetting the password, the user can log in using the new password.
- Password reset links automatically expire after a short period for security purposes.

---

### 5. As a Registered User

**I want to** update my profile information and change my password from inside the system

**So that** I can keep my details current without having to re-register.

#### Confirmation

- The profile page displays the user's:
  - First Name
  - Last Name
  - Email Address
  - Phone Number
  - Profile Picture
- The user can edit and save any of the above information.
- The password change form requires:
  - Current Password
  - New Password
  - Confirm New Password
- If the current password is incorrect or the new passwords do not match, the update is rejected.
- Patients can additionally update:
  - Age
  - Gender
  - Blood Group
- Doctors can additionally update:
  - Department
  - Specialization
  - Qualification
  - Years of Experience
  - Consultation Fee
  - Biography

---

### 6. As a Patient

**I want to** search for a doctor by name, specialization, or department

**So that** I can find a professional suited to my needs.

#### Confirmation

- The doctor directory displays all approved and currently available doctors.
- Users can search doctors by:
  - Doctor Name
  - Specialization
- Users can filter doctors using the Department dropdown.
- Only doctors who are both:
  - Approved by the administrator
  - Marked as available
  are shown in the search results.
- If no doctor matches the search criteria, the system displays a friendly **"No Results Found"** message.

---

### 7. As a Patient

**I want to** view a doctor's complete public profile

**So that** I can make an informed choice before booking an appointment.

#### Confirmation

- The doctor's profile displays:
  - Full Name
  - Department
  - Specialization
  - Qualification
  - Years of Experience
  - Consultation Fee
  - Biography
- The doctor's weekly availability schedule is shown with start and end times for each day.
- The profile displays:
  - Average Rating (Out of 5)
  - Total Number of Reviews
- The ten most recent patient reviews are displayed.
- Logged-in patients can click the **Book Appointment** button.
- Visitors who are not logged in are prompted to log in before booking.

---

### 8. As a Patient

**I want to** book an appointment with a selected doctor

**So that** I can secure a consultation slot.

#### Confirmation

- The appointment booking form requires:
  - Preferred Date
  - Preferred Time
  - Reason for Visit / Symptoms
- The system does not allow appointments to be booked for past dates.
- After submission:
  - The appointment is created with the **Pending** status.
  - The selected doctor receives an instant notification.
- The patient is redirected to the **My Appointments** page where the new appointment is listed.

---

### 9. As a Patient

**I want to** review all my past and upcoming appointments in one place

**So that** I can keep track of my medical activities.

#### Confirmation

- The appointments page lists all appointments created by the patient.
- Appointments are sorted from newest to oldest.
- Each appointment displays:
  - Doctor Name
  - Appointment Date
  - Appointment Time
  - Reason for Visit
  - Current Status
- Appointment status is represented using colored badges for easy identification.
- Completed appointments include a link to view the associated prescription, if available.

---

### 10. As a Patient

**I want to** cancel an appointment that has not yet taken place

**So that** I can free up the slot when my plans change.

#### Confirmation

- Appointments can only be cancelled when their status is:
  - Pending
  - Approved
- Before cancellation, the system asks for confirmation.
- Once cancelled:
  - The appointment status changes to **Cancelled**.
  - The doctor receives a cancellation notification.
- Completed, Rejected, or already Cancelled appointments cannot be cancelled again.

---

### 11. As a Patient

**I want to** view and download my prescriptions

**So that** I have a permanent digital record of my treatment.

#### Confirmation

- The prescriptions page lists every prescription associated with the patient's completed appointments.
- Each prescription displays:
  - Doctor Name
  - Appointment Date
  - Diagnosis Summary
- Opening a prescription shows:
  - Full Diagnosis
  - Prescribed Medicines
  - Doctor's Advice
  - Follow-up Date (if available)
- A **Print Prescription** button generates a printer-friendly version.
- Prescription access is restricted to:
  - The Patient
  - The Issuing Doctor
  - Administrators

