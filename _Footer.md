## Endpoints
### _Create a Quiz_
**Endpoint**: POST /api/quizzes/

**Description**: Creates a new quiz.

**Request Body**: (QuizCreate schema)

```json
{
  "title": "Solar System Facts",
  "description": "A quiz about the planets and moons in our solar system.",
  "category": "Science",
  "difficulty": 4,
  "is_public": true
}
```
**Success Response (201 Created)**: (QuizRead schema)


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
**Error Response (422 Unprocessable Entity)**: Returned if validation fails (e.g., title is missing or too long).

### _Get a List of Quizzes_
**Endpoint**: GET /api/quizzes/

**Description**: Retrieves a paginated list of all quizzes.

**Query Parameters**:

    skip (integer, optional, default: 0): The number of quizzes to skip.

    limit (integer, optional, default: 100): The maximum number of quizzes to return.

**Success Response (200 OK)**: An array of QuizRead objects.

### _Get a Single Quiz_
**Endpoint**: GET /api/quizzes/{quiz_id}

**Description**: Retrieves a single quiz by its unique ID.

**Success Response (200 OK)**: A single QuizRead object.

**Error Response (404 Not Found)**: Returned if a quiz with the specified ID does not exist.

### _Update a Quiz_
**Endpoint**: PATCH /api/quizzes/{quiz_id}

**Description**: Updates one or more fields of an existing quiz. All fields are **_optional_**.

**Request Body**: (QuizUpdate schema)

```json
{
  "title": "Facts about our Solar System",
  "difficulty": 5
}
```
**Success Response (200 OK)**: The updated QuizRead object.

**Error Response (404 Not Found)**: Returned if a quiz with the specified ID does not exist.

### _Delete a Quiz_
**Endpoint**: DELETE /api/quizzes/{quiz_id}

**Description**: Permanently deletes a quiz.

**Success Response (204 No Content)**: An empty response indicating successful deletion.

**Error Response (404 Not Found)**: Returned if a quiz with the specified ID does not exist.