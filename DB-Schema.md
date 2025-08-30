<details>
  <summary>DB Table Diagram</summary>
  <img width="652" height="812" alt="image" src="https://github.com/user-attachments/assets/207a76bb-3338-478e-9255-322ad60d6e86" />
</details>

## Users 
Store user information and stats
- `id`
- `name` - str
- `email` - str
- `password` - str
- `google_id` - str
- `is_active` - bool
- `created_at` - timestamp (default: now)

## Quizzes
Store quiz information linked to users
- `id`
- `owner_id` - str
- `title` - str (50 chars)
- `description` - str (250 chars)
- `category` - str (50 chars)
- `difficulty` - int
- `is_public` - bool
- `created_at` - timestamp (default: now)

## Questions
Store quiz information linked to quizzes
- `id`
- `quiz_id`
- `question_text` - str (250 chars)
- `type` - MC | TF | SM (default: MC)
- `time_limit` - int (default: 30)
- `point_value` - int (default: 1)
- `explanation` - str (250 chars)
- `correct_answer` - JSONB
- `possible_answers` - JSONB

## Games
Store room/game session and stats linked to quizzes
- `id`
- `quiz_id`
- `host_id`
- `mode` - live | solo
- `ended_at` - timestamp
- `time_taken` - int

## Game Players
Store user info from live sessions linked to games, users
- `id`
- `game_id`
- `user_id`
- `score` - int
- `rank` - int
- `joined_at` - timestamp

## Game Answers
Store answer information linked to games, users
- `id`
- `player_id`
- `question_id`
- `selected_answer` - jsonb
- `is_correct` - bool
- `time_taken` - int