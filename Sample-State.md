# Sample State

```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "what is consciousness?",
        authorId: 11,
        upvoteIds: [11, 42]
      },
      2: {
        id: 2,
        title: "why is it ethical to kill live stock for food, but not for scientific experiments?",
        authorId: 42,
        upvoteIds: []
      },
      3: {
        id: 3,
        title: "if elephants have the most neurons, why aren't elephants the smartest animals?",
        authorId: 11,
        upvoteIds: [42]
      }
    },
    users: {
      11: {
        id: 11,
        username: "John Smith, former blacksmith",
        authoredQuestionsIds: [1, 3],
        upvoteAnswerIds: [1],
        
      },
      42: {
        id: 42,
        username: "Sherlock Holmes, long retired detective",
        authoredQuestionsIds: [2],
        upvoteAnswerIds: [1, 3],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question title cannot be blank"],
  },
  session: { currentUserId: 42 }
}
```