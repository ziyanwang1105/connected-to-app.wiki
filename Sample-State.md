```
{
  entities:{
    connections:{
    1:{
      id: 1,
      connectionId: 22
      }
    },
    users:{
      22:{
        id: 22,
        email: abc@gmail.com
      },
      25:{
        id: 25,
        email: def@gmail.com
      }
    },
    postings:{
      1:{
        id: 1,
        authodId: 22,
        body: 'a regular post',
        jobPosting: false
      },
      2:{
        id: 2,
        authodId: 25,
        body: 'a job post',
        jobPosting: true
      }
    }
  },
  ui:{
    
  },
  errors:{
    login: ["Incorrect email/password combination"],
    postForm: ["Post body cannot be blank"]
  }
  session: { currentUserId: 25 }

}
```