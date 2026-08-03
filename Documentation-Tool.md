# Documentation Tool: Sphinx

## What is Sphinx?

**Sphinx** is a documentation generation tool built specifically for Python projects. It extracts docstrings written inside Python functions, classes, and modules and converts them into structured, cross-referenced documentation.

It is the tool used to generate the official documentation for Python itself and for major frameworks like Django.

---

## Key Features of Sphinx

- **Automatic Documentation Generation** — extracts documentation directly from Python docstrings (reST format).
- **autodoc Extension** — pulls docstrings straight from Django app modules (`views.py`, `models.py`, `forms.py`) without duplicating content.
- **Multiple Output Formats** — HTML, PDF, ePub, etc.
- **Cross-Referencing** — automatically links related classes, methods, and modules.
- **Theming** — supports themes (e.g., Read the Docs theme) for professional-looking output.
- **Django-Friendly** — widely used in the Django ecosystem (Django's own official docs are built with Sphinx).

---

## Installation

Install Sphinx via pip inside the project's virtual environment:

```bash
pip install sphinx
```

Then initialize the docs folder:

```bash
sphinx-quickstart docs
```

---

## Usage

Enable the **autodoc** extension in `docs/conf.py` so Sphinx can pull docstrings directly from the Django apps:

```python
extensions = ['sphinx.ext.autodoc']
```

Then build the HTML documentation:

```bash
sphinx-build -b html docs/source docs/build
```

---

# Source Code Documentation Example

Example from `notifications/utils.py` in MediConnect, documented using a **reST-style docstring**:

```python
def create_notification(user, message, link=''):
    """
    Create and store a dashboard notification for a user.

    :param user: The User instance who will receive the notification.
    :param message: Short text describing the notification event.
    :param link: Optional URL the notification should redirect to when clicked.
    :return: The created Notification instance.
    """
    return Notification.objects.create(
        user=user,
        message=message,
        link=link
    )
```

Sphinx would render this as:

```text
notifications.utils.create_notification(user, message, link='')
```

### Parameters

- **user** – The User instance who will receive the notification.
- **message** – Short text describing the notification event.
- **link** – Optional URL the notification should redirect to when clicked.

### Returns

- The created Notification instance.

---

# Example Output

## Source Code (`notifications/utils.py`)

<p align="center">
  <img src="https://raw.githubusercontent.com/Tawhid7407/CSE327-Project/main/source%20code.png" width="80%" height="80%">
</p>

## Generated HTML Documentation

<p align="center">
  <img src="https://raw.githubusercontent.com/Tawhid7407/CSE327-Project/main/HTML%20Documentations.png" width="80%" height="80%">
</p>

---

# Pros and Cons of Sphinx

## Pros

- Built specifically for Python — integrates naturally with Django's codebase and conventions.
- **autodoc** keeps documentation in sync with the actual source code (no manual duplication).
- Generates professional, cross-referenced, searchable documentation.
- Large ecosystem of themes and extensions (used by Django, Flask, NumPy, etc.).

## Cons

- Requires learning **reStructuredText (reST)** syntax for advanced formatting.
- Initial setup (`conf.py`, folder structure) has a steeper learning curve than simple comment-based tools.
- Not useful for non-Python parts of the project (e.g., templates, JS) — those still need manual documentation.