# FastAPI Blog

A full-stack blog application built with FastAPI, SQLAlchemy, Jinja2, and SQLite. It combines server-rendered pages with a REST API that supports registration, JWT authentication, post management, pagination, and profile picture uploads.

## Features

- Server-rendered home, post, login, registration, account, and user pages
- REST API for users and blog posts
- Email-and-password authentication using JWT bearer tokens
- Argon2 password hashing through `pwdlib`
- Create, read, update, and delete operations for posts
- Pagination for the post and user-post listings
- Profile image upload, resizing, validation, and deletion
- Async SQLite database access with SQLAlchemy 2.x
- Interactive API documentation powered by FastAPI
- Custom HTML error pages for the web interface

## Technology Stack

- **Python 3.14**
- **FastAPI** and **Starlette**
- **SQLAlchemy** with async SQLite (`aiosqlite`)
- **Pydantic** and **Pydantic Settings**
- **Jinja2**
- **PyJWT**
- **pwdlib** with Argon2
- **Pillow**
- **uv** for dependency and environment management

## Project Structure

```text
FastAPI-Blog/
|-- main.py                 # Application setup, lifespan, web routes, and error handlers
|-- auth.py                 # Password hashing and JWT authentication
|-- config.py               # Environment-backed application settings
|-- database.py             # Async SQLite engine and database session
|-- models.py               # SQLAlchemy user and post models
|-- schemas.py              # Pydantic request and response models
|-- image_utils.py          # Profile image processing and cleanup
|-- routers/
|   |-- posts.py            # Post API endpoints
|   `-- users.py            # User API endpoints
|-- templates/              # Jinja2 HTML templates
|-- static/                 # CSS, JavaScript, icons, and default images
|-- media/profile_pics/     # Uploaded profile images
|-- tests/                  # Application tests
|-- pyproject.toml          # Project metadata and dependencies
`-- uv.lock                 # Locked dependency versions
```

## Getting Started

### Prerequisites

- Python 3.14
- [`uv`](https://docs.astral.sh/uv/) package manager

### 1. Clone the repository

```bash
git clone <repository-url>
cd FastAPI-Blog
```

Replace `<repository-url>` with the URL of this repository.

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```dotenv
SECRET_KEY=replace-with-a-long-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
MAX_UPLOAD_SIZE_BYTES=5242880
POSTS_PER_PAGE=5
```

| Variable | Default | Description |
|---|---|---|
| `SECRET_KEY` | `dev-secret-key` | Secret used to sign JWT access tokens. Always replace this in production. |
| `ALGORITHM` | `HS256` | JWT signing algorithm. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Access-token lifetime in minutes. |
| `MAX_UPLOAD_SIZE_BYTES` | `5242880` | Maximum profile image size in bytes (5 MB). |
| `POSTS_PER_PAGE` | `5` | Number of posts returned on web and API listing pages. |

Generate a strong secret with Python:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

### 4. Run the application

```bash
uv run uvicorn main:app --reload
```

Open:

- Web application: <http://127.0.0.1:8000>
- Swagger UI: <http://127.0.0.1:8000/docs>
- ReDoc: <http://127.0.0.1:8000/redoc>

The SQLite database file is created automatically at startup as `blog.db`.

## Web Pages

| Route | Description |
|---|---|
| `/` | Paginated blog post feed |
| `/posts` | Paginated blog post feed |
| `/posts/{post_id}` | Individual blog post |
| `/users/{user_id}/posts` | Posts created by a specific user |
| `/login` | Login page |
| `/register` | Account registration page |
| `/account` | Current account page |

## API Overview

All API routes are rooted under `/api`.

### Authentication

The OAuth2 password endpoint accepts form fields named `username` and `password`. Use the registered email address in the `username` field.

```http
POST /api/users/token
Content-Type: application/x-www-form-urlencoded

username=user@example.com&password=your-password
```

Example response:

```json
{
  "access_token": "<jwt>",
  "token_type": "bearer"
}
```

Send the token in protected endpoints:

```http
Authorization: Bearer <jwt>
```

### User Endpoints

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `POST` | `/api/users` | No | Register a user |
| `POST` | `/api/users/token` | No | Obtain a JWT |
| `GET` | `/api/users/me` | Yes | Get the current user |
| `GET` | `/api/users/{user_id}` | No | Get a public user profile |
| `PATCH` | `/api/users/{user_id}` | Yes, owner | Update account details |
| `DELETE` | `/api/users/{user_id}` | Yes, owner | Delete the account |
| `GET` | `/api/users/{user_id}/posts` | No | List a user's posts |
| `PATCH` | `/api/users/{user_id}/picture` | Yes, owner | Upload a profile picture |
| `DELETE` | `/api/users/{user_id}/picture` | Yes, owner | Remove a profile picture |

### Post Endpoints

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `GET` | `/api/posts` | No | List posts with pagination |
| `POST` | `/api/posts` | Yes | Create a post |
| `GET` | `/api/posts/{post_id}` | No | Get a post |
| `PUT` | `/api/posts/{post_id}` | Yes, owner | Replace a post |
| `PATCH` | `/api/posts/{post_id}` | Yes, owner | Partially update a post |
| `DELETE` | `/api/posts/{post_id}` | Yes, owner | Delete a post |

### Pagination

Listing endpoints accept `skip` and `limit` query parameters:

```text
GET /api/posts?skip=0&limit=5
GET /api/users/1/posts?skip=0&limit=5
```

The response includes `total`, `skip`, `limit`, and `has_more`.

## Profile Images

Profile uploads are processed with Pillow and stored in `media/profile_pics`. Uploaded images are:

- Transposed according to EXIF orientation
- Cropped and resized to 300 x 300 pixels
- Converted to JPEG
- Limited to `MAX_UPLOAD_SIZE_BYTES`
- Removed from storage when replaced or deleted

Supported formats include JPEG, PNG, GIF, and WebP.

## Testing

Install pytest in the development environment, if it is not already available:

```bash
uv run --with pytest pytest
```

The test suite includes an import smoke test that verifies the user and post models and FastAPI application are available.

## Development Notes

- Database tables are created automatically during the FastAPI lifespan startup.
- SQLite is intended for local development. For deployment, replace it with a managed database and update `SQLALCHEMY_DATABASE_URL` in `database.py`.
- Static and uploaded files use relative paths, so run the server from the project root.
- Set a unique, strong `SECRET_KEY` before deploying.
- The `.env` file and SQLite database are excluded from version control.

## Security

- Passwords are hashed with Argon2, not stored in plaintext.
- JWTs expire according to `ACCESS_TOKEN_EXPIRE_MINUTES`.
- Account and post mutations verify the authenticated user owns the resource.
- Profile uploads are size-limited and validated as images.