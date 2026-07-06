# Database Design

The system stores all application data in a relational database.

## Main Tables

- Users
- Patient Profile
- Doctor Profile
- Departments
- Appointments
- Prescriptions
- Medical Histories
- Reviews
- Notifications

## Relationships

- One Patient → Many Appointments
- One Doctor → Many Appointments
- One Appointment → One Prescription
- One Patient → Many Medical Histories
- One Doctor → Many Reviews