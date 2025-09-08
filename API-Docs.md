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
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJkZTA4ZGY4Ni03NDRjLTRmMWQtYTRlNC02OTlkODdkMWY5MzAiLCJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJleHAiOjE3NTkyMTAyNDN9.G1czcke7gw_LwkjNh9iwo57T_FfEvGVDrdQzXlVIa3Q",
  "token_type": "bearer"
}
```

**Error Responses**:
- `409 Conflict`: Email already registered
- `422 Unprocessable Entity`: Semantic error(s) in request payload

---

### `POST /api/auth/login` - User Login

**Description**: Authenticate a Google authorization code and return a JWT access token.

**Request Body**: `GoogleLogin`
```json
{
  "code": "code",
}
```

**Success Response** (`200 OK`): `Token`
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJkZTA4ZGY4Ni03NDRjLTRmMWQtYTRlNC02OTlkODdkMWY5MzAiLCJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJleHAiOjE3NTkyMTAyNDN9.G1czcke7gw_LwkjNh9iwo57T_FfEvGVDrdQzXlVIa3Q",
  "token_type": "bearer"
}
```

**Error Responses**:
- `401 Unauthorized`: Incorrect email or password
- `422 Unprocessable Entity`: Semantic error(s) in request payload

--- 
### `POST /api/auth/google` - Login With Google Account

**Description**: Authenticate a Google Account user and return a JWT access token.

**Request Body**: `UserLogin`
```json
{
  "email": "user@example.com",
  "password": "password"
}
```

**Success Response** (`200 OK`): `Token`
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJkZTA4ZGY4Ni03NDRjLTRmMWQtYTRlNC02OTlkODdkMWY5MzAiLCJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJleHAiOjE3NTkyMTAyNDN9.G1czcke7gw_LwkjNh9iwo57T_FfEvGVDrdQzXlVIa3Q",
  "token_type": "bearer"
}
```

**Error Responses**:
- `401 Unauthorized`: Incorrect email or password
- `422 Unprocessable Entity`: Semantic error(s) in request payload


## User Endpoints

All user endpoints require authentication via Bearer token in the Authorization header.

### `GET /api/users/me` - Get Current User

**Description**: Retrieve the current authenticated user's information.

**Headers**:
- `Authorization: Bearer <access_token>` (required)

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

**Headers**:
- `Authorization: Bearer <access_token>` (required)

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

**Headers**:
- `Authorization: Bearer <access_token>` (required)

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

**Headers**:
- `Authorization: Bearer <access_token>` (required)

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

**Description**: Retrieves a paginated list of all quizzes.

**Query Parameters**:
- `skip` (integer, optional, default: 0): Number of quizzes to skip.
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

**Headers**:
- `Authorization: Bearer <access_token>` (required)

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

**Headers**:
- `Authorization: Bearer <access_token>` (required)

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

### UserRead
```json
{
  "email": "string (email format)",
  "username": "string",
  "id": "UUID",
  "is_active": "boolean",
  "created_at": "datetime"
}
```

### UserRegisterResponse
```json
{
  "email": "string (email format)",
  "username": "string",
  "id": "UUID",
  "is_active": "boolean",
  "created_at": "datetime",
  "access_token": "string",
  "token_type": "string"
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
  "code": "code"
}
```

### GoogleUserData
```json
  "google_id": "google_id",
  "email": "example@doqu.com",
  "name": "doqu user"
```

### Token
```json
{
  "access_token": "string",
  "token_type": "string"
}
```

### ErrorResponse
```json
{
  "detail": "string"
}
```

## Authentication

The API uses JWT (JSON Web Token) based authentication. All protected endpoints require a valid Bearer token in the Authorization header.

### Getting a Token
1. Register a new user via `POST /api/auth/register`
2. Login via `POST /api/auth/login` to receive an access token
3. Login with Google account via `POST /api/auth/google' to receive an access token

### Using the Token
Include the token in the Authorization header for protected endpoints:
```
Authorization: Bearer <your_access_token>
```

### Token Expiration
Access tokens expire after a set period. When a token expires, you'll need to login again to get a new token.


