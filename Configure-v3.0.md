> v3.0 is latest (currently beta) release. This wiki explains how to use v3.0 in your applications, and how to configure ports, etc.

v3.0 beta is open-sourced here:

* [RTCMultiConnection-v3.0](https://github.com/muaz-khan/RTCMultiConnection/tree/master/RTCMultiConnection-v3.0)

You can even install using NPM:

```
npm install rtcmulticonnection-v3
```

## How to disable fake-HTTPs?

Go to [Signaling-Server.js Line: 1](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/Signaling-Server.js#L1):

```javascript
var useFakeKeys = false;
```

## How to use custom port?

Go to [Signaling-Server.js Line: 2](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/Signaling-Server.js#L2):

```javascript
process.env.PORT = 8080;
```

Also go to [RTCMultiConnection.js Line: 107](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/RTCMultiConnection.js#L107):

```javascript
socket = io.connect('http://localhost:8080/?userid=' + connection.userid);
```

## How to implement password protected rooms?

First of all, set event listeners:

```javascript
connection.onJoinWithPassword = function(remoteUserId) {
    var password = prompt(remoteUserId + ' is password protected. Please enter password:');
    connection.openOrJoin(remoteUserId, password);
};

connection.onInvalidPassword = function(remoteUserId, oldPassword) {
    var password = prompt(remoteUserId + ' is password protected. Your entered wrong password (' + oldPassword + '). Please enter valid pasword:');
    connection.openOrJoin(remoteUserId, password);
};

connection.onPasswordMaxTriesOver = function(remoteUserId) {
    alert(remoteUserId + ' is password protected. Your max password tries exceeded the limit.');
};
```

Use `openOrJoin` method to join the room; and pass 2nd argument as "password" of the room:

```javascript
connection.openOrJoin(roomId, roomPassword);
```

Demo:

* [Password-Protected-Rooms.html](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/demos/Password-Protected-Rooms.html)

## How to use getScreenId.js?

Link ["getScreenId.js"](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/getScreenId.js) instead of ["Screen-Capturing.js"](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/Screen-Capturing.js):

```html
<script src="/getScreenId.js"></script>
```

At the end of ["getScreenId.js"](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/getScreenId.js), add this function:

```javascript
function getScreenConstraints(callback) {
   getScreenId(function(error, sourceId, screen_constraints) {
      callback(error, screen_constraints);
   });
}
```

Now your code will be using `getScreenId.js` for screen capturing.

## Two-Way & One-Way media streaming

Reference demo:

* [Audio+ScreenSharing.html](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/demos/Audio%2BScreenSharing.html)

```javascript
connection.session = {
    audio: 'two-way',
    screen: 'one-way'
};
```

**Note:** Above snippet will NOT work in current v3.0 release however you'll see it in action soon.

## Disconnect & Rejoin

Reference demo:

* [Disconnect+Rejoin.html](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/demos/Disconnect%2BRejoin.html)

```javascript
// to support manual rejoin
connection.autoReDialOnFailure = false;

document.getElementById('open-room').onclick = function() {
    connection.open('roomId');
};

document.getElementById('join-room').onclick = function() {
    connection.connectionDescription = connection.join('roomId');
};

document.getElementById('disconnect-room').onclick = function() {
    if(!connection.peers[connection.connectionDescription.remoteUserId]) return;
    connection.peers[connection.connectionDescription.remoteUserId].peer.close();    
};
document.getElementById('rejoin-room').onclick = function() {
    connection.rejoin(connection.connectionDescription);
};
```

## Suggestions for OneWay streaming

```javascript
connection.session = {
    screen: true, // screen || audio || video
    oneway: true
};

connection.sdpConstraints.mandatory = {
    OfferToReceiveAudio: false,
    OfferToReceiveVideo: false
};
```

## Suggestions for File Sharing

```javascript
// by default, it is "false".
connection.enableFileSharing = true;

// 'data' must be true
connection.session.data = true;

connection.onmessage = function(event) {};
connection.onopen    = function(event) {};

// progress-bars will be appended to this element
connection.filesContainer = document.getElementById('files-container');

document.getElementById('share-file').onclick = function() {
    var fileSelector = new FileSelector();
    fileSelector.selectSingleFile(function(file) {
        connection.send(file);
    });
};
```

## IE11 and Safari?

1. Install [this plugin](https://github.com/sarandogou/webrtc-everywhere#downloads)
2. Use `xhr-polling` [here](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/Signaling-Server.js#L62)

```javascript
io.set('transports', [
    'xhr-polling' // To make sure it works in Internet Explorer 11
]);
```

Don't forget to link [`Plugin.EveryWhere.js`](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection-v3.0/Plugin.EveryWhere.js):

```html
<script src="/Plugin.EveryWhere.js"></script>
```

**Note:** Data connection (file sharing / text chat) may NOT work in IE/Safari, because IE/Safari seems using RTP-datachannels however v3.0 uses SCTP. Both can't be interopted.

Are you missing some points? Please modify this wiki or drop a mail at muazkh@gmail.com
