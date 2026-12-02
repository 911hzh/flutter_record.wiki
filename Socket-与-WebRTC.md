[项目目录](https://github.com/911hzh/flutter_record/wiki) › `flutter_socket_webrtc`

这个项目用两个 Flutter 客户端收发消息、发起视频通话。聊天消息和通话信令经过 Node.js 服务端，音视频由 WebRTC 传输。

[项目源码与说明](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/README.md) · [客户端页面索引](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/lib/pages/README.md)

## 主题目录

### [服务端与双端联调](https://github.com/911hzh/flutter_record/wiki/%E6%9C%8D%E5%8A%A1%E7%AB%AF%E4%B8%8E%E5%8F%8C%E7%AB%AF%E8%81%94%E8%B0%83)

启动 Node.js 服务端，配置两个 Flutter 客户端，完成第一条消息往返。

### [Socket 与聊天协议](https://github.com/911hzh/flutter_record/wiki/Socket-%E4%B8%8E%E8%81%8A%E5%A4%A9%E5%8D%8F%E8%AE%AE)

从 TCP、UDP 学到 WebSocket 房间、消息路由和 ACK 重试。

### [WebRTC 视频通话](https://github.com/911hzh/flutter_record/wiki/WebRTC-%E8%A7%86%E9%A2%91%E9%80%9A%E8%AF%9D)

先看到本地摄像头画面，再跟踪两端从来电到交换媒体的过程。
