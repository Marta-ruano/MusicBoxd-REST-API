# MusicBoxd — REST API

**Data & Systems Engineering · ETSIT-UPM**

![Python](https://img.shields.io/badge/Python-D4E5F7?style=flat-square&logo=python&logoColor=365C80)
![REST API](https://img.shields.io/badge/REST%20API-F7D5E3?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-E5DAF5?style=flat-square)

RESTful API for storing, organising and reviewing music, including albums and songs.

Academic project focused on backend development, relational databases and user authentication using Flask.

## About the project

MusicBoxd was developed to explore how a music management application can be built using a REST API and a relational database.

The application combines user management, music collections and reviews, allowing client-side components to interact with the backend through HTTP requests and JSON responses.

## Objectives

- Develop a RESTful API using Flask.
- Store and manage information in a relational database.
- Implement user registration and authentication.
- Work with database models and relationships.
- Perform CRUD operations.
- Connect client and server components.

---

## Project workflow

### 📁 01 — User Management

The application includes user registration and authentication, allowing users to access and manage their personal music collections.

![Authentication](https://img.shields.io/badge/Authentication-D4E5F7?style=flat-square)
![User Management](https://img.shields.io/badge/User%20Management-D4E5F7?style=flat-square)

### 📁 02 — Database Management

Music and user information is stored in a MySQL relational database.

SQLAlchemy is used to work with database models from Python, while Flask-Migrate is used to manage changes to the database structure.

This part of the project focuses on:

- Relational database design.
- Database models and relationships.
- Object-relational mapping (ORM).
- Database migrations.
- Initial data loading.

![MySQL](https://img.shields.io/badge/MySQL-F7D5E3?style=flat-square)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-F7D5E3?style=flat-square)
![Database Design](https://img.shields.io/badge/Database%20Design-F7D5E3?style=flat-square)

### 📁 03 — REST API

The backend is developed using Flask and manages the communication between the client and the database.

The API uses HTTP requests and JSON responses to perform CRUD operations on application resources.

| Operation | Purpose |
| :--- | :--- |
| Create | Add new records |
| Read | Retrieve stored information |
| Update | Modify existing records |
| Delete | Remove records |

![Flask](https://img.shields.io/badge/Flask-E5DAF5?style=flat-square)
![REST API](https://img.shields.io/badge/REST%20API-E5DAF5?style=flat-square)
![CRUD](https://img.shields.io/badge/CRUD-E5DAF5?style=flat-square)

---

## Main features

### User accounts

User registration and authentication, providing access to personal music information.

### Music collections

Storage, organisation and retrieval of albums and songs through the application.

### Music reviews

Management of music reviews using the REST API.

### Database integration

Connection between the Flask backend and the MySQL database, including database migrations and CRUD operations.

### Client-server communication

Exchange of information between client and server components through HTTP requests and JSON responses.

---

## Project structure

```text
MusicBoxd-REST-API/
│
├── app/
│   ├── models/
│   │   └── migrations/    # Database migrations
│   └── app.py             # Flask backend
│
├── client/                # Client-side components
├── requirements.txt       # Python dependencies
├── api.log                # Application logs
├── .gitignore
└── README.md
```

---

## Getting started

### Requirements

- Python 3
- MySQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Marta-ruano/MusicBoxd-REST-API.git
cd MusicBoxd-REST-API
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the database

Make sure MySQL is installed and running.

Configure your local database connection and Flask secret key in the application configuration.

Database credentials and secret keys must not be published on GitHub.

### 5. Apply database migrations

```bash
flask --app app/app.py db upgrade --directory app/models/migrations
```

### 6. Load initial data

```bash
flask --app app/app.py seed
```

### 7. Run the application

```bash
flask --app app/app.py run
```

Open the application in your browser:

[http://localhost:5000](http://localhost:5000)

---

## Technologies

**Backend Development**

`Python` · `Flask` · `REST API` · `JSON`

**Databases**

`MySQL` · `SQL` · `SQLAlchemy` · `Flask-Migrate`

**Version Control**

`Git` · `GitHub`
