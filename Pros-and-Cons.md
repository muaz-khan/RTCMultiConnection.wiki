> This wiki page answers questions like "Why RTCMultiConnection?".

## Broad Browser Support

If you use RTCMultiConnection, then audio/video/data will be working on **all** these browsers:

![Chrome](https://raw.github.com/alrra/browser-logos/master/chrome/chrome_48x48.png) | ![Firefox](https://raw.github.com/alrra/browser-logos/master/firefox/firefox_48x48.png) | ![Opera](https://raw.github.com/alrra/browser-logos/master/opera/opera_48x48.png) | ![Safari](https://raw.github.com/alrra/browser-logos/master/safari/safari_48x48.png) | ![IE](https://raw.github.com/alrra/browser-logos/master/internet-explorer/internet-explorer_48x48.png) |
--- | --- | --- | --- | --- | --- |
Chrome | Firefox | Opera | Safari\* | IE (both desktop and Android devices)\* 

\*Safari & IE require a plugin: https://github.com/muaz-khan/PluginRTC

## Open-Sourced & Fully Documented

RTCMultIConnection is open-sourced here: 

* https://github.com/muaz-khan/RTCMultiConnection

Extensive API Documentation: 

* http://rtcmulticonnection.org/docs

## Features

RTCMultiConnection has the following benefits:

* Always **up-to-date**.
* Implements/Supports **all** "possible" WebRTC P2P features.
* **Very flexible** and can easily be integrated within any imaginable scenario without modifying the library itself.
* **Backward compatibility** is a priority, as well as **maximum browser support**.
* Some noteworthy functionality includes: 
  * Auto-redial on failures
  * Custom/fake data connections
  * Direct/private messages
  * Easy management of each and every stream
  * Full control over peers
  * Full control over how SDP is modified/shared
  * Full control over both RTCPeerConnection and getUserMedia objects
  * Part-of-screen sharing
  * Pre-recorded streaming
  * Renegotiation

## Disadvantages

RTCMultiConnection _currently_ has the following disadvantages:

* **SIP can't be used** with RTCMultiConnection, because SIP requires the remote-user's SIP-URI as well i.e. SIP implements URI-to-URI instead of "channels/rooms/namespaces" model.
* It can't be integrated (easily) with existing media stacks e.g. jitis, kurento, licode, etc.

## Advanced User Focus

RTCMultiConnection is designed for users with a solid understanding of web/WebRTC technologies.