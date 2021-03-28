Now we have a command ready, we need to login and test our bot.

```js
client.on("ready", (c) => {
    console.log("Doge online :)")
});

client.login(process.env.DH_TOKEN, process.env.DH.REFRESH_TOKEN);
```

To run your bot, simple open cmd and type:

```fix
node index.js
```

Enjoy!