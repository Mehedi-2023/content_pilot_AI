# ContentPilot AI

React + Vite + Tailwind frontend, Django REST Framework backend, **MySQL 8.0+** database.

## 1. Database (MySQL 8.0.17+)

Run in the MySQL client as an admin user:

```sql
CREATE DATABASE contentpilot CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE USER 'contentpilot'@'localhost' IDENTIFIED BY 'use-a-strong-password';
GRANT ALL PRIVILEGES ON contentpilot.* TO 'contentpilot'@'localhost';
GRANT ALL PRIVILEGES ON `test\_contentpilot`.* TO 'contentpilot'@'localhost';
```

## 2. Backend (Windows PowerShell)

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env      # then edit DB_PASSWORD and DJANGO_SECRET_KEY
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Check: http://127.0.0.1:8000/api/v1/health/ should return `{"status":"ok","database":"up"}`.
Run tests: `python manage.py test tests`

> `mysqlclient` normally installs from a prebuilt wheel on Windows. If pip tries to compile it,
> use a current Python version, or swap in PyMySQL.
> On Linux/macOS you first need the MySQL client headers (e.g. `libmysqlclient-dev`, `pkg-config`).

## 3. Frontend

```powershell
cd frontend
Copy-Item .env.example .env
npm install
npm run dev
```

Open http://localhost:5173 – the home page shows the backend/database status.

## Structure

```
backend/   config/settings/{base,development,production}.py, apps/accounts, tests/
frontend/  src/{app,components,features,pages,services,hooks,styles}
```

## Status

Week 1 environment complete: both apps run, MySQL connected, custom email user model migrated.
Next: Prompt 3 (registration / JWT login), then Prompt 4 (database models).
