# Events
The client emits an event when a user or a channel changes.

For now the client supports the following events:
* [ChannelChangeEvent](#ChannelChangeEvent)
* [UserChangeEvent](#UserChangeEvent)
* [ConnectEvent](#ConnectEvent)
* [TextMessageEvent](#TextMessageEvent)

Each event will receive an event object containing the event data. To get an idea of how it works for example when a user changes:
```javascript
client.on('userChange', function(event) {
    console.log(event.user.name + " has changed!");
});
```

## ChannelChangeEvent
When a channel change occurs you will receive an event object containing:
* A changetype (event.type)
* The channel that changes (event.channel)
* A function to check what event has occured (event.has(...))
* All types (event.changeTypes)

The ChannelChangeEvent can have the following types:
* ChannelChangeCreated
* ChannelChangeRemoved
* ChannelChangeMoved
* ChannelChangeName
* ChannelChangeLinks
* ChannelChangeDescription
* ChannelChangePosition
* ChannelChangePermission

To check wether an event has some sort of type:
```javascript
client.on('channelChange', function(event) {
    if(event.has(event.changeTypes.ChannelChangeCreated)) {
        //DO STUFF
    }
});
```

## UserChangeEvent
When a user change occurs you will receive an event object containing:
* The changetype (event.type)
* The user that changes (event.user)
* A function to check what event has occured (event.has(...)
* All types (event.changeTypes)

The UserChangeEvent can have the following types:
* UserChangeConnected
* UserChangeDisconnected
* UserChangeKicked
* UserChangeBanned
* UserChangeRegistered
* UserChangeUnregistered
* UserChangeName
* UserChangeChannel
* UserChangeComment
* UserChangeAudio
* UserChangeTexture
* UserChangePrioritySpeaker
* UserChangeRecording
* UserChangeStats

Checking what type of event you receive is the same as how you do it with channels.

## TextMessageEvent
When a textmessage is sent the TextMessageEvent will be triggered. You will receive an event object containing only a TextMessage object.

## ConnectEvent
When the client connects it wil receive some server data. The event object you receive when the client connects will contain:

* Server maximum bitrate (event.maximumBitrate)
* The welcome message (event.welcomeMessage)