Creating a client can be as easy as installing a module!

Lets start off with our index.js

```js
// no code :(
```

As you can see, we dont have much code here, lets fix that

```js
const { Client } = require('dogesword');
const client = new Client({
    isBot: true,
    prefix: "uwu!"
});
```

Now we have a client instance with the "uwu!" prefix. Now we can add a command listener

```js
client.on("command", async(cmd) => {
   if(cmd.content.startsWith("uwu!amipog") {
      return cmd.room.send("no you stink :)");
   }
});
```

Here we have made a simple "amipog" command, returning a nice message.


