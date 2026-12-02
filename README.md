# Login & Registration Backend (Flask + SQLite)

User authentication system using a database.

## Features
- User model design (`models.py`, `schema.sql`)
- Database integration (SQLite, `database.py`)
- Registration API `POST /api/register`
- Login authentication `POST /api/login` (username or email), `POST /api/logout`
- Password handling: salted hashing (PBKDF2 via Werkzeug), never stored in plain text
- Input validation (`validators.py`)
- User record management: `GET /api/me`, `GET /api/users`, `DELETE /api/me`
- Auth request validation: session-based `login_required`

## Run
```
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000

## Test
```
python -m unittest discover tests
```

## API example
```
curl -X POST localhost:5000/api/register -H "Content-Type: application/json" \
 -d '{"username":"john","email":"john@example.com","password":"Passw0rd1","confirm_password":"Passw0rd1"}'
```
Set `SECRET_KEY` env var in production.
