> With tiny modifications, same code can be used for external WebRTC demos as well.
>
> Purpose: **Detect SCTP or RTP latency.**

```javascript
var latency_PING_sentAt;
var latencies = [];

function detectLatency(dontReset) {
    if (!dontReset) {
        latencies = [];
    }
    latency_PING_sentAt = (new Date).toISOString();
    connection.send('PING_For_LATENCY_detection');
}

connection.onmessage = function(e) {
    if (e.data === 'PING_For_LATENCY_detection') {
        var latency_PONG_sentAt = (new Date).toISOString();
        connection.send({
            latency_PONG_sentAt: latency_PONG_sentAt
        });
    }

    if (e.data.latency_PONG_sentAt) {
        var latency = new Date(e.data.latency_PONG_sentAt) - new Date(latency_PING_sentAt);

        if (latencies.length < 60) {
            latencies.push(latency);
            detectLatency(true); // retry until we get 60 latencies
            return;
        }

        // now we need to detect average latency

        var sum = 0;
        for (var i = 0; i < latencies.length; i++) {
            sum += parseInt(latencies[i], 10);
        }

        var avg = sum / latencies.length;

        alert('Average latency in milliseconds: ' + avg + '\nAll latencies: ' + latencies.join(', '));
    }
};
```

Now call `detectLatency` method.