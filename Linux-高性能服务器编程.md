## Linux 高性能服务器编程

### chapter 3 TCP 协议详解

#### 带外数据 Out Of Band,OOB

有些 传输层协议具有带外数据的概念，用于迅速通告对方本端发生的重要事件。Linux 环境下，内核通知应用程序带外数据到达主要有两种方法：

* 在 I/O 复用技术，select 等系统调用在接收到带外数据是将返回，并向应用程序报告 socket 上的异常事件
* 使用 SIGURG 信号

### I/O 时间

### 信号

### 定时器

定时是指在一段时间之后触发某段代码的机制。Linux 提供三种定时方法，分别时：

* socket 选项 SO_RCVTIMEO 和 SO_SNDTIMEO
* SIGALRM 信号
* IO 复用系统调用的超时函数

