```js 
{
    entities: {
        users: {
            5: {
                id: 5,
                username: 'indigo',
                email: 'indigo@me.com',
                location: 'New York',
                link: 'indigo.com',
                catelog: [],
                collection: [],
                wishlist: [],
                followers: [],
                following: []
            },
            19: {
                id: 19,
                username: 'turquoise',
                email: 'turquoise@me.com',
                location: 'San Fransisco',
                link: 'turquoise.com',
                catelog: [],
                collection: [],
                wishlist: [],
                followers: [],
                following: []
            }
        },
        music: {
            6: {
                id: 6,
                ownerId: 5,
                title: 'indigo blues',
                genre: 'jazz',
                price: 'free'
            },
            7: {
                id: 7,
                ownerId: 19,
                title: 'turquoise sunset',
                genre: 'experimental',
                price: 'any'
            }
        },
        stories: {
            0: {
                id: 0,
                authorId: 5,
                title: 'In Search of Feeling',
                body: 'What can we know when..'
                
            }
            1: {
                id: 1,
                authorId: 19,
                title: 'Blending Music Like Color',
                body: 'Like paint and sound..'
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ['Incorrect username/password combination'],
        musicForm: ['Audio must be uploaded'],
        sessionErrors: ['You must be logged in to do that'],
        postErrors: ['Song did not successfully save']
    }
    session: {
        currentUser: 19
    }
}  
```