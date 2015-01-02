> This wiki page answers questions like "Why RTCMultiConnection?".

## 1) Wider Support

If you use RTCMultiConnection, then audio/video/data will be working on **all** these browsers: 

* Chrome, Firefox, Opera, Safari and IE (both desktop and Android devices).

For Safari/IE, it is having a plugin: 

* https://github.com/muaz-khan/PluginRTC

## Open-Sourced & Fully Documented

RTCMultIConnection is open-sourced here:

* https://github.com/muaz-khan/RTCMultiConnection

And it is having API documentation as well:

* http://rtcmulticonnection.org/docs/

## Features

RTCMultiConnection is having following advantages:

* Always **up-to-dated**.
* Implements/Supports **all** "possible" WebRTC P2P features.
* Works in any environment. You just need to imagine a case/scenario, and RTCMultiConnection can easily be adjusted there without modifying the library itself.
* It cares about backward compatibility, as well as **maximum browsers support**.
* It supports features e.g. renegotiations, auto redial on failures, pre-recorded streaming, part-fo-screen sharing, easiest management of each and every stream, full control over peers, full control over how SDP is modified/shared, full control over both RTCPeerConnection and getUserMedia objects, direct/private messages, custom/fake data connections etc.

## Disadvantages

RTCMultIConnection is **currently** having following disadvantages:

* **SIP can't be used** with RTCMultiConnection, because SIP requires remote-user's SIP-URI as well i.e. SIP implements URI-to-URI instead of "channels/rooms/namespaces" model.
* It can't **easily** be integrated with existing media stacks e.g. jitis, kurento, licode, etc.

## Focuses Advance Users

RTCMultiConnection is designed for advance users, though.