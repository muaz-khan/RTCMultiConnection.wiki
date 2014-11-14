> This wiki page lists all possible breaking changes in RTCMultiConnection. 
> 
> Please check appropriate version numbers.

## v2.2.1

* `connection.stats.sessions` is removed; use `connection.sessionDescriptions` instead.
* `connection.stats.numberOfSessions` is removed; use `connection.numberOfSessions` instead.
* `connection.stats.numberOfConnectedUsers` is removed; use `connection.numberOfConnectedUsers` instead.
* `connection.getStats` and `connection.stats` are removed.

## v2.0.9

[`connection.UA`](http://www.rtcmulticonnection.org/docs/UA/) updated for "is***":

| Invalid        | Valid           |
| ------------- |-------------|
| connection.UA.Chrome | `connection.UA.isChrome` |
| connection.UA.Firefox | `connection.UA.isFirefox` |
| connection.UA.Opera | `connection.UA.isOpera` |
| connection.UA.MobileDevice | `connection.UA.isMobileDevice` |

New: `isIE`, `isSafari`, and `version`.

## v2.0

Removed `connection.caniuse.checkIfScreenSharingFlagEnabled`.

## v1.9

[`connection.dontAttachStream`](http://www.rtcmulticonnection.org/docs/dontAttachStream/) merely skips to call `addStream` method. [`connection.dontCaptureUserMedia`](http://www.rtcmulticonnection.org/docs/dontCaptureUserMedia/) is added to skip calling `getUserMedia`.

## v1.8

Removed: `connection.onstats`. Try [`onstatechange`](http://www.rtcmulticonnection.org/docs/onstatechange/) instead.

## v1.7

Removed: [Admin/Guest](http://www.rtcmulticonnection.org/docs/admin-guest/) feature.

## v1.3

Auto-session establishment feature removed.