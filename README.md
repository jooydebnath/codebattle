# CodeBattle — Event Registration Platform

A Django web app for coding events: browse events, register participants, and manage submissions from a dashboard.

## Features

- Event listing and detail pages
- User registration / login and password reset
- Event registration with confirmation page
- Submission form for participants
- User dashboard and account pages

## Tech

Python · Django (via Pipenv) · HTML templates + static CSS · SQLite · Procfile included for Heroku-style deployment

## Run locally

```bash
pipenv install
pipenv shell

python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000/
```

Create an admin user with `python manage.py createsuperuser` (for `/admin/`).

## Project structure

```
eventregistration/   Project settings and root URLs
base/                Main app (events, registration, submissions, accounts)
templates/           Page templates (home, event, dashboard, login, ...)
static/              Static source assets
staticfiles/         Collected static files
Procfile             Process definition for deployment
```

## License

Personal project — all rights reserved.
