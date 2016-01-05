# Getting started with NoodleJS
First use `npm install noolde-js` to install the client. Next create a new javascript file where you want to create you're bot. The basic setup is
```javascript
var NoodleJS = require('noodle-js');

var client = NoodleJS.newClient({
    url: 'mymumbleserver.domain',
    name: 'NoodleJS'
});
```