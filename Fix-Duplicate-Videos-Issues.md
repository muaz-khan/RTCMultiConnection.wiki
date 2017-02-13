> This page explains how to fix duplicate cameras/videos issues.

## First technique

```javascript
connection.onstream = function(event) {
    // skip duplicate videos
    if (document.getElementById(event.streamid)) return;

    // give each video a unique ID
    event.mediaElement.id = event.streamid;

    // append video to HTML
    document.body.appendChild(event.mediaElement);
};
```

## Second technique

```javascript
var listOfVideos = {};

connection.onstream = function(event) {
    // skip duplicate videos
    if (listOfVideos[event.streamid]) return;

    // store "streamid" or "event" object in an array
    // this will help us skip duplicate videos
    // (as you can see in the above if-block)
    listOfVideos[event.streamid] = event.streamid;

    // append video to HTML
    document.body.appendChild(event.mediaElement);
};
```