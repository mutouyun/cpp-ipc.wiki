# namespace ipc

cpp-ipc的根命名空间，包含所有公开的类、函数和类型定义。

## 子命名空间

* [`ipc::shm`](namespace-ipc::shm) - 共享内存管理
* [`ipc::sync`](namespace-ipc::sync) - 进程间同步原语
* `ipc::mem` - 内存分配和对象管理
* `ipc::circ` - 循环数组数据结构（内部使用）
* `ipc::tls` - 线程本地存储（内部使用）

## 主要类

### IPC通讯
* [`ipc::route`](ipc::route) - 单写多读IPC路由（1-to-N）
* [`ipc::channel`](ipc::channel) - 多写多读IPC通道（N-to-N）
* [`ipc::buffer`](ipc::buffer) - 数据缓冲区
* `ipc::chan<Rp, Rc, Ts>` - 自定义策略的IPC通道模板

### 线程内同步
* [`ipc::spin_lock`](ipc::spin_lock) - 轻量级自旋锁
* [`ipc::rw_lock`](ipc::rw_lock) - 读写锁

## 类型定义

```c++
using byte_t = std::uint8_t;
using handle_t = void*;
using buff_t = buffer;

template <std::size_t N>
using uint_t = typename uint<N>::type;
```

## 全局常量

详见：[全局常量定义](全局常量定义) 和 [def.h](def.h)

```c++
enum : std::uint32_t {
    invalid_value   = max_uint32,  // 无效值/无限超时
    default_timeout = 100,          // 默认超时（毫秒）
};

enum : std::size_t {
    data_length     = 64,   // 数据包大小
    large_msg_limit = 64,   // 大消息阈值
    large_msg_cache = 32,   // 大消息缓存数
};
```

## 策略枚举

```c++
enum class relat {  // 关系多重性
    single,         // 单个
    multi           // 多个
};

enum class trans {  // 传输模式
    unicast,        // 单播
    broadcast       // 广播
};
```

## 模式常量

```c++
enum : unsigned {
    sender,      // 发送者模式
    receiver     // 接收者模式
};
```

## 使用示例

```c++
#include "libipc/ipc.h"

// 使用route进行1-to-N通讯
ipc::route producer{"my-route"};
ipc::route consumer{"my-route", ipc::receiver};

// 发送数据
producer.send("Hello!");

// 接收数据
auto buf = consumer.recv();
```

## 相关文档

* [Home](Home) - 项目主页
* [Tutorial](Tutorial) - 使用教程
* [def.h](def.h) - 基础定义
* [ipc.h](ipc.h) - 主头文件
