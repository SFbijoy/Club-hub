# Club Hub

A Django web application for campus clubs, events, and user accounts.

## Code layout

- [`clubs/`](clubs/) contains the club application.
- [`events/`](events/) contains the event application.
- [`users/`](users/) contains the user application.
- [`config/`](config/) contains Django settings and routing.

## Local development

From the repository root with a Python virtual environment active:

```sh
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The checked-in configuration uses SQLite.
