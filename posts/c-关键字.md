---
title: C++关键字
date: 2026-12-25 16:50:55
tags:
---

#### inline

`inline`（内联）主要有两个作用：

- 内联优化：编译器可以将函数体直接展开到调用位置，减少函数调用开销，但 `inline` 不强制展开。
- 避免重复定义：允许在头文件（`.h`）中定义函数，并被多个 `.cpp` 文件包含，前提是各处定义一致且满足 C++ 规则。

```cpp
// 函数声明：可以出现多次
int add(int a, int b);

// 函数定义：普通外部链接函数只能定义一次
int add(int a, int b) {
    return a + b;
}

// inline 函数定义：允许出现在多个编译单元中
inline int add(int a, int b) {
    return a + b;
}
```

**在普通 C++ 头文件中，直接在类定义内部实现的成员函数，默认就是** `inline` **函数**，不需要显式添加 `inline` 关键字。

#### auto

`auto` 是 C++11 引入的关键字，用于让编译器自动推导变量的数据类型，类型在编译时确定。

```cpp
auto a = 10;    // int
auto b = 3.14;  // double
auto c = true;  // bool
```



auto 的三种常见写法：



| 写法 | 含义 | 复制原对象 | 修改原对象 |
| --- | --- | --- | --- |
| `auto x` | 值 | 是 | 否 |
| `auto& x` | 引用 | 否 | 可以 |
| `const auto& x` | 常量引用 | 否 | 不可直接修改 |