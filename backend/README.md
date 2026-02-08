# Backend - BookShelf Tracker API

Django REST API backend for the BookShelf Tracker application.

## 🚀 Setup Instructions

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run migrations:**
   ```bash
   python manage.py migrate
   ```

3. **Create a superuser (optional):**
   ```bash
   python manage.py createsuperuser
   ```

4. **Start the development server:**
   ```bash
   python manage.py runserver
   ```

The API will be available at `http://localhost:8000/api/`

## 📡 API Endpoints

- `GET /api/books/` - List all books
- `GET /api/books/{id}/` - Get a single book
- `POST /api/books/create/` - Create a new book
- `PUT /api/books/{id}/update/` - Update a book
- `PATCH /api/books/{id}/partial-update/` - Partially update a book
- `DELETE /api/books/{id}/delete/` - Delete a book

## 🗄️ Database

The project uses SQLite by default. The database file (`db.sqlite3`) is created automatically when you run migrations.

## 🛠️ Tech Stack

- Django 5.2
- Django REST Framework 3.16.0
- Django CORS Headers 4.7.0
