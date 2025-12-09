# mutex.h

`#include "libipc/mutex.h"`

定义进程间互斥锁类`ipc::sync::mutex`。

## 包含的类

* [`ipc::sync::mutex`](ipc::sync::mutex) - 进程间互斥锁

## 使用示例

```c++
#include "libipc/mutex.h"

ipc::sync::mutex mtx("shared_mutex");

mtx.lock();
// 临界区
mtx.unlock();
```

## 相关文档

* [`ipc::sync::mutex`](ipc::sync::mutex) - Mutex类详细文档
* [namespace ipc::sync](namespace-ipc::sync) - sync命名空间
