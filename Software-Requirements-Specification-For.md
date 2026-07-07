# MediConnect-Doctor Appointment System


---

## Prepared by

Towhidul Islam - 2212172042  
Subaita Maryam  - 2222743642  
Md. Al-Amin  - 2131585642  
Atika Sharmin - 2412562642
SADMAN SAMI - 2231223642

<br><br>

**North South University**  
**Software Engineering (CSE - 327)**  
**7 July 2026**

---

# Revision History

| Revision | Date | Author(s) | 
|:--------:|:----------:|------------------|
| 1.0 | 1.07.2026 | Towhidul Islam | 
| 2.0 | 2.07.2026 | Subaita Maryam | 
| 3.0 | 3.07.2026 | Md. Al-Amin | 
| 4.0 | 4.07.2026 | Atika Sharmin | 
| 5.0 | 5.07.2026 | SADMAN SAMI | 

# Chapter 1

## Introduction

Access to timely medical consultation has become one of the most critical challenges in modern healthcare, particularly in densely populated countries such as Bangladesh, where hospital queues, limited appointment slots, and fragmented patient records often delay proper treatment. Traditional appointment booking—done through phone calls, walk-ins, or paper registers—wastes valuable time for both patients and physicians and offers no unified place for individuals to keep track of their consultations, prescriptions, and medical history.

A dependable digital platform that connects patients directly with verified doctors, records every interaction, and preserves it in a structured way can substantially improve the healthcare experience and reduce the operational burden on clinics.

## 1.1 Purpose

The purpose of this project is to build **MediConnect**, a web-based Doctor Appointment System that allows patients to discover certified doctors by specialization, view weekly availability, book consultation slots, receive digital prescriptions after their visits, and maintain a personal record of past appointments and medical conditions.

The platform also gives doctors a workspace to publish their profile, define weekly availability, review booking requests, approve or reject appointments, and issue prescriptions after completed consultations.

Administrators are responsible for verifying newly registered doctors, managing medical departments, moderating public feedback, and monitoring overall system statistics. Together, patients, doctors, and administrators form a unified workflow centered around appointments.

## 1.2 Intended Audience

- Developers
- Project Testers
- Project Supervisor and Evaluators
- Marketing and Deployment Team

## 1.3 Intended Use

### Developers

Developers use this document to understand the complete feature scope of MediConnect before implementation. It explains the system modules, user roles, functional requirements, and expected behavior. It also serves as a reference during future maintenance and feature updates.

### Project Testers

Testers use this specification to prepare functional and non-functional test cases. Each requirement can be converted into positive and negative testing scenarios, including validation of security, browser compatibility, and system performance.

### Project Supervisor and Evaluators

The supervisor and evaluation committee use this document as the primary reference for assessing whether the completed software satisfies its declared scope, functionality, and engineering quality.

### Marketing and Deployment Team

The marketing and deployment team uses this document to prepare product descriptions, demonstrations, feature lists, and deployment materials while ensuring that all published information accurately reflects the implemented system.

## 1.4 Product Scope

MediConnect is a browser-based Doctor Appointment System developed from scratch. It is responsive across desktop, tablet, and mobile devices and provides dedicated dashboards for patients, doctors, and administrators.

### Benefits of the Application

#### Patient Features

- Search doctors by name, specialization, or department.
- View doctor profiles, qualifications, consultation fees, ratings, and availability.
- Book appointments by selecting a preferred date and time.
- Track appointment status and cancel appointments before completion.
- View and print digital prescriptions.
- Maintain a personal medical history.
- Rate and review doctors after completed consultations.

#### Doctor Features

- Publish professional profiles.
- Manage weekly availability.
- Approve, reject, or complete appointments.
- Create and store digital prescriptions.
- Temporarily mark themselves unavailable.

#### Administrator Features

- Verify doctor registrations.
- Manage medical departments.
- Monitor system statistics through an administrative dashboard.

#### General Features

- Visitors can submit feedback using a contact form.
- Logged-in users receive dashboard notifications.

### Objectives

- Provide a reliable digital platform connecting patients with verified doctors.
- Reduce appointment booking time and effort.
- Maintain searchable medical records.
- Enable effective administrative oversight.

### Goals

- Eliminate physical queues for appointments.
- Ensure every listed doctor is verified.
- Provide a consistent experience across all devices.
- Build a scalable platform that supports future features such as online payment, video consultation, and mobile applications.

## 1.5 Risk Definition

- Poor internet connectivity may interrupt user sessions.
- Malicious users may submit spam or invalid appointment requests.
- Heavy traffic may reduce server performance.
- Unauthorized doctors may attempt to bypass the approval process.
- Patients may expose personal medical information by sharing login credentials.
- Third-party libraries such as Django, Bootstrap, or Pillow may require urgent security updates.


Chapter 2: Overall Description

MediConnect is a completely new, standalone web application built to provide a common platform for three types of users: Patients, Doctors, and Administrators. It is not a rebuild or fork of any existing system.

The application is designed to be responsive across modern web browsers and does not require any additional software installation. All persistent data—including user profiles, appointments, prescriptions, medical histories, reviews, and notifications—is stored in the application's database and managed through Django's request-response cycle.

This chapter provides an overview of the system, its users, operating environment, constraints, and assumptions.

2.1 User Classes and Characteristics

MediConnect defines three user roles. Every registered account belongs to exactly one role, and each role has different permissions and features.

Patient

A patient is an individual seeking medical consultation for themselves or another person.

Features
Register through the public sign-up form
Immediate access after registration
Search for doctors
Book appointments
View prescriptions
Maintain medical history
Submit doctor reviews
Doctor

A doctor is a licensed medical professional who provides consultation services.

Features
Register through the public sign-up form
Account remains inactive until administrator approval
Manage consultation schedule
Approve or reject appointment requests
Write prescriptions
Update profile, qualifications, and consultation fee
View patient reviews
Administrator

Administrators manage and supervise the entire platform.

Features
Cannot register publicly
Created only through Django Superuser or another administrator
Approve doctor registrations
Manage medical departments
Moderate feedback
Monitor system activities through the dashboard
2.2 User Needs
Patient Needs

Patients require a simple and convenient way to find suitable healthcare professionals.

Patients need to:

Search doctors by specialization
Check doctor availability
View doctor profiles
Read patient reviews
Book appointments
Access prescriptions anytime
Leave reviews after consultations
Maintain personal medical history
Doctor Needs

Doctors require efficient tools to manage consultations.

Doctors need to:

Review appointment requests
Approve or reject bookings
Publish qualifications
Manage weekly schedules
Update consultation fees
Record diagnoses
Write prescriptions
Provide medical advice
Set follow-up dates
View patient reviews
Administrator Needs

Administrators require complete oversight of the platform.

Administrators need to:

Review doctor registration requests
Approve or reject doctor accounts
Manage departments and specializations
Moderate public feedback
Monitor overall system activity
View administrative dashboard statistics
2.3 Operating Environment
Component	Description
Client Operating System	Windows 10+, macOS, Linux, Android, iOS
Supported Browsers	Google Chrome, Mozilla Firefox, Microsoft Edge, Safari (latest two versions)
Server Language	Python 3.10 or newer
Web Framework	Django 4.2 (LTS)
Database	SQLite (Development), PostgreSQL (Production)
Frontend Technologies	HTML5, CSS3, JavaScript, Bootstrap 5
Web Server	Django Development Server (Local), Gunicorn + Nginx (Production)
2.4 Constraints

The system must satisfy the following constraints:

Developed using Python and the Django Framework
Follow the Model–View–Template (MVT) architecture
Responsive on desktop, tablet, and mobile devices
Completed within the CSE327 Software Engineering course timeline
Passwords stored only using Django's secure password hashing mechanism
Plaintext password storage is prohibited
Deleted accounts, appointments, or departments cannot be restored through an undo feature
No integration with:
Payment gateways
Video conferencing services
SMS gateways
Artificial Intelligence services
2.5 Assumptions

The system is designed under the following assumptions:

Users can read and understand English at a functional level.
Users have access to an internet-connected smartphone, tablet, laptop, or desktop computer.
Doctors registering on the platform possess valid medical qualifications.
Administrator approval assumes that offline verification of doctor credentials has already been completed.
Patients provide accurate consultation information and medical histories.
The hosting server maintains a stable internet connection with sufficient bandwidth to support concurrent users.








# Chapter 3

## Requirements

### 3.1 Functional Requirements

### 1. As a patient

**I want to** register for a new account on MediConnect

**so that** I can start booking appointments and managing my health records.

#### Confirmation

- The user provides a username, full name, email address, phone number, and a password to be confirmed twice.
- The email address must not already be in use by another account.
- The password must meet the minimum strength rules set by the framework.
- Upon successful submission, a patient account and its associated profile are created and the user is directed to the login page.
- The user can log in immediately without any approval step.

---

### 2. As a doctor

**I want to** register for a doctor account

**so that** I can begin providing consultations after verification.

#### Confirmation

- The doctor completes the same registration form as a patient but selects the **"Doctor"** role.
- Upon submission, a doctor profile is created but remains in an unapproved state.
- An informational message notifies the doctor that the account is pending administrator approval.
- Any login attempt made before approval is refused with a clear message explaining the reason.

---

### 3. As a registered user

**I want to** log in and log out securely

**so that** only I can access my dashboard and personal records.

#### Confirmation

- The user enters a username and password on the login page.
- Incorrect credentials produce a clear, non-specific error message that does not reveal which field was wrong.
- On successful login, the user is automatically redirected to the dashboard corresponding to their role.
- The logout action ends the current session immediately and returns the user to the public homepage.

---

### 4. As a registered user

**I want to** reset my forgotten password via email

**so that** I can recover access without needing to contact an administrator.

#### Confirmation

- The user enters the email address associated with the account on the **"Forgot Password"** page.
- If the address matches a registered account, an email containing a one-time reset link is dispatched.
- Following the reset link opens a form for choosing a new password, subject to the same strength rules as registration.
- Once the new password is set, the user can log in normally with it.
- Reset links expire after a short interval to limit exposure.

---

### 5. As a registered user

**I want to** update my profile information and change my password from inside the system

**so that** I can keep my details current without having to re-register.

#### Confirmation

- The profile page shows the user's current first name, last name, email, phone number, and profile picture.
- Any of these fields can be edited and saved.
- The password-change form asks for the current password and the new password twice; a mismatch or wrong current password blocks the change.
- Patients and doctors can, in addition, edit their role-specific fields (age, gender, and blood group for patients; department, specialization, qualification, experience, fee, and biography for doctors).

---

### 6. As a patient

**I want to** search for a doctor by name, specialization, or department

**so that** I can find a professional suited to my need.

#### Confirmation

- The public doctor directory displays a card for every approved and currently available doctor.
- A search input filters cards by matching the query against doctor name and specialization text.
- A department dropdown filters cards to a single specialization category.
- Only doctors who are both administrator-approved and marked available by themselves appear in the results.
- An empty search state displays a friendly **"no results"** message rather than a blank page.

---

### 7. As a patient

**I want to** view a doctor's complete public profile

**so that** I can make an informed choice before booking.

#### Confirmation

- The profile page displays the doctor's name, department, specialization, qualification, years of experience, consultation fee, and biography.
- The doctor's weekly availability schedule is shown as a day-by-day breakdown of start and end times.
- The average patient rating (out of five stars) and the total number of reviews are displayed prominently.
- The ten most recent patient reviews are listed below the profile.
- Logged-in patients see a **"Book Appointment"** button; unauthenticated visitors are prompted to log in first.

---

### 8. As a patient

**I want to** book an appointment with a selected doctor

**so that** I can secure a consultation slot.

#### Confirmation

- The booking form asks for a preferred date, a preferred time, and a short description of the reason or symptoms.
- Dates in the past are rejected during form validation.
- A submitted booking is stored with the status **"Pending"** and the doctor receives an immediate dashboard notification.
- The patient is taken to their appointments list and sees the new request there.

---

### 9. As a patient

**I want to** review all my past and upcoming appointments in one place

**so that** I can keep track of my medical activity.

#### Confirmation

- The appointments list shows every appointment the patient has ever created, sorted by most recent first.
- Each row displays the doctor's name, date, time, reason, and current status.
- A colored badge distinguishes each status at a glance.
- Rows for completed appointments carry a link to the associated prescription, when one exists.

---

### 10. As a patient

**I want to** cancel an appointment that has not yet taken place

**so that** I can free up the slot when my plans change.

#### Confirmation

- The cancel option is offered only when the appointment status is **"Pending"** or **"Approved"**.
- A confirmation prompt appears before the cancellation is finalized.
- Cancelling changes the status to **"Cancelled"** and dispatches a notification to the doctor.
- An appointment that has already been completed, rejected, or cancelled cannot be cancelled again.

---

### 11. As a patient

**I want to** view and download the prescriptions issued to me

**so that** I have a permanent digital record of my treatment.

#### Confirmation

- The prescriptions page lists every prescription associated with the patient's completed appointments.
- Each entry shows the issuing doctor, the appointment date, and a short diagnosis summary.
- Opening a prescription reveals the full diagnosis, prescribed medicines, additional advice, and follow-up date.
- A print button produces a clean paper-friendly copy of the prescription.
- No other patient can access this prescription; access is strictly limited to the associated patient, the issuing doctor, and administrators.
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

## 3.2 Non Functional Requirements

### Performance Requirements

- Any page must render within three seconds under normal network conditions.
- The system must sustain at least fifty simultaneous logged-in users on a single application server without noticeable degradation.
- Database queries on pages listing multiple items (doctor directory, appointment lists, notifications) must be optimized to avoid one-query-per-row patterns.

---

### Security Requirements

- All passwords must be stored as one-way hashes using the framework's default hashing algorithm; plaintext storage is not permitted.
- Every form submission must be protected against Cross-Site Request Forgery through the framework's CSRF token mechanism.
- Access to role-specific dashboards and actions must be enforced on the server side; hiding a button in the interface is not sufficient.
- A patient must not be able to view another patient's prescriptions or medical history under any circumstance.
- A doctor must not be able to see appointments addressed to another doctor.
- Session cookies must be marked HTTP-only to prevent access from client-side scripts.

---

### Usability Requirements

- The interface must be operable on screens as small as three hundred and twenty pixels wide.
- Every form must display specific, understandable error messages next to the offending field.
- Every destructive action must ask for confirmation before it is finalized.
- The color palette and iconography must remain consistent across all pages of the application.

---

### Reliability Requirements

- The application must not lose any data submitted through a valid form during normal operation.
- Server errors must be logged in a way that allows a developer to diagnose the cause without exposing internal details to the end user.
- A restart of the application server must not require any manual data reconstruction.

---

### Maintainability Requirements

- The codebase must be organized into small, single-purpose Django applications, each responsible for one feature area.
- Business rules that are checked in more than one place must be extracted into a reusable helper or model method.
- Adding a new field to a model must not require touching more than the model, its form, and one or two templates.

---

### Portability Requirements

- The project must run on Windows, macOS, and Linux without any operating-system-specific modification.
- Switching from SQLite to PostgreSQL must require only a configuration change, not any code change.

---

### Error Handling Requirements

- Unexpected exceptions must not leak stack traces to the end user in production mode.
- Client-side validation failures must be echoed as friendly messages that describe how to correct the input.
- Attempts to access a non-existent record must produce a clean *"Not Found"* page rather than a raw error.

---

### Safety Requirements

- The application must not encourage any medical decision that would normally require an in-person consultation, and must display an appropriate disclaimer on relevant pages.
- Prescription data must be preserved in an unaltered form once written; edits or deletions of an issued prescription are not permitted in the current release.



# Appendix A

## Glossary

### SRS (Software Requirements Specification)

A **Software Requirements Specification (SRS)** is a document that describes what a software system is expected to do and how it should perform. It defines both functional and non-functional requirements and may include user stories that explain how each requirement will be used.

---

### Django

A high-level, open-source Python web framework that supports rapid application development using the **Model–View–Template (MVT)** architecture. Django provides an Object-Relational Mapper (ORM), template engine, URL routing, and a built-in administrative interface.

---

### MVT (Model–View–Template)

The architectural pattern used by Django.

- **Model** manages the application's data and database schema.
- **View** processes user requests and business logic.
- **Template** renders the HTML user interface.

---

### ORM (Object-Relational Mapper)

A programming layer that allows developers to interact with relational databases using Python objects instead of writing raw SQL queries.

---

### SQLite

A lightweight, file-based relational database management system used as the default database during MediConnect's development phase.

---

### PostgreSQL

A powerful, open-source relational database management system recommended for deploying Django applications in production environments.

---

### Bootstrap 5

A popular open-source front-end framework that provides responsive layouts, reusable UI components, and modern styling utilities.

---

### CRUD

The four basic database operations:

- **Create**
- **Read**
- **Update**
- **Delete**

---

### CSRF (Cross-Site Request Forgery)

A web security attack that tricks an authenticated user's browser into sending unauthorized requests. Django protects applications using CSRF security tokens.

---

### Session

A server-side mechanism that maintains a user's authenticated state across multiple requests, typically through a browser cookie.

---

### Notification

An in-application message sent to a user when an event requiring their attention occurs. In MediConnect, notifications appear as a badge on the navigation bar.

---

### Appointment

The central record that connects one patient with one doctor for a scheduled consultation. Appointment statuses include:

- Pending
- Approved
- Rejected
- Completed
- Cancelled

---

### Prescription

A digital medical document issued after a completed consultation containing:

- Diagnosis
- Prescribed medicines
- Additional medical advice
- Optional follow-up date

Each prescription is associated with exactly one completed appointment.

---

### Availability

A recurring weekly time slot defined by:

- Weekday
- Start time
- End time

during which a doctor is available to accept appointments.

---

### Approval

The administrative process of authorizing a newly registered doctor account. Until approved, the doctor cannot access the platform.

---

### Dashboard

The personalized landing page displayed after login, presenting role-specific information and quick access to system features.

---

### Review

A patient's public rating (1–5 stars) and optional written feedback about a doctor. Reviews can only be submitted after at least one completed consultation.

---

### Bcrypt / PBKDF2

One-way password hashing algorithms supported by Django for securely storing user passwords in a non-reversible format.