There may be an instance where you want to synchronise your own code to the video compositors notion of time. There's a mechanism to do this called regsiterMediaSourceListener. It allows you to attach a series of callbacks to a MediaSource on the timeline.



``` JavaScript
var playlist = {
    "tracks":[
        [{id:"video1", start:0, duration:10, src:"video.mp4"}]
    ]
}

var canvas = document.getElementById('canvas');
var videoCompositor = new VideoCompositor(canvas);
videoCompositor.playlist = playlist;

var listener = {
    render : function(mediaSource, renderParameters){
    }
}

videoCompositor.registerMediaSourceListener('video1', listener);
videoCompositor.play();

```