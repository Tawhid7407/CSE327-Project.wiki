## Source Code Documentation Example

Example from `notifications/utils.py` in MediConnect, documented using a reST-style docstring:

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

## Example Output

### Source Code (`notifications/utils.py`)

![Source Code](https://raw.githubusercontent.com/Tawhid7407/CSE327-Project/main/source%20code.png)

### Generated HTML Documentation

![HTML Documentation](https://raw.githubusercontent.com/Tawhid7407/CSE327-Project/main/HTML%20Documentations.png)

---

## Pros and Cons of Sphinx

### Pros

- Built specifically for Python — integrates naturally with Django's codebase and conventions.
- **autodoc** keeps documentation in sync with the actual source code (no manual duplication).
- Generates professional, cross-referenced, searchable documentation.
- Large ecosystem of themes and extensions (used by Django, Flask, NumPy, etc.).

### Cons

- Requires learning **reStructuredText (reST)** syntax for advanced formatting.
- Initial setup (`conf.py`, folder structure) has a steeper learning curve than simple comment-based tools.
- Not useful for non-Python parts of the project (e.g., templates, JS) — those still need manual documentation.