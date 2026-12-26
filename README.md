# WXForms

A form backend for websites. Point an HTML form at it with an access key, and it stores each submission and emails it to you, so your site needs no server code of its own.

## Features
- Access keys that can be created, revoked and regenerated
- Forms with allowed domains, redirect URL and custom email templates
- Email delivery through your own Gmail account, with the app password encrypted at rest
- Submission list, live view, analytics, CSV export and email retry
- Rate limiting and honeypot spam fields

## Tech stack
Django, Gmail SMTP, Gunicorn

## Run locally
```bash
git clone https://github.com/sriraj66/WXForms.git
cd WXForms
./start.sh
```
The script creates a virtual environment, installs packages, writes `backend/.env`, migrates the database and starts the server at http://127.0.0.1:8000.

Set `ENCRYPTION_KEY` in `backend/.env` before saving Gmail credentials. In production also set `DJANGO_DEBUG=False` and `ALLOWED_HOSTS`.

## Use it
```html
<form action="https://your-host/api/v1/submit/" method="POST">
  <input type="hidden" name="access_key" value="YOUR_KEY">
  <input name="email" required>
  <textarea name="message"></textarea>
  <button>Send</button>
</form>
```
The endpoint takes form data or JSON, with up to 15 fields of your own.
