# unittest — Unit Testing Framework

## Python Unit Test Module

---

## Overview

The `unittest` unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, `unittest` supports some important concepts in an object-oriented way:

### Test Fixture

A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

### Test Case

A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. `unittest` provides a base class, `TestCase`, which may be used to create new test cases.

### Test Suite

A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

### Test Runner

A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

---

## Basic Example

The `unittest` module provides a rich set of tools for constructing and running tests. This section demonstrates that a small subset of the tools suffices to meet the needs of most users.

Here is a short script to test three string methods:

```python
import unittest

class TestStringMethods(unittest.TestCase):

    def test_upper(self):
        self.assertEqual('foo'.upper(), 'FOO')

    def test_isupper(self):
        self.assertTrue('FOO'.isupper())
        self.assertFalse('Foo'.isupper())

    def test_split(self):
        s = 'hello world'
        self.assertEqual(s.split(), ['hello', 'world'])
        # check that s.split fails when the separator is not a string
        with self.assertRaises(TypeError):
            s.split(2)

if __name__ == '__main__':
    unittest.main()
```

---

## Usage

- Import `unittest`
- Test name must start with `test_`
- From terminal run command: `python file_name.py`
- MediConnect is a Django project, so before `User`/`Department`/`Feedback` can be imported, Django needs its settings loaded — see the two `django.setup()` lines at the top of the file below. Equivalent to running `python manage.py test`.

---

## Testing these methods

Instead of `calc.py`'s `add` / `subtract` / `multiply` / `divide`, this suite tests real logic already living in MediConnect's models — small, pure, deterministic methods that take some input and return one predictable value, with no database or HTTP request involved:

```python
# accounts/models.py
class User(AbstractUser):
    ROLE_CHOICES = (
        ('admin', 'Admin'),
        ('doctor', 'Doctor'),
        ('patient', 'Patient'),
    )
    role = models.CharField(max_length=10, choices=ROLE_CHOICES, default='patient')
    ...

    def is_doctor(self):
        return self.role == 'doctor'

    def is_patient(self):
        return self.role == 'patient'

    def is_admin_user(self):
        return self.role == 'admin' or self.is_superuser
```

```python
# departments/models.py
class Department(models.Model):
    name = models.CharField(max_length=100, unique=True)
    ...

    def __str__(self):
        return self.name
```

```python
# feedback/models.py
class Feedback(models.Model):
    name = models.CharField(max_length=100)
    subject = models.CharField(max_length=200)
    ...

    def __str__(self):
        return f"{self.subject} - {self.name}"
```

---

# Test Class

```python
import os
import django

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'mediconnect.settings')
django.setup()

import unittest
from accounts.models import User
from departments.models import Department
from feedback.models import Feedback


class TestUserRoleHelpers(unittest.TestCase):
    """accounts.models.User's role-checking methods."""

    def test_is_doctor_true_for_doctor_role(self):
        doctor = User(role='doctor')
        self.assertTrue(doctor.is_doctor())
        self.assertFalse(doctor.is_patient())

    def test_is_patient_true_for_patient_role(self):
        patient = User(role='patient')
        self.assertTrue(patient.is_patient())
        self.assertFalse(patient.is_doctor())

    def test_is_admin_user_true_for_admin_role(self):
        admin = User(role='admin')
        self.assertTrue(admin.is_admin_user())

    def test_is_admin_user_true_for_superuser_flag(self):
        # A superuser counts as admin even if role wasn't set to 'admin'.
        superuser = User(role='patient', is_superuser=True)
        self.assertTrue(superuser.is_admin_user())

    def test_is_admin_user_false_for_plain_patient(self):
        patient = User(role='patient')
        self.assertFalse(patient.is_admin_user())


class TestModelStringRepresentations(unittest.TestCase):
    """__str__() methods - what admins/devs see in the Django admin, logs, etc."""

    def test_department_str_returns_its_name(self):
        dept = Department(name='Cardiology')
        self.assertEqual(str(dept), 'Cardiology')

    def test_feedback_str_combines_subject_and_name(self):
        fb = Feedback(name='Alice', subject='Bug report')
        self.assertEqual(str(fb), 'Bug report - Alice')
        # check it doesn't just return the subject on its own
        with self.assertRaises(AssertionError):
            self.assertEqual(str(fb), 'Bug report')


if __name__ == '__main__':
    unittest.main()
```

---

# Result

```text
test_department_str_returns_its_name ... ok
test_feedback_str_combines_subject_and_name ... ok
test_is_admin_user_false_for_plain_patient ... ok
test_is_admin_user_true_for_admin_role ... ok
test_is_admin_user_true_for_superuser_flag ... ok
test_is_doctor_true_for_doctor_role ... ok
test_is_patient_true_for_patient_role ... ok

----------------------------------------------------------------------
Ran 7 tests in 0.001s

OK
```
```