> This wiki page explains how to link `RTCMultiConnection.js`.

## CDN Resources

Usually you use word `cdn` e.g.:

```html
<script src="https://cdn.webrtc-experiment.com/RTCMultiConnection.js"></script>
```

If a resource fails to load in your location, it means that Google services are either blocked, or antivirus software is configured to block some of GoogleDrive addresses. Then you need to use word `www` instead of `cdn`:

```html
<script src="https://www.webrtc-experiment.com/RTCMultiConnection.js"></script>
```

You can even get latest file from RTCMultiConnection webpage:

```html
<script src="https://www.RTCMultiConnection.org/latest.js"></script>
```

You can even link a specific version number; e.g.

```html
<script src="https://cdn.webrtc-experiment.com/RTCMultiConnection-v2.2.2.js"></script>
<script src="https://www.webrtc-experiment.com/RTCMultiConnection-v2.2.2.js"></script>
```

## Why a resource fails to load?

If you're using `www` based link; it sometimes fails because it is hosted on a shared server from `www.arvixe.com`.

If you're using `cdn` based link; it is using Google Drive for serving static resources; and some areas in the globe (e.g. China), are blocking all (or many of) Google servers.

If you're using `latest.js` file from `RTCMultiConnection.org`; it is also using a shared server.

## Best solution?

CDN based links are preferred; however otherwise you can link RAW content [directly from github](https://github.com/muaz-khan/RTCMultiConnection/blob/master/RTCMultiConnection.js).

```html
<script src="https://cdn.rawgit.com/muaz-khan/RTCMultiConnection/master/RTCMultiConnection.js"></script>

<!-- or a plain text -->
<script src="https://raw.githubusercontent.com/muaz-khan/RTCMultiConnection/master/RTCMultiConnection.js"></script>
```