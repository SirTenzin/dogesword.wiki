Now we have a command ready, we need to login and test our bot. We need to make sure we actually join a room too!

```js
client.on("ready", (c) => {
    console.log("Doge online :)")
});

client.on("addRoom", (room) => {
    if(room.name == "tenzin is cute") { room.join(); }
});

client.login(process.env.DH_TOKEN, process.env.DH.REFRESH_TOKEN);
```

To run your bot, simple open cmd/bash/terminal and type:

```fix
node index.js
```

Enjoy!