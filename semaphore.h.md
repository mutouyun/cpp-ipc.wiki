# semaphore.h

`#include "libipc/semaphore.h"`

定义进程间信号量类`ipc::sync::semaphore`。

## 包含的类

* [`ipc::sync::semaphore`](ipc::sync::semaphore) - 进程间信号量

## 使用示例

```c++
#include "libipc/semaphore.h"

ipc::sync::semaphore sem("my_sem", 5);  // 初始计数为5

sem.wait();   // P操作
// 使用资源
sem.post();   // V操作
```

## 相关文档

* [`ipc::sync::semaphore`](ipc::sync::semaphore) - Semaphore类详细文档
* [namespace ipc::sync](namespace-ipc::sync) - sync命名空间
