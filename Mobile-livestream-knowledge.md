## Live streaming:

The basic live streaming flow is:

`broadcaster -> rtmp -> media server -> cdn -> rtmp or hls -> audience`

For the simplest case, we don't need a CDN server, then the flow will be:

`broadcaster -> RTMP -> media server -> RTMP or hls -> audience`

#### RTMP and HLS:

- RTMP: Real-Time Messaging Protocol (RTMP) was initially a proprietary protocol developed by Macromedia for streaming audio, video and data over the Internet, between a Flash player and a server. Macromedia is now owned by Adobe, which has released an incomplete version of the specification of the protocol for public use.

- HLS: HTTP Live Streaming (or HLS) is an adaptive streaming communications protocol created by Apple to communicate with iOS and Apple TV devices and Macs running OSX in Snow Leopard or later. HLS can distribute both live and on-demand files and is the sole technology available for adaptively streaming to Apple devices, which is an increasingly important target segment to streaming publishers.

#### Media server:
* Adobe media server
* Red5
* Nginx RTMP module
* crtmpserver

#### Push stream:
`ffmpeg -f avfoundation -framerate 30  -i "1:0" -f flv rtmp://server-url`

#### Play stream: 
View the stream: go to this site: https://www.hlsplayer.net/rtmp-player and drop streaming url

## iOS RTMP libs:

There are several open source projects supporting RTMP, this project uses:

* LFLiveKit(https://github.com/LaiFengiOS/LFLiveKit) to push RTMP stream
* IJKPlayer(https://github.com/Bilibili/ijkplayer) to pull RTMP stream

List supported features:

* Background recording
*  Support horizontal vertical recording
*  Support Beauty Face With GPUImage
*  Support H264+AAC Hardware Encoding
*  Drop frames on bad network
*  Dynamic switching rate
*  Audio configuration
*  Video configuration
*  RTMP Transport
*  Switch camera position
*  Audio Mute
*  Support Send Buffer
*  Support WaterMark
*  Swift Support
*  Support Single Video or Audio
*  Support External input video or audio(Screen recording or Peripheral)

You can find the usage of these libs in their project pages


## WebSocket server:
This project uses socket.io to handle the client-server communication, the logic is very simple, on the server side: `create channels`