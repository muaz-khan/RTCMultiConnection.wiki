> This wiki explain:
> 
> **How to implement client-side (local) screen-sharing** without involving any 3rd-party service or extension or addon.

### First step

**Chrome users:** Make a ZIP of this:

* https://github.com/muaz-khan/Chrome-Extensions/tree/master/desktopCapture

Add `localhost` or `www.yourdomain.com` [here](https://github.com/muaz-khan/Chrome-Extensions/blob/master/desktopCapture/manifest.json#L17):

```json
"matches": ["https://localhost:8080/*"]
```

**Firefox users:** Make XPI of this:

* https://github.com/muaz-khan/Firefox-Extensions/tree/master/enable-screen-capturing

Add `localhost` or `www.yourdomain.com` [here](https://github.com/muaz-khan/Firefox-Extensions/blob/master/enable-screen-capturing/index.js#L7):

```javascript
var arrayOfMyOwnDomains = ['yourdomain.com', 'www.yourdomain.com', 'localhost'];
```

### Second step

1. **Chrome users:** [install above ZIP](http://superuser.com/a/247654)
2. **Firefox users:** [install above XPI](https://accessfirefox.org/Install_Addon_Manually.php)

### Third step

Download RTCMultiConnection codes:

* [rtcmulticonnection-v3.tar.gz](http://dl.webrtc-experiment.com/rtcmulticonnection-v3.tar.gz)

Or via `wget`:

```
mkdir RTCMultiConnection-v3
cd RTCMultiConnection-v3
wget http://dl.webrtc-experiment.com/rtcmulticonnection-v3.tar.gz
tar -zxvf rtcmulticonnection-v3.tar.gz
ls -a
```

Please check other options (e.g. NPM/Git/bower/etc.) here:

* https://github.com/muaz-khan/RTCMultiConnection

### Fourth step

Run the `server.js` file and open `https://localhost:9001` or `https://yourdomain.com:9001`:

```
node server.js

# if you installed via NPM
cd node_moduels/rtcmulticonnection
node server.js
```

### Last step

Try this demo:

* https://localhost:9001/demos/Screen-Sharing.html

> First user should open the room, and rest should join.

# Remember

1. RTCMultiConnection is running top over socket.io which means that everything is in your own hands
2. RTCMultiConnection is using 2-3 STUN/TURN servers however [you can always](http://www.rtcmulticonnection.org/docs/iceServers/) remove/skip 3rd party URLs
3. Screen sharing requires HTTPs in Firefox; however Chrome requires HTTPs for everything.
4. RTCMultiConnection, by default, tries to use fake-certificate however [you can use valid certificates as well](https://github.com/muaz-khan/WebRTC-Experiment/issues/62)
5. Firefox addon or chrome extension is required to enable screen for your domain or localhost

Addon or chrome-extension is required only for the person who shares his screen. Other users don't need to install anything.