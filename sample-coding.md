get user media
`function gotStream(stream) {
    window.AudioContext = window.AudioContext || window.webkitAudioContext;
    var audioContext = new AudioContext();

    // Create an AudioNode from the stream
    var mediaStreamSource = audioContext.createMediaStreamSource(stream);

    // Connect it to destination to hear yourself
    // or any other node for processing!
    mediaStreamSource.connect(audioContext.destination);
}

navigator.getUserMedia({audio:true}, gotStream);`

Web RTC Security:
[Security](http://www.ietf.org/proceedings/82/slides/rtcweb-13.pdf)

Developer tools

WebRTC stats for an ongoing session can be found at:
chrome://webrtc-internals page in Chrome
opera://webrtc-internals page in Opera
about:webrtc page in Firefox

