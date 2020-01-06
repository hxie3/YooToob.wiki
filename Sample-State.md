```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'Yugi',
        email: 'heartofthecards@gmail.com',
        uploadedVideos: [1]
      },
      2: {
        id:2,
        username: 'Kaiba',
        email: 'ihavemoney@gmail.com',
        uploadedVideos: [2]
      }
    },
    videos: {
      1: {
        id: 1,
        title: 'Exodia the Forbidden One',
        description: 'Never before seen summoning of Exodia!',
        views: 404,
        likes: 422,
        dislikes: 1,
        publishDate: 'January 1st, 2020',
        userId: '1'
      },
      2: {
        id: 2,
        title: 'The Newest Duel Monsters Duel Disk',
        description: 'Only for the most elite duelists',
        views: 1000000,
        likes: 1000000,
        dislikes: 0,
        publishDate: 'February 19, 2020',
        userId: '2'
      }
    }
  },
  comments: {
    1: {
      id: 1,
      author_id: 1,
      video_id: 1,
      body: 'There are no pathetic cards in my deck Kaiba'
    },
    2: {
      id: 2,
      author_id: 2,
      video_id: 2,
      body: 'Purchase merch now at www.KaibaCorp.com!'
    }
  },
  likes: {
    1: {
      id: 1,
      user_id: 1,
      video_id: 1,
      like: true
    },
    2: {
      id: 2,
      user_id: 2,
      video_id: 1,
      like: false
    }
  },
  session: {
    currentUserId: 1
  },
  errors: {
    video: ['Must have a title'],
    login: ['Incorrect email or password']
  },
  ui: {
  }
}
```