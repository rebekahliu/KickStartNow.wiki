```js
{
  entities: { 
    projects: { 
      1: {
      id: 1,
      name: "The Next Big Project Idea", 
      body: "out this project to get our great product right out of production!", 
      user_id: 1
      }
    }, 
    user: { 
      1: {
      id: 1,
      username: "rebekahliu",
      email: "rebekahliu93@yahoo.com" 
      }
    },
    rewards: { 
      1: {
      id: 1,
      project_id: 1,
      reward: "A set of 3 of our new product",
      amount: 100
      }
    },
    backings: { 
      1: { 
      user_id: 1,
      project_id: 1,
      amount: 100
      }
    },
    categories: { 
      1: { 
      id: 1,
      name: "Entertainment"
      }
    },
    projectcategories: { 
      1: {
      project_id: 1,
      category_id: 1 
      }
    }
  },
  session: { 
    currentUser: { 
      id: 1,
      username: "rebekahliu" 
    }
  },
  ui: { loading: true/false },
  errors: { 
    session: [incorrect auth info],
    project: [project name cannot be blank],
    reward: [reward cannot be blank],
    backing: [backing amount cannot be 0] 
    }
  }
```