# Messages

DogeHouse consists of 3 main objects, Rooms, Users and Messages. You can find a Message object in a "message" event. Here is a simple Message Object:

**Note: Moderation capabilities aren't ready as of [28.03.21]. Message#peoplePreviewList is yet to instance Users**

```
Message {
  content: "I hope you enjoy it here. I'm Hugo's pet, made by @BronzW (pet help, to show all my commands)",
  tokens: [
    {
      v: "I hope you enjoy it here. I'm Hugo's pet, made by",
      t: 'text'
    },
    { v: 'BronzW', t: 'mention' },
    { v: '(pet help, to show all my commands)', t: 'text' }
  ],
  room: Room {
    voiceServerId: '',
    peoplePreviewList: [
      [Object], [Object],
      [Object], [Object],
      [Object], [Object],
      [Object], [Object]
    ],
    numPeopleInside: 21,
    name: 'catJAM and bot development',
    isPrivate: false,
    inserted_at: '2021-03-27T18:16:56.344410Z',
    id: '819ae88c-94aa-4377-a31f-5affa9178295',
    description: "I can't be bothered to te-type the desc\n",
    creatorId: 'c6eee802-7275-4190-9f72-4b2f56fc574c'
  },
  sentAt: '2021-03-28T10:48:35.941427Z',
  isWhisper: true,
  id: '3512f0fd-ff28-4e50-ac84-f9e2e4cd6172',
  author: User {
    username: 'Hugos_Pet',
    id: '1a42c346-c1e6-4cc8-8935-2ac875d1aa52',
    displayName: "Hugo's Pet",
    avatarUrl: 'https://avatars.githubusercontent.com/u/73337178?v=4'
  }
}
```

Tokens are Array-Object values for the message, you can use Message#content to see a built version of this.

# Author

The author property is an instance of "User", with the following properties:

* username
* id
* displayName
* avatarUrl

# Room

The room property is an instance of "Room", with the following properties and functions

* voiceServerId
* peoplePreviewList
* numPeopleInside
* name
* isPrivate
* inserted_at
* id
* description
* creatorId