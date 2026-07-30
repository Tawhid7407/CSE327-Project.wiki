# Coding Standards (Python / Django)

---

## 1. Naming Convention

### Files & Modules

- Use **lowercase**, short, and descriptive names.

**Examples:**

```text
accounts/decorators.py
medical_history/views.py
appointments/forms.py
```

### Variables

- Use **lower_case_with_underscores**.

**Example:**

```python
appointment_date = form.cleaned_data.get('appointment_date')
consultation_fee = 800
```

### Booleans

- Prefix boolean variables with **is_** or **has_**.

**Example (from `accounts/models.py`, `doctors/models.py`):**

```python
is_approved = models.BooleanField(default=True)
is_available = models.BooleanField(default=True)
is_read = models.BooleanField(default=False)
```

### Constants / Choice Tuples

- Use **ALL UPPERCASE** with underscores.
- Define them at the module or class level.

**Example (from `accounts/models.py`, `appointments/models.py`):**

```python
ROLE_CHOICES = (
    ('admin', 'Admin'),
    ('doctor', 'Doctor'),
    ('patient', 'Patient')
)

STATUS_CHOICES = (
    ('pending', 'Pending'),
    ('approved', 'Approved'),
    ...
)
```

### Functions & Methods

- Use **lower_case_with_underscores()** (PEP 8 standard).

**Example (from `appointments/views.py`):**

```python
def book_appointment(request, doctor_id):
    ...

def cancel_appointment(request, pk):
    ...
```

### Classes

- Use **PascalCase**.

**Example (from `doctors/models.py`, `accounts/views.py`):**

```python
class DoctorProfile(models.Model):
    ...

class CustomPasswordResetView(PasswordResetView):
    ...
```

### Decorators

- Use **verb/role + _required** suffix.

**Example (from `accounts/decorators.py`):**

```python
def patient_required(view_func):
    ...

def doctor_required(view_func):
    ...

def admin_required(view_func):
    ...
```

---

## 2. Code Layout

### Indentation

- Use **4 spaces** per indentation level.
- Do **not** use tabs.

**Example (from `appointments/views.py`):**

```python
@doctor_required
def appointment_action(request, pk, action):
    appt = get_object_or_404(
        Appointment,
        pk=pk,
        doctor=request.user.doctor_profile
    )

    valid = {
        'approve': 'approved',
        'reject': 'rejected',
        'complete': 'completed'
    }

    if action not in valid:
        messages.error(request, "Invalid action.")
        return redirect('appointments:manage')
```

### Line Length

- Keep lines within approximately **99 characters**.

### Blank Lines

- Use **two blank lines** between top-level functions/classes.
- Use **one blank line** between logical blocks inside a function.

**Example (from `doctors/views.py`):**

```python
@doctor_required
def dashboard(request):
    ...


@doctor_required
def edit_profile(request):
    ...
```

---

## 3. Consistency

Every app in the project:

- accounts
- doctors
- patients
- appointments
- prescriptions
- medical_history
- reviews
- notifications
- feedback
- reports
- departments
- core

follows the same:

- **snake_case** for variables and functions.
- **PascalCase** for models and classes.

No mixed naming conventions are used across applications.

---

## 4. Comments and Documentation

- Comments should explain **why**, not **what**.
- Code should remain self-explanatory through meaningful naming.

**Example (from `accounts/views.py`):**

```python
@login_required
def role_redirect(request):
    """Redirect user to their role-specific dashboard."""
    ...

# Auto-create profile
if user.role == 'patient':
    PatientProfile.objects.create(user=user)
```

---

## 5. Formatting

- Follow **PEP 8** spacing rules.
- Maintain consistent spacing around operators and after commas.

**Example:**

```python
total = sum(r.rating for r in reviews)

return round(total / reviews.count(), 1)
```

---

## 6. Error Handling

- Use **targeted try/except** only where an operation can legitimately fail.
- Avoid using generic exception handling as a catch-all.

**Example (from `doctors/views.py`):**

```python
try:
    slot.save()
    messages.success(request, "Availability slot added.")
except Exception:
    messages.error(request, "This time slot already exists.")
```

---

## 7. Security Practices

### SQL Injection Protection

- All database access goes through the **Django ORM**.
- No raw SQL queries are used.

### CSRF Protection

- Enforced project-wide via **CsrfViewMiddleware** in:

```text
mediconnect/settings.py
```

### XSS Protection

- Django templates automatically escape variables by default.

### Password Handling

- Passwords are never stored or handled manually.
- Django's built-in **AbstractUser** and **UserCreationForm** manage password hashing (PBKDF2).

### Access Control

- Role-based route protection is enforced using:

```text
patient_required
doctor_required
admin_required
```

decorators on every sensitive view.

---

## 8. Database Interaction Standards

- All database access uses the **Django ORM**.
- No raw SQL queries exist anywhere in the codebase.

**Example (from `appointments/views.py`):**

```python
appointments = Appointment.objects.filter(
    doctor=doctor
).select_related('patient__user')
```

- `select_related()` is consistently used to avoid **N+1 query** problems when accessing related objects.

---

## 9. Code Modularity and Separation of Concerns

The project follows Django's **MVT (Model-View-Template)** architecture.

Each business domain has its own application containing:

- `models.py`
- `views.py`
- `forms.py`
- `urls.py`

Shared and reusable logic is centralized instead of duplicated.

### Examples

**Access Control**

```text
accounts/decorators.py
```

**Notification Creation**

```text
notifications/utils.py
```

```python
create_notification(
    doctor.user,
    f"New appointment request from {request.user.get_full_name() or request.user.username}",
    link='/doctor/appointments/manage/'
)
```