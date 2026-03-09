# FastAPI Sample Application

A simple FastAPI application with user management and health check endpoints.

## Features
- Health check endpoint (`/health`)
- User CRUD operations (`/users`)
- Automatic Swagger UI documentation (`/docs`)

## Setup
```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/health` | Health check |
| GET    | `/users` | Get all users |
| POST   | `/users` | Create new user |
| GET    | `/users/{user_id}` | Get user by ID |
| PUT    | `/users/{user_id}` | Update user |
| DELETE | `/users/{user_id}` | Delete user |