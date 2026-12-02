# SummitSeeker - Trekking Booking System

A complete full-stack web application built using **Django, HTML, CSS, and SQLite** adhering to academic DBMS and Full Stack course project guidelines.

## Features
- **6 Application Tables:** `Trek`, `Guide`, `Batch`, `Booking`, `Review`, `GearRental` (plus Django `auth_user`).
- **Role-Based Access Control (RBAC):**
  - **Standard Users:** Browse treks, inspect batches, view live availability with Fetch API, book batches, cancel bookings, rent gear add-ons, and leave reviews.
  - **Admin Users:** Access protected `/dashboard/`, perform full CRUD on treks, register certified guides, and schedule departure batches.
- **DBMS Rigor:** Foreign keys, CHECK constraints, UNIQUE constraints, normalization (1NF-3NF), and 12 executable evaluation SQL queries for DB Browser.

## Quick Start (Run in 2 Minutes)

### 1. Requirements
- Python 3.9+ installed
- Pip & virtual environment (optional but recommended)

### 2. Setup & Installation
```bash
# Navigate to the project root
cd summitseeker

# (Optional) Create & activate a virtualenv
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install Django
pip install django

# Run migrations to create SQLite database (db.sqlite3)
python manage.py makemigrations treks
python manage.py migrate

# Create an Admin Superuser
python manage.py createsuperuser
# Enter username (e.g. admin), email, and password (e.g. admin123)

# Start the server
python manage.py runserver 8000
```

### 3. Usage
- Open browser at: `http://127.0.0.1:8000/`
- User Registration: `http://127.0.0.1:8000/register/`
- Login: `http://127.0.0.1:8000/login/`
- Admin Dashboard: `http://127.0.0.1:8000/dashboard/` (requires staff account)

### 4. DB Browser for SQLite Verification
Open `db.sqlite3` in DB Browser for SQLite and run queries from the 12 evaluation SQL query list provided in documentation.
