# API Documentation

This document provides comprehensive documentation for the Doqu API, including all available endpoints, request/response formats,  and error codes.

## Table of Contents
- [Default Endpoints](#default-endpoints)
- [Authentication Endpoints](#authentication-endpoints)
- [User Endpoints](#user-endpoints)
- [Quiz Endpoints](#quiz-endpoints)
- [Question Endpoints](#question-endpoints)
- [Data Models](#data-models)
- [Authentication](#authentication)


## Default Endpoints

### `GET /` - Root

**Description:** Check if the API is working.

**Success Response** (`200 OK`):
```json
{"message":"Welcome to Doqu API","version":"1.0.0"}
```

**Error Responses**:
- `503 Service Unavailable`: API is not active

---

### `GET /health` - Health Check

**Description:** Check if the database is active.

**Success Response** (`200 OK`):
```json
{"status":"ok","database_connection":"successful"}
```

**Error Responses**:
- `503 Service Unavailable`: Database is not active



## Authentication Endpoints

### `POST /api/auth/register` - Register a New User

**Description**: Register a new user with email and password.

**Request Body**: `UserCreate`
```json
{
  "email": "user@example.com",
  "username": "username",
  "password": "password"
}
```

**Success Response** (`201 Created`): `UserRegisterRead`
```json
{
  "email": "user@example.com",
  "username": "username",
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "is_active": true,
  "created_at": "2023-01-01T00:00:00Z",
  "created_at": "2023-01-01T00:00:00Z",
}
```
- **Headers:**
  - `set-cookie: access_token=...; HttpOnly; Max-Age=2592000; Path=/; SameSite=lax`

**Error Responses**:
- `409 Conflict`: Email already registered
- `422 Unprocessable Entity`: Semantic error(s) in request payload

---

### `POST /api/auth/login` - User Login

**Description**: Authenticate a user with email and password.

**Request Body**: `UserLogin`
```json
{
  "email": "user@example.com",
  "password": "password"
}
```

**Success Response** (`200 OK`): `UserRead`
```json
{
  "email": "user@example.com",
  "username": "username",
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "is_active": true,
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2023-01-01T00:00:00Z"
}
```
- **Headers:**
  - `set-cookie: access_token=...; HttpOnly; Max-Age=2592000; Path=/; SameSite=lax`

**Error Responses**:
- `400 Bad Request`: Missing Google user data
- `401 Unauthorized`: Incorrect email or password
- `422 Unprocessable Entity`: Semantic error(s) in request payload

--- 
### `POST /api/auth/google` - Login With Google Account

**Description**: Authenticate a Google Account user. 

**Request Body**: `GoogleLogin`
```json
{
  "code": "4/0AeaYSHB...",
}
```

**Success Response** (`200 OK`): `UserRead`
```json
{
  "email": "user@example.com",
  "username": "username",
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "is_active": true,
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2023-01-01T00:00:00Z"
}
```
- **Headers:**
  - `set-cookie: access_token=...; HttpOnly; Max-Age=2592000; Path=/; SameSite=lax`

**Error Responses**:
- `401 Unauthorized`: Incorrect email or password
- `422 Unprocessable Entity`: Semantic error(s) in request payload

---
### `POST /api/auth/logout` - User Logout

**Description**: Logs out the current user by clearing the authentication cookie.

**Request Body**: None

**Success Response** (`200 OK`):
- **Headers:**
  - `Set-Cookie: access_token=; ... Max-Age=0; ...` (The browser is instructed to expire the cookie immediately).

**Error Responses**: None


## User Endpoints

All user endpoints require the user to be authenticated, verified the by existence of the cookie containing the `access_token` obtained during login/signup.

---
### `GET /api/users/me` - Get Current User

**Description**: Retrieve the current authenticated user's information.

**Success Response** (`200 OK`): `UserRead`
```json
{
  "email": "user@example.com",
  "username": "username",
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "is_active": true,
  "created_at": "2023-01-01T00:00:00Z"
}
```

**Error Responses**:
- `401 Unauthorized`: Invalid or missing JWT
- `403 Forbidden`: Inactive user

---

### `GET /api/users/{user_id}` - Get User by ID

**Description**: Retrieve a user's information by their unique user ID.

**Path Parameters**:
- `user_id` (UUID): Unique identifier of the user to retrieve

**Success Response** (`200 OK`): `UserRead`
```json
{
  "email": "user@example.com",
  "username": "username",
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "is_active": true,
  "created_at": "2023-01-01T00:00:00Z"
}
```

**Error Responses**:
- `401 Unauthorized`: Invalid or missing JWT
- `422 Unprocessable Entity`: Semantic error(s) in request payload
- `403 Forbidden`: Inactive user
- `404 Not Found`: User not found

---

### `GET /api/users/` - Get User by Email

**Description**: Retrieve a user's information by their email address.

**Query Parameters**:
- `email` (string, required): Email address of the user to retrieve

**Success Response** (`200 OK`): `UserRead`
```json
{
  "email": "user@example.com",
  "username": "username",
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "is_active": true,
  "created_at": "2023-01-01T00:00:00Z"
}
```

**Error Responses**:
- `401 Unauthorized`: Invalid or missing JWT
- `403 Forbidden`: Inactive user
- `404 Not Found`: User not found


## Quiz Endpoints

### `POST /api/quizzes/` - Create a Quiz

**Description**: Create a new quiz with basic information.

**Request Body**: `QuizCreate`
```json
{
  "title": "Solar System Facts",
  "description": "A quiz about the planets and moons in our solar system.",
  "category": "Science",
  "difficulty": 4,
  "is_public": true
}
```
**Success Response (`201 Created`)**: `QuizRead`
```json
{
  "title": "Solar System Facts",
  "description": "A quiz about the planets and moons in our solar system.",
  "category": "Science",
  "difficulty": 4,
  "is_public": true,
  "id": 1,
  "owner_id": "1",
  "created_at": "2025-08-24T18:30:00.123456"
}
```

**Error Responses**:
- `401 Unauthorized`: Missing/invalid token
- `403 Forbidden`: Inactive/invalid user token
- `422 Unprocessable Entity`: Semantic error(s) in request payload
---

### `GET /api/quizzes/` - Get All Quizzes

**Description**: Retrieves a paginated list of quizzes with optional filters.

**Query Parameters**:
- `owner_id` (UUID, optional): Filter by quiz owner.
- `category` (string, optional): Filter by category.
- `difficulty` (integer, optional): Filter by difficulty.
- `offset` (integer, optional, default: 0): Number of quizzes to skip.
- `limit` (integer, optional, default: 100): Maximum number of quizzes to return.

**Success Response (`200 OK`)**: `QuizRead[]`
```json
[
  {
    "title": "Solar System Facts",
    "description": "A quiz about the planets and moons in our solar system.",
    "category": "Science",
    "difficulty": 4,
    "is_public": true,
    "id": 1,
    "owner_id": "1",
    "created_at": "2025-08-24T18:30:00.123456"
  },
]
```

**Error Responses**:
- `422 Unprocessable Entity`: Semantic error(s) in request payload

---

### `GET /api/quizzes/{quiz_id}` - Get a Quiz by ID
**Description**: Retrieves a single quiz by its unique ID.

**Path Parameters**:
- `quiz_id` (UUID): Unique identifier of the quiz to retrieve.

**Success Response (`200 OK`)**: `QuizRead`
```json
{
  "title": "Solar System Facts",
  "description": "A quiz about the planets and moons in our solar system.",
  "category": "Science",
  "difficulty": 4,
  "is_public": true,
  "id": 1,
  "owner_id": "1",
  "created_at": "2025-08-24T18:30:00.123456"
}
```

**Error Responses**:
- `422 Unprocessable Entity`: Semantic error(s) in request payload
- `404 Not Found`: Quiz not found

---

### `PATCH /api/quizzes/{quiz_id}` - Update a Quiz

**Description**: Updates one or more fields of an existing quiz. All fields are **_optional_**.

**Path Parameters**:
- `quiz_id` (UUID): Unique identifier of the quiz to retrieve.

**Request Body**: `QuizUpdate`
```json
{
  "title": "Facts about our Solar System",
  "difficulty": 5
}
```
**Success Response (`200 OK`)**: `QuizRead`
```json
{
  "title": "Solar System Facts",
  "description": "A quiz about the planets and moons in our solar system.",
  "category": "Science",
  "difficulty": 4,
  "is_public": true,
  "id": 1,
  "owner_id": "1",
  "created_at": "2025-08-24T18:30:00.123456"
}
```

**Error Responses**:
- `401 Unauthorized`: Missing/invalid token
- `403 Forbidden`: User is not the quiz owner
- `404 Not Found`: Quiz not found
- `422 Unprocessable Entity`: Semantic error(s) in request payload; or attempting to set non-nullable fields to null 

---

### `DELETE /api/quizzes/{quiz_id}` - Delete a Quiz

**Description**: Permanently deletes a quiz.

**Path Parameters**:
- `quiz_id` (UUID): Unique identifier of the quiz to retrieve.

**Success Response (`204 No Content`)**: An empty response indicating successful deletion.

**Error Responses**:
- `401 Unauthorized`: Missing/invalid token
- `403 Forbidden`: User is not the quiz owner
- `404 Not Found`: Quiz not found
- `422 Unprocessable Entity`: Semantic error(s) in request payload; or attempting to set non-nullable fields to null 

## Question Endpoints



## Data Models

### UserCreate
```json
{
  "email": "string (email format)",
  "username": "string",
  "password": "string (optional)",
  "google_id": "string (optional)"
}
```
**Validation Rules**:
- Either `password` or `google_id` must be provided, but not both
- Email must be a valid email format

### UserCreateEmail
```json
{
  "email": "string (email format)",
  "username": "string",
  "password": "string (optional)",
}
```

### UserRead
```json
{
  "email": "string (email format)",
  "username": "string",
  "id": "UUID",
  "is_active": "boolean",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### UserLogin
```json
{
  "email": "string (email format)",
  "password": "string"
}
```

### GoogleLogin
```json
{
  "code": "4/0AeaYSHB...",
}
```

### GoogleUserData
```json
  "google_id": "google_id",
  "email": "example@doqu.com",
  "name": "doqu user"
```

### ErrorResponse
```json
{
  "detail": "string"
}
```

## Authentication

The API uses a secure, `httpOnly` cookie containing a JWT (JSON Web Token) for authentication. Protected endpoints will automatically fail with a `401 Unauthorized` error if a valid authentication cookie is not present in the request.

### How it Works

1. __Login:__ When you successfully authenticate via `/api/auth/register`, `/api/auth/login`, or `/api/auth/google`, the API will respond with a `Set-Cookie` header. This header instructs the browser to store an `access_token` cookie.
2. __`httpOnly`:__ This cookie is marked as `httpOnly`, meaning it cannot be accessed by client-side JavaScript. This is a security measure to prevent Cross-Site Scripting (XSS) attacks from stealing the token.
3. __Automatic Authentication:__ Once the cookie is set, the browser will automatically include it in all subsequent requests to the API. You do not need to manually add any `Authorization` headers.
4. __Logout:__ To log out, you must call the `POST /api/auth/logout` endpoint. This will instruct the browser to clear the authentication cookie.

### Token Expiration

The `access_token` cookie has a set expiration time. If the cookie expires, requests to protected endpoints will fail with a `401 Unauthorized` error. The user must log in again to receive a new authentication cookie.

