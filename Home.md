# Local Passport

## Example

```js
const myBestDatabase = require("./myBestDatabase");
const app = require("express")();
const Passport = require("./Passport");
const passport = new Passport({
    config: true,
    configFile: "./data.json"
})
    .setUserCallback(id => myBestDatabase.getUserById(id))
    .setLoginCallback(req => console.log(`User #${req.user.id} logged in!`))
    .setLogoutCallback(req => console.log(`User #${req.user.id} logged out!`));

app.use(passport.callback);

app.get("/login", (req, res) => {
    if(req.user.isAuthenticated()) return res.send("You are already logged in!");
    const username = req.query.username;
    const password = req.query.password;
    const userId = myBestDatabase.getUserByLoginInfo(username, password).id;
    if(userId === null) return res.send("Wrong login information!");
    passport.createSession(req, res, userId);
});

app.get("/logout", (req, res) => {
    if(!req.user.isAuthenticated()) return res.send("You are already logged out!");
    passport.removeSession(req);
    res.send("You are successfully logged out!");
});

app.listen(3000);
```

# Discord Passport

## Example

```js
const express = require("express");
const app = express();
const Passport = require("../Passport").Discord;
const passport = new Passport({
    config: true,
    configFile: "./discord.json",
    clientId: "123456789012345678",
    clientSecret: "tH4TsN0tv4l1d",
    callbackURL: "http://localhost:3000/login",
    scopes: ["identify"]
})
    .setLoginCallback(req => console.log(`User #${req.discord.id} logged in!`))
    .setLogoutCallback(req => console.log(`User #${req.discord.id} logged out!`));

app.use(passport.callback);

app.get("/login", passport.createLoginCallback({
    success: (accessData, discordData) => console.log(accessData, discordData),
    error: error => console.error(error),
    redirectURL: "/"
}));

app.get("/logout", (req, res) => {
    passport.removeSession(req);
});

app.listen(3000);
```