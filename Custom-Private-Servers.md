> This wiki page explains how to integrate/use your custom "private" signaling & NAT-traversing servers within your RTCMultiConnection applications.

RTCMultiConnection is using two kinds of 3rd-party (external) servers:

1. ICE-servers
2. Signaling servers

The concept of these servers is explained here:

* http://muaz-khan.blogspot.com/2013/12/i-want-to-learn-webrtc.html

## NAT-traversing Servers

BTW, RTCMultiConnection is exposing an array object named as "iceServers":

* http://www.rtcmulticonnection.org/docs/iceServers/

This array object allows you override/overwrite default ice servers so you'll be using your own custom but "private" ice servers:

```javascript
// don't forget to set it "false"
// to force RTCMultiConnection NEVER get any external ice server
connection.getExternalIceServers = false;

var iceServers = [];

iceServers.push({
    url: 'turn:domain.com:443?transport=tcp',
    credential: 'password',
    username: 'username'
});

connection.iceServers = iceServers;
```

`getExternalIceServers` is a boolean property that allows you force RTCMltiConnection to NEVER get ice servers from XirSys.

Here is how to install your own custom/private TURN server:

* https://www.webrtc-experiment.com/docs/TURN-server-installation-guide.html

Now, RTCMultiConnection is using ice servers from your own installation paths. RTCMultiConnection will NEVER be getting any external ice server.

## Signaling Servers

Now, regarding using your custom signaling servers, there are two options:

1. Either use your own "existing" signaling implementations
2. Or, use signaling implementations that I already included in my github repositories

Regarding 1st option; you should check this:

* https://github.com/muaz-khan/WebRTC-Experiment/blob/master/Signaling.md

Regarding 2nd option, here are some existing signaling implmentations:

1. [Socket.io over Node.js](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/socketio-over-nodejs)
2. [WebSocket over Node.js](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/websocket-over-nodejs)
3. [WebSync for Signaling](https://github.com/muaz-khan/WebSync-Signaling) — useful only for .NET developers
4. [XHR/XMLHttpRequest Signaling](https://github.com/muaz-khan/XHR-Signaling) — useful for both .NET and PHP developers!

`openSignalingChannel` is a method declaration that you can overwrite/override in your applications to easily force to use your own custom/private signaling servers. Above all examples are overriding it:

* http://www.rtcmulticonnection.org/docs/openSignalingChannel/

Some relevant posts:

* https://www.webrtc-experiment.com/docs/WebRTC-Signaling-Concepts.html
* http://www.RTCMultiConnection.org/FAQ/
* http://www.RTCMultiConnection.org/docs/sessionid/
* http://www.RTCMultiConnection.org/docs/channel-id/