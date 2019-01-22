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
    answers: {
      1: {
        id: 1,
        body: "There are many theories of consciousness, and our understanding of consciousness is very limited. This question is too broad",
        userId: 111,
        questionId: 1,
      },
    },
    topics: {
      1: {
        id: 1,
        body: 'Mind',
        questions: [1, 3]
      },
      2 :{
        id: 2
        body: "Physics"
        questions: []
      },
      3 :{
        id: 3
        body: "Ethics"
        questions: [2]
      }
    comments: {
      1: {
        userId: 42
        answerId: 1,
        body: 'User 111 is right. The real problem of consciousness has to do with explaining qualitative mental states, i.e., what something is like for a subject of experience. Some argue for a higher order theory of consciousness: that one has a higher order mental state causing one to be aware of a first order mental state. Others argue for first order theory of conscioussness: a mental state is itself aware of what something is like for that organism. There is no easy answer',
        answer: [1]
      },
    users: {
      11: {
        id: 11,
        username: "John Smith"
        email: "strongArmSmith@gmail.com"
        authoredQuestionsIds: [1, 3],
        upvoteAnswerIds: [1],
      },
      42: {
        id: 42,
        username: "Sherlock Holmes"
        email: "bakerStreetLondon@aol.com"
        authoredQuestionsIds: [2],
        upvoteAnswerIds: [1, 3],
      }
      111: {
        id: 111,
        username: "Shrodinger"
        email: "catInTheBox@hotmail.com"
        authoredQuestionsIds: [],
        upvoteAnswerIds: [],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question title cannot be blank"],
    AnswerForm: ["Answer body cannot be blank"],
    CommentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 42 }
}
```

