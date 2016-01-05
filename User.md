# User
When receiving some events the event will contain a user. The user contains the following items:
* The channel the user is currently in (user.channel)
* The name of the user (user.name)
* The user session (user.session)
* The id of the user if the user is registered (user.id)
* Wether the user is muted (user.mute)
* Wether the user is deafened (user.deaf)
* Wether the user is surpressed (user.surpress)
* Wether the user is self muted (user.self_mute)
* Wether the user is self deafened (user.self_deaf)
* The user texture (user.texture)
* The user comment (user.comment)
* The user hash (user.hash)
* The user texture hash (user.texture_hash)
* The user comment hash (user.comment_hash)
* Wether the user is a priority speaker (user.priority_speaker)
* Wether the user is recording (user.recording)

You can call the sendMessage() function on a user object. So to send a message to a user that connects to the server:
```javascript
client.on('userChange', function(event) {
    if(event.has(event.changeTypes.UserChangeConnected)) {
        event.user.sendMessage("Welcome " + event.user.name);
    }
});
```