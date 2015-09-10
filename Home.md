# HTML5-Video-Compositor
This is an experimental video composition engine which can play edit decision lists in the browser. Content can be dynamically appended to the EDL as it's playing to create interactive and responsive content.

In video editing terms an EDL defines the points at which to cut and assemble video sources. VideoCompositor uses a simple JSON based EDL to describe how to cut and assemble HTML5 video sources, images, and WebGL contexts, it also provides a framework for performing shader based compositing operations (i.e cross-fades, green-screen).

## What this is not.

This is not a player. This is the rendering engine for a player.

These are the things which will not be implemented by the html5-video-compositor project:
* UI
* Subtitles - See the [AVP project](https://github.com/bbc/avp) for a neat implementation.
* Standard rendering components for astons or on-screen-displays - These can be implemented as custom MediaSources to be played by the compositor but are not core to the compositor.


## Starting points
* [[Quick Start Guide|Quick-Start-Guide]]
* [[VideoCompositor API|VideoCompositor-API]]
* [[Playlists|Playlists]]
* [[Effects|Effects]]
* [[Rendering Behaviour|Rendering-Behaviours]]
* [[Video Preparation Tips|Video-Preparation-Tips]]