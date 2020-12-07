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
                catalog: [],
                collection: [],
                wishlist: [],
                followers: [],
                following: [],
                imageURL: null
            },
            19: {
                id: 19,
                username: 'turquoise',
                email: 'turquoise@me.com',
                location: 'San Francisco',
                link: 'turquoise.com',
                catalog: [],
                collection: [],
                wishlist: [],
                followers: [],
                following: [],
                imageURL: 'http://img.com/image19.jpg'
            }
        },
        items: {
            6: {
                id: 6,
                ownerId: 5,
                title: 'indigo blues',
                genre: 'alternative',
                price: 'free',
                type: 'album',
                released: false,
                about: 'this is a great item',
                collection: "blue and purple",
                imageURL: 'http://img.com/image6.jpg'
            },
            7: {
                id: 7,
                ownerId: 19,
                title: 'turquoise sunset',
                genre: 'experimental',
                price: 'any',
                type: 'album',
                released: true,
                about: 'this is a great item',
                collection: "blue and green",
                imageURL: 'http://img.com/image7.jpg'
            },
            8: {
                id: 8,
                ownerId: 19,
                title: 'in the forest',
                genre: 'alternative',
                price: '7',
                type: 'single',
                released: true,
                about: 'this is a great item',
                collection: null,
                imageURL: 'http://img.com/image8.jpg'
            },
            9: {
                id: 9,
                ownerId: 5,
                title: 'beanie',
                genre: null,
                price: '13',
                type: 'merch',
                released: 'true',
                about: 'this is a great item',
                collection: "blue and green",
                imageURL: 'http://img.com/image9.jpg'
            },
        },
        stories: {
            0: {
                id: 0,
                authorId: 5,
                title: 'In Search of Feeling',
                body: 'What can we know when..',
                imageURL: 'http://img.com/image0.jpg'
                
            }
            1: {
                id: 1,
                authorId: 19,
                title: 'Blending Music Like Color',
                body: 'Like paint and sound..',
                imageURL: 'http://img.com/image1.jpg'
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