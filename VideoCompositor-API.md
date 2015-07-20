## Overview

**Constructor**
* VideoCompositor()

**Instance Properties**

* VideoCompositor.currentTime
* VideoCompositor.playlist

**Instance Methods**
* VideoCompositor.play()
* VideoCompositor.pause()
* VideoCompositor.addEventListener()

**Constructor Methods**
* VideoCompositor.validatePlaylist()
* VideoCompositor.renderPlaylist()
* VideoCompositor.calculatePlaylistDuration()

## Constructor
The video compositor constructor takes a canvas element as it's one parameter. This is the canvas onto which the output of the compositor will be rendered. It should be able to support WebGL rendering.
```JavaScript
    var canvas = document.getElementById('player-canvas');
    var videoCompositor = new VideoCompositor(canvas);
```

## Instance Properties

### VideoCompositor.currentTime
The current playhead position through the currently playing playlist. This can be set in order to seek to a given position in a playlist.

### VideoCompositor.playlist
See [[Playlists | Playlists]] for full documentation.

This provides access to the current playlist. Content can be added/removed to the playlist dynamically at play time. Removing a currently playing media source or a media source which is currently pre-loading may result in undefined behavior. The set playlist is run through the playlist validator to make sure it's OK.

```JavaScript
var playlist = {
    "tracks":[
        [{type:"video", sourceStart:0, start:0, duration:5, src:"video1.mp4", id:"1"}]
    ]
};
var canvas = document.getElementById("canvas-id");
var videocompositor = new VideoCompositor(canvas);
videocompositor.playlist = playlist;
```


## Instance Methods

### VideoCompositor.play()
Starts playing the current playlist. Stop will be called once the end of the playlist has been reached.

### VideoCompositor.pause()
Pauses the currently playing content.

### VideoCompositor.addEventListener()
This is a shim to give the VideoCompositor DOM element like events. They following events are supported: play, pause, seek, ended.

```JavaScript
var canvas = document.getElementById('canvas');
var videoCompositor = new VideoCompositor(canvas);

videoCompositor.addEventListener("play", function(time){
    console.log("Playing at time ", time);
});

videoCompositor.addEventListener("pause", function(time){
    console.log("Pausing at time ", time);
});

videoCompositor.addEventListener("seek", function(time){
    console.log("Seeking to time ", time);
});

videoCompositor.addEventListener("ended", function(time){
    console.log("Playlist finished ", time);
});
```


## Constructor Methods

### VideoCompositor.validatePlaylist()
Takes a playlist and validates it for a range of common errors.
```JavaScript
var playlist = {
    "tracks":[
        [{type:"video", sourceStart:0, start:0, duration:5, src:"video1.mp4", id:"1"}]
    ]    
};
VideoCompositor.validatePlaylist(playlist);
```

### VideoCompositor.renderPlaylist()
Accepts a playlist and a canvas element and renders a simple representation of the playlist to the canvas. Also optionally takes a currentTime which renders a playhead marker over the playlist.
The following code renders a static view of the playlist.
```JavaScript
var playlist = {
    "tracks":[
        [{type:"video", sourceStart:0, start:0, duration:5, src:"video1.mp4", id:"1"}],
        [                                    {type:"image", start:2.5, duration:5, src:"image.png", id:"2"}]
    ]    
};
var canvas = document.getElementById('canvas-id')
VideoCompositor.renderPlaylist(playlist, canvas);
```

To render a live updating version of the playlist the following approach can be used

```JavaScript
var playlist = {
    "tracks":[
        [{type:"video", sourceStart:0, start:0, duration:5, src:"video1.mp4", id:"1"}],
        [                                   {type:"image", start:2.5, duration:5, src:"image.png", id:"2"}]
    ]    
};
var playCanvas = document.getElementById('play-canvas-id')
var visualisationCanvas = document.getElementById('visualisation-canvas-id')

var videoCompositor = new VideoCompositor(playCanvas);

videoCompositor.playlist = playlist;
videoCompositor.play();

function render () {
    VideoCompositor.renderPlaylist(playlist, visualisationCanvas, videoCompositor.currentTime);            
    requestAnimationFrame(render);
}
requestAnimationFrame(render);

```


### VideoCompositor.calculatePlaylistDuration()
Accepts a playlist and calculates the duration of it.
```JavaScript
var playlist = {
    "tracks":[
        [{type:"video", sourceStart:0, start:0, duration:5, src:"video1.mp4", id:"1"}]
    ]    
};
var duration = VideoCompositor.calculatePlaylistDuration(playlist);
console.log("Playlist duration", duration);
```