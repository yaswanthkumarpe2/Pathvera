# pathVera Frontend (Django Ready)

Frontend structure is simplified for backend integration.

## Folders

- `templates/` contains all required HTML templates.
- `static/css/` contains all stylesheets.
- `static/js/` contains all JavaScript files.

## Templates

- `index.html`
- `dashboard.html`
- `recommendations.html`
- `resume.html`
- `chatbot.html`
- `login.html`
- `register.html`

## Backend Integration Notes

- Chatbot calls `POST /api/chat/` and uses fallback reply if backend is not connected.
- Replace mock data in dashboard/resume/auth JS with Django API responses.
