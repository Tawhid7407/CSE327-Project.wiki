# Architectural Pattern — MVT

MediConnect is built with Django, which follows **MVT (Model–View–Template)** — a variant of the classic MVC pattern with three components instead of four named parts.

---

## MVT Components

| Model | View | Template |
|-------|------|----------|
| ```text
accounts/models.py
doctors/models.py
appointments/models.py
prescriptions/models.py

+ 6 more apps
``` | ```text
appointments/views.py
doctors/views.py
accounts/decorators.py
mediconnect/urls.py
``` | ```text
templates/patient/*.html
templates/doctor/*.html
templates/admin_panel/*.html
``` |

**Model ↔ View:** ORM query / save  
**View → Template:** context dict

---

> **Naming note:** Django's "View" plays the role of the *Controller* in classic MVC — it receives the request, talks to the Model, and picks a Template. Django's "Template" plays the role of the classic View — the presentation layer. This is a common point of confusion when comparing Django projects to MVC diagrams from other stacks.

---

## MVT Layer Responsibilities

| Layer | Responsibility | Where It Lives in MediConnect |
|--------|----------------|-------------------------------|
| **Model** | Owns data & business rules. Each app defines its own models and enforces constraints at the data layer (e.g. `unique_together` on `Review`, `OneToOne` on `Prescription`). | `User`, `DoctorProfile`, `PatientProfile`, `Appointment`, `Prescription`, `MedicalHistory`, `Review`, `Notification`, `Department`, `Feedback` |
| **View** | Handles the HTTP request, enforces role access via decorators, queries/saves through the Model, and selects a Template with a context dict. | `appointments/views.py`, `doctors/views.py`, `prescriptions/views.py`, `reports/views.py` — gated by `patient_required` / `doctor_required` / `admin_required` |
| **Template** | Renders the context into HTML. Split by role so each user only sees markup relevant to their dashboard. | `templates/patient/`, `templates/doctor/`, `templates/admin_panel/`, shared partials in `templates/includes/` |

---

# Example Request Flow — Booking an Appointment

Tracing one real user action through all three layers, end to end.

---

## 1. Browser → View

Patient submits the booking form on `patient/doctor_detail.html`, POSTing to

```text
appointments/book/<doctor_id>/
```

---

## 2. View → Model (write)

`appointments/views.py → book_appointment()`

validates the data with `AppointmentForm`, then creates a row via

```python
Appointment.objects
```

---

## 3. Model → View (side effect)

The view calls `notifications/utils.py → create_notification()`, which writes a new `Notification` row for the doctor.

---

## 4. View → Template

The view redirects to

```text
appointments:my_appointments
```

which re-queries the Model and renders

```text
patient/my_appointments.html
```

with the updated list.