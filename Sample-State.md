```javascript

{
  entities: {
    users: {
      1:  {
        id: 1,
        email: "dave@appacademy.com",
        first_name: "Dave",
        last_name: "Pease"
      },
      2: {
        id: 2,
        email: "will@yahoo.com"
        first_name: "Will",
        last_name: "Yahoo"
      }
    },
    classes: {
      1: {
        id: 1,
        creatorId: 2,
        title: "French verbs",
        deckIds: [12,34,35,37,38,455]
      },
      22: {
        id: 22,
        creatorId: 1,
        title: "US History",
        deckIds: [99,100,101,102,103,104,105]
      }
    },
    decks: {
      34: {
        id: 34,
        title: "Marketplace verbs",
        classId: 1,
        cardIds: [22,23,24,25,26,27,28,29,30]
      },
      99: {
        id: 99,
        title: "Pre-Revolution",
        classId: 22,
        cardIds: [45,46,47,48,49]
      },
    },
    cards: {
      22: {
        id: 22,
        question: "Whats the french verb for 'sell'?",
        answer: "Vendre",
        confidenceScore: 3
      },
        id: 23,
        question: "Whats the french verb for 'buy'?",
        answer: "Achete",
        confidenceScore: 1
      }
    },
    views: {
      567: {
        id: 567,
        userId: 2,
        cardId: 23,
        lastViewed: "Mon Nov 09 2020 20:46:35 GMT-0800 (Pacific Standard Time)",
        userScore: 4
      },
      568: {
        id: 568,
        userId: 2,
        cardId: 24,
        lastViewed: "Mon Nov 09 2020 20:47:35 GMT-0800 (Pacific Standard Time)",
        userScore: 1
      }
    },
  }
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password."],
    classForm: ["Name cannot be blank"]
  },
  session: {currentUserId: 2},
  ui: {
    modal: //defaults to null, will be set to a string representing which component to show
  }
}
``` 