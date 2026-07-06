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