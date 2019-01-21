## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + `Main`

+ `/`
  + `FeedIndex`
    - `QuestionIndexItem`
    - `AnswerIndexItem`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/users/:userId`
  + `ProfileComponent`
  + `QuestionIndex`
    + `QuestionIndexItem`
+ `/questions/new`
  + `QuestionForm`
+ `/questions/:questionId`
  + `QuestionShow`
    - `AnswerIndex`
    - `AnswerIndexItem`
    - `CommentForm`
+ `/answers/new`
  + `AnswerForm`
+ `/answers/:answerId/edit`
  + `AnswerForm`
+ `/comments/new`
  + `CommentForm`
+ `/comments/:commentId/edit`
  + `CommentForm`





