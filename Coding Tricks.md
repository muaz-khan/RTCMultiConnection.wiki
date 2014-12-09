> This wiki page explains some useful RTCMultiConnectilon coding tricks.

##### Adding screen at runtime?

```javascript
document.getElementById('share-screen').onclick = function() {
    this.disabled = true;

    if (connection.UA.isChrome) {
        connection.DetectRTC.screen.getChromeExtensionStatus(function(status) {
            if (status == 'installed-enabled') {
                connection.addStream({
                    screen: true,
                    oneway: true
                });
            }

            if (status == 'installed-disabled') {
                alert('Please enable chrome extension and reload the page. It seems that chrome extension is installed but disabled. Or maybe you are using localhost or non-allowed domain.');
            }

            if (status == 'not-installed') {
                alert('Please install chrome extension. It seems that chrome extension is not installed.');
            }

            if (status == 'not-chrome') {
                alert('Please either use Chrome or Firefox to share screen.');
            }
        });
    }

    if (connection.UA.isFirefox) {
        connection.addStream({
            screen: true,
            oneway: true
        });
    }
};
```

##### User is expected to be NOT having microphone or webcam?

```javascript
if (connection.UA.isChrome) {
    connection.DetectRTC.load(function() {
        if (!connection.DetectRTC.hasMicrophone) {
            connection.mediaConstraints.audio = false;
            connection.session.audio = false;
        }

        if (!connection.DetectRTC.hasWebcam) {
            connection.mediaConstraints.video = false;
            connection.session.video = false;
        }
    });
}

document.getElementById('join').onclick = function() {
    connection.channel = prompt('Enter room-id');

    if (!connection.UA.isChrome) {
        connection.join({
            sessionid: connection.channel,
            userid: connection.channel,
            extra: {},
            session: connection.session
        });

        return;
    }

    connection.DetectRTC.load(function() {
        if (!connection.DetectRTC.hasMicrophone) {
            connection.session.audio = false;
            connection.mediaConstraints.audio = false;
        }

        if (!connection.DetectRTC.hasWebcam) {
            connection.session.video = false;
            connection.mediaConstraints.video = false;
        }

        connection.join({
            sessionid: connection.channel,
            userid: connection.channel,
            extra: {},
            session: connection.session
        });
    });
};
```

##### Date-only connection?

```javascript
connection.sdpConstraints.mandatory = {
    OfferToReceiveAudio: false,
    OfferToReceiveVideo: false
};
```

##### Facing media capturing error?

```javascript
connection.mediaConstraints = {
    video: true,
    audio: true
};
```

##### Worried about too many messages?

To reduce number of messages, you can call [`open`](http://www.rtcmulticonnection.org/docs/open/) method with `dontTransmit:true`. Also, you should use `trickleIce=false`:

```javascript
connection.trickleIce = false;

// the person who'll moderator the room
connection.userid = connection.channel
connection.open({
     dontTransmit: true,
     sessionid: connection.channel,
     onMediaCaptured: function() { }
});

// the person who will join
connection.join({
     sessionid: connection.channel,
     userid: connection.channel,
     extra: {},
     session: connection.session
});
```

##### Stereo audio?

```javascript
connection.mediaConstraints.audio = {
    mandatory: {},
    optional: [{
        echoCancellation: false
    }]
};
```

And:
* http://www.rtcmulticonnection.org/docs/processSdp/#maxaveragebitrate

##### Voice Activity Detection

RTCMultiConnection-v2.2.4 (latest) updates disables [`onspeaking`](http://www.rtcmulticonnection.org/docs/onspeaking/) event for remote stream; which means that only local media stream's activity is detected using `hark.js`. 

Below code-snippets are using [`onmute`](http://www.rtcmulticonnection.org/docs/onmute/), [`onstream`](http://www.rtcmulticonnection.org/docs/onstream/), [`onspeaking`](http://www.rtcmulticonnection.org/docs/onspeaking/) and [`onmessage`](http://www.rtcmulticonnection.org/docs/onmessage/) events to implement following tasks:

1. Ask `hark.js` to detect activity of local stream(s).
2. As soon as `onspeaking` event is fired; send a custom message or datachannel message to remote peers to tell them sync the activity.
3. Remote peers can either receive message using `onmessage` event or [`onCustomMessage`](http://www.rtcmulticonnection.org/docs/onCustomMessage/) event.
4. `onmute` is used to ask `hark.js` pause watching the voice activity i.e. stop-watching until `stream.resume` method is invoked.

`stream.pause` and `stream.resume` are NEW methods implemented in v2.2.4 and MUST be used using `if-block`.

Here is how to implement voice activity detection in your applications:

```javascript
// don't forget to link this:
// https://github.com/muaz-khan/RTCMultiConnection/blob/master/dev/hark.js

connection.onspeaking = function(e) {
    if (connection.numberOfConnectedUsers > 0) {
        // You can even use "sendCustomMessage"
        connection.send({
            streamid: e.streamid,
            speaking: true
        });
    }
    e.mediaElement.style.border = '3px dotted red';
};

connection.onsilence = function(e) {
    // "numberOfConnectedUsers" is checked because we are using data channels
    // you shouldn't use this block if you're using "sendCustomMessage"
    if (connection.numberOfConnectedUsers > 0) {
        // You can even use "sendCustomMessage"
        connection.send({
            streamid: e.streamid,
            silence: true
        });
    }

    e.mediaElement.style.border = '1px solid rgb(0, 0, 0)';
};

connection.onmute = function(event) {
    if (event.session.video) {
        event.mediaElement.src2 = event.mediaElement.src;
        event.mediaElement.src = '';
        event.mediaElement.style.background = 'transparent url(https://cdn.webrtc-experiment.com/images/muted.png) no-repeat center center';
        return;
    }

    if (event.stream.pause) {
        // for audio-streams
        // ask hark.js to resume looping and checking for voice activity
        event.stream.pause();
    }
};

connection.onunmute = function(event) {
    if (event.session.video) {
        event.mediaElement.src = event.mediaElement.src2;
        event.mediaElement.play();
        event.mediaElement.style.background = '';
        return;
    }

    if (event.stream.resume) {
        // for audio-streams
        // ask hark.js to stop looping and checking for voice activity
        event.stream.resume();
    }
};

connection.session = {
    audio: true,
    video: true,
    data: true //------ data-channels
};

connection.onmessage = function(event) {
    if (event.data.speaking) {
        var mediaElement = document.getElementById(event.data.streamid);
        if (mediaElement) mediaElement.style.border = '3px dotted red';
        return;
    }
};

connection.onstream = function(e) {
    e.mediaElement.id = e.streamid; // ---------- set ID
    document.body.appendChild(e.mediaElement);
};
```
