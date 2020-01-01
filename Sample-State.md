```javascript
{
  entities: {
    boards: {
      1: {
        id: 1,
        title: "FSP",
        creatorId: 9,
        listIds: [7, 15, 8],
        cardIds: [3, 13, 27, 31, 42]
      },
      2: {
        id: 2,
        title: "MERN Stack",
        creatorId: 25,
        listIds: [17, 25, 18],
        cardIds: [2, 7, 16, 53, 38]
      },
      3: {
        id: 3,
        title: "JavaScript Project",
        creatorId: 11,
        listIds: [4, 9, 23],
        cardIds: [41, 45, 46, 51]
      }
    },
    users: {
      9: {
        id: 9,
        username: "lady_micaela",
        boardMembershipIds: [1, 2, 3] ,
        commentIds: [5,7]
      },
      25: {
        id: 25,
        username: "brighteyes",
        boardMembershipIds: [2,3],
        commentIds: [1,2]
      }
    },
    lists: {
      7: {
        id: 7,
        title: "Things to Do",
        boardId: 1,
        cardIds: [10, 21, 13] 
      },
      15: {
        id: 15,
        title: "Doing",
        boardId: 1,
        cardIds: [2, 6]
      },
       8: {
        id: 8,
        title: "Done",
        boardId: 1,
        cardIds: [5, 14, 23, 28]
      }
    },
    cards: {
      2: {
        id: 2,
        title: "make sample state",
        listId: 15,
        description: "",
        dueDate: "01-02-20"
      },
      14: {
        id: 14,
        title: "make schema",
        listId: 8,
        description: "write out db tables, columns, and constraints",
        dueDate: ""
      }
    },
    comments: {
      1: {
        id: 1,
        authorId: 25,
        body: "once sample state is done, make sure to check in with project advisor"
      },
      5: {
        id: 5,
        authorId: 9,
        body: "note to self: card due dates are optional"
      },
       7: {
        id: 7,
        authorId: 9,
        body: "note to self: card descriptions are optional"
      }
    },
    boardMemberships: {
      10: {
        boardId: 1,
        memberId: 9,
      },
      11: {
        boardId: 2,
        memberId: 9,
      },
      12: {
        boardId: 3,
        memberId: 9,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    cardForm: ["Card title cannot be blank"],
    listForm: ["List title cannot be blank"],
    commentForm: ["Comment body cannot be blank"]
  },
  session: { currentUserId: 9 }
}
```