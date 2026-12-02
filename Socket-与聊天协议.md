[项目目录](https://github.com/911hzh/flutter_record/wiki) › [Socket 与 WebRTC](https://github.com/911hzh/flutter_record/wiki/Socket-%E4%B8%8E-WebRTC)

## TCP 与 UDP

从客户端的学习页开始，对照 TCP 和 UDP 各自的收发示例及对应后端入口。

[TCP 与 UDP 入门](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/lib/pages/tcpUdp/blogs/01_TCP_%E5%92%8C_UDP_%E5%88%B0%E5%BA%95%E6%98%AF%E4%BB%80%E4%B9%88_%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%80%E4%B8%AA%E6%B1%82%E7%A8%B3%E4%B8%80%E4%B8%AA%E6%B1%82%E5%BF%AB.md) · [前后端对应关系](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/SocketFeatureREADME.md#%E5%89%8D%E5%90%8E%E7%AB%AF%E5%AF%B9%E5%BA%94%E5%85%B3%E7%B3%BB)

## WebSocket 聊天

查看连接建立时如何认证，再跟踪一条 /chat 消息如何在同一房间的成员之间传递。

[聊天协议与消息格式](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/SocketFeatureREADME.md#%E5%BD%93%E5%89%8D%E8%81%8A%E5%A4%A9%E5%8D%8F%E8%AE%AE%E5%AE%9A%E4%B9%89) · [客户端页面职责](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/lib/pages/README.md#socket)

## ACK 与重试

先看客户端为什么要记录消息回执，再在服务端分别模拟 ACK 延迟和丢失，观察发送状态怎样变化。

[应用层 ACK 设计](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_client/lib/pages/socket/blogs/01_%E4%B8%BA%E4%BB%80%E4%B9%88_WebSocket_%E9%A1%B9%E7%9B%AE%E9%87%8C%E8%BF%98%E8%A6%81%E8%87%AA%E5%B7%B1%E5%81%9A_ACK_%E5%BA%94%E7%94%A8%E5%B1%82%E5%8F%AF%E9%9D%A0%E6%B6%88%E6%81%AF%E7%9A%84%E8%AE%BE%E8%AE%A1%E6%80%9D%E8%B7%AF.md) · [ACK 延迟与丢失实验](https://github.com/911hzh/flutter_record/blob/develop/flutter_socket_webrtc/flutter_socket_webrtc_server/ACKMockREADME.md)
