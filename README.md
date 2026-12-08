# MusicBoxd — REST API

**Data & Systems Engineering · ETSIT-UPM**

![Python](https://img.shields.io/badge/Python%203-D4E5F7?style=flat-square&logo=python&logoColor=365C80)
![REST API](https://img.shields.io/badge/REST%20API-F7D5E3?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-E5DAF5?style=flat-square&logo=mysql&logoColor=70558E)

MusicBoxd is a RESTful API for storing, organising and reviewing music, including albums and songs.

Academic project focused on backend development, relational databases and user authentication using Flask.

---

## Project workflow

### 📁 01 — User Management

User registration and authentication, providing access to personal music collections.

![Authentication](https://img.shields.io/badge/Authentication-D4E5F7?style=flat-square)
![User Management](https://img.shields.io/badge/User%20Management-D4E5F7?style=flat-square)
![Flask](https://img.shields.io/badge/Flask-D4E5F7?style=flat-square)

### 📁 02 — Database Management

Storage and organisation of music and user information using a relational database.

![MySQL](https://img.shields.io/badge/MySQL-F7D5E3?style=flat-square)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-F7D5E3?style=flat-square)
![Database Migrations](https://img.shields.io/badge/Database%20Migrations-F7D5E3?style=flat-square)

### 📁 03 — REST API

Management of music collections and reviews through CRUD operations and JSON responses.

![REST API](https://img.shields.io/badge/REST%20API-E5DAF5?style=flat-square)
![CRUD](https://img.shields.io/badge/CRUD-E5DAF5?style=flat-square)
![JSON](https://img.shields.io/badge/JSON-E5DAF5?style=flat-square)

---

## Project structure

| File / Directory | Description |
| :--- | :--- |
| `app/` | Backend application and database integration. |
| `client/` | Client-side components. |
| `requirements.txt` | Python dependencies. |
| `.gitignore` | Files excluded from version control. |

---

## Getting started

### 1. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the database

Make sure MySQL is installed and running.

Configure your local database connection and Flask secret key in the application configuration.

Do not publish database credentials or secret keys.

### 4. Apply database migrations

```bash
flask --app app/app.py db upgrade --directory app/models/migrations
```

### 5. Load initial data

```bash
flask --app app/app.py seed
```

### 6. Run the application

```bash
flask --app app/app.py run
```

Open the application in your browser:

[http://localhost:5000](http://localhost:5000)

## Technologies

`Python` · `Flask` · `MySQL` · `SQLAlchemy` · `REST API` · `JSON` · `Flask-Migrate`
