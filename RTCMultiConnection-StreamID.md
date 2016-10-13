> This page explains how to get (and/or use) `streamid` object using RTCMultiConnection.

One can get `streamid` using following methods:

```javascript
connection.onstream = function(event) {
    var streamid = event.streamid;
    var streamMediaType = event.type;
    var streamTracksType = 'unknown';

    if (event.stream.isAudio) {
        streamTracksType = 'AudioTrack';
    }

    if (event.stream.isVideo) {
        streamTracksType = 'AudioVideoTrack or OnlyVideoTrack';
    }

    if (event.stream.isScreen) {
        streamTracksType = 'ScreenPlusAudioTrack or OnlyScreenTrack';
    }
};
```

Get all local streams `stream-ids`:

```javascript
connection.attachStreams.forEach(function(stream) {
    var localStreamid = stream.streamid;
    var localStreamMediaType = stream.type;
    var localStreamTrackType = stream.isAudio || stream.isVideo || stream.isScreen;
});
```

Get all streams local and-or remote `stream-ids`:

```javascript
Object.keys(connection.streamEvents).forEach(function(streamid) {
    var stream = connection.streamEvents[streamid];
    var localStreamMediaType = stream.type;
    var localStreamTrackType = stream.isAudio || stream.isVideo || stream.isScreen;
});
```

Get specific user’s remote streams `stream-ids`:

```javascript
var user = connection.peers['target-userid'];
user.streams.forEach(function(remoteStreamId) {
    var stream = connection.streamEvents[remoteStreamId];
    var localStreamMediaType = stream.type;
    var localStreamTrackType = stream.isAudio || stream.isVideo || stream.isScreen;
});
```