[项目目录](https://github.com/911hzh/flutter_record/wiki) › [Socket 与 WebRTC](https://github.com/911hzh/flutter_record/wiki/Socket-%E4%B8%8E-WebRTC)

## 本地视频预览

先初始化 RTCVideoRenderer，再将摄像头采集到的媒体流绑定到 RTCVideoView。单端即可验证采集与渲染。

[本地预览入门](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/lib/pages/ChatVideoPage/blogs/01_flutter_webrtc_%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8.md) · [预览页与通话页](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/lib/pages/ChatVideoPage/README.md)

## 从来电到双端通话

跟随一次邀请、接听、Offer / Answer 和 ICE 候选交换，区分 WebSocket 上的信令与 WebRTC 上传输的音视频。

[RTC 视频通话信令流程](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/SocketFeatureREADME.md#rtc-%E8%A7%86%E9%A2%91%E9%80%9A%E8%AF%9D%E4%BF%A1%E4%BB%A4%E6%B5%81%E7%A8%8B) · [WebSocket 与 WebRTC 的分工](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/lib/pages/ChatVideoPage/blogs/02_WebSocket_%E4%B8%8E_WebRTC_%E5%AE%9E%E6%88%98%E8%A7%A3%E6%9E%90_%E4%B8%BA%E4%BB%80%E4%B9%88%E8%A7%86%E9%A2%91%E9%80%9A%E8%AF%9D%E4%B8%8D%E7%9B%B4%E6%8E%A5%E7%94%A8_WebSocket_%E4%BC%A0%E5%9B%BE%E7%89%87.md)

## iOS 视频渲染

沿着摄像头采集、Texture 和屏幕显示的顺序阅读 iOS 端的渲染链路。

[iOS Texture 与视频渲染](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/lib/pages/ChatVideoPage/blogs/03_Flutter_WebRTC_iOS_%E5%8E%9F%E7%90%86%E8%A7%A3%E6%9E%90_Texture_%E7%BA%B9%E7%90%86_%E8%A7%86%E9%A2%91%E9%87%87%E9%9B%86_%E4%B8%8E_%E6%B8%B2%E6%9F%93%E9%93%BE%E8%B7%AF.md)
