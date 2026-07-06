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

