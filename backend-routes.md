# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:user_id` - user show page
+ `POST /api/users` - user sign up page

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `topics`
+ `GET /api/users/:user_id/topics/` - index list of all topics

### `questions`
+ `GET /api/topics/:topic_id/questions/` - index list fo all questions
+ `POST /api/questions/` - create question
+ `GET /api/questions/:question_id/` - show question
+ `PATCH /api/questions/:question_id/` - edit question
+ `DELETE /api/questions/:question_id/` - remove question

### `answers`
+ `GET /api/questions/:question_id/answers/` - index list of all answers to that question
+ `POST /api/questions/:question_id/answers/` - answer form for answering that question
+ `GET /api/answers/:answer_id/` - show an answer
+ `PATCH /api/answers/:answer_id/` - edit answer
+ `DELETE /api/answers/:answer_id/` - remove answer

### `comments`
+ `GET /api/answers/:answer_id/comments` - return all comments for an answer
+ `POST /api/answers/:answer_id/comments` - create a comment for an answer
+ `GET /api/comments/:comment_id` - return a comment
+ `PATCH /api/comments/:comment_id` - edit a comment
+ `DELETE /api/comments/:comment_id`- delete a comment

### `likes`
+ `POST /api/questions/:question_id/likes` - like a question
+ `DELETE /api/questions/:question_id/likes` - unlike a question
