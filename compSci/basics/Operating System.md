# 一、网络协议栈
下面以Linux为例说明网络协议栈的工作原理。

网络协议栈就是Linux内核中负责网络通信的一组**软件模块**。它将应用程序产生的数据转换成网络可以传输的数据包，也将网卡收到的数据包转换成应用程序可以读取的数据。  

## 1.1 流量是如何出入的

**主要组件:** 

| 组件        | 主要职责               |
| --------- | ------------------ |
| Socket    | 提供应用程序访问网络的接口      |
| TCP/UDP   | 处理端口、连接、传输及数据交付    |
| IP        | 寻址、路由和数据包转发        |
| Netfilter | 实现防火墙、NAT 等网络包过滤功能 |
| qdisc     | 管理网卡发送前的数据包排队和调度   |
| 网卡驱动      | 管理网卡硬件、发送和接收数据     |
| NAPI      | 协调高效的网卡接收处理        |


应用程序   --(socket api)--> 传输层  ----> 网络层  ----> 数据链路层  ----> 网卡驱动与硬件  

received packets are passed by the network device driver to the network layer, which is IPv4 or IPv6. If the packets are for local delivery, they will be delivered to the transport layer (L4) for handling by listening sockets. The most common transport protocols are UDP and TCP.  

**The netlink protocol**   
The netlink protocol is a socket-based Inter Process Communication (IPC) mechanism, based on RFC 3549, “Linux Netlink as an IP Services Protocol.” It provides a bidirectional communication channel between userspace and the kernel or among some parts of the kernel itself.  