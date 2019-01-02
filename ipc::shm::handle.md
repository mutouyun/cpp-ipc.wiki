共享内存对象，自动管理共享内存的生存周期，并提供基本操作的封装。
```c++
class handle {
public:
    handle();
    handle(char const * name, std::size_t size);
    handle(handle&& rhs);

    ~handle();

    void swap(handle& rhs);
    handle& operator=(handle rhs);

    bool         valid() const;
    std::size_t  size () const;
    char const * name () const;

    bool acquire(char const * name, std::size_t size);
    void release();

    void* get() const;

private:
    class handle_;
    handle_* p_;
};
```

 | 成员 | |
 | ------ | ------ |
 | `handle` | 构造函数 |
 | `~handle` | 析构函数 |
 | `swap` | 交换两个`handle`的内容 |
 | `operator=` | 赋值操作 |
 | `valid` | `handle`有效性判断 |
 | `size` | 获取`handle`引用的共享内存的大小 |
 | `name` | 获取`handle`引用的共享内存的名称 |
 | `acquire` | 申请一块共享内存 |
 | `release` | 释放申请的共享内存 |
 | `get` | 获取`handle`引用的共享内存指针 |