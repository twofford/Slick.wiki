```js
{
    entities: {
        
        users: {

            1: {
                id: 2,
                email: 'tomnook@gmail.com',
                username: 'Tom Nook',
                iconUrl: 'https://vignette.wikia.nocookie.net/animalcrossing/images/e/ef/NH-character-Tom_Nook.png/revision/latest?cb=20191228193640',
                channelIds: [1,2]
            },

            2: {
                id: 202,
                email: 'blathers@gmail.com',
                username: 'blathers',
                iconUrl: 'https://vignette.wikia.nocookie.net/animalcrossing/images/b/b3/NH-character-Blathers.png/revision/latest/scale-to-width-down/350?cb=20200229053519',
                channelIds: [1,2]
            }
        
        },

        channels: {

            1: {
                title: 'Nook\'s Cranny',
                channelType: 'public',
                channelMembers: [2,143],
                messageIds: [1]

            },

            2: {
                title: 'Tom Nook & Blathers\' Direct Message',
                channelType: 'private',
                channelMembers: [2,202],
                messageIds: [2]

            }
        },

        messages: {

            1: {
                userId: 1,
                channelId: 2,
                body: 'I\'ll be there with Bells on! Ho ho!'
            },

            2: {
                userId: 202,
                channelId: 1,
                body: 'Eeek! A bug...!'
            }
        }
    },

    errors: {},
    ui: {},
    sessions: {}
}};
```