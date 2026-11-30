---
title: Hello Python
date: 2026-09-24 16:36:51
Tags:python
---

[python 100 days](https://github.com/jackfrued/Python-100-Days/tree/master), [cpython](https://zpoint.github.io/CPython-Internals/)

### Python的运行效率

1.解释执行与编译执行的区别

C++ 和 Python 的代码执行过程不同。

<img src="https://gitee.com/wenswuu/pictures/raw/master/image-20261130193738418.webp" alt="image-20261130193738418" style="zoom:67%;" />

C++ 在运行之前，编译器就已经将源代码转换成 CPU 可以直接执行的机器指令，并进行了大量优化。Python 通常先将源代码编译成字节码，再由 Python 虚拟机执行这些字节码。CPU 实际执行的是解释器的机器指令。因此，Python 多了一层运行时解释和调度开销。

2.动态类型带来的额外开销

例如 C++：

```c++
int a = 10;
int b = 20;
int c = a + b;
```

编译器提前知道 `a` 和 `b` 都是整数，可以直接生成对应的整数加法指令。

而 Python：

```python
a = 10b = 20c = a + b
```

Python 在运行时一般需要进行：

1. 获取 `a` 和 `b` 对应的对象。
2. 判断两个对象的类型。
3. 确定应该使用哪一种加法操作。
4. 执行加法。
5. 获取或创建结果对象。
6. 管理对象的引用关系。

因为 Python 中的变量类型可以随时改变：

```python
a = 10a = 3.14a = "hello"
```

这种灵活性是以运行时开销为代价的。现代 CPython 会针对常见类型进行特化优化，但仍然存在不少额外开销。

3.Python 的对象机制与内存开销

在 C++ 中，一个普通的 `int` 通常只需要 4 字节内存。而在典型的 64 位 CPython 中，一个小整数对象通常需要 28 字节。这是因为 Python 的整数不仅需要存储数值，还需要保存对象类型、引用计数等信息。这会导致 Python 在进行大量数值运算时，具有更大的内存占用、更低的 CPU 缓存利用率，以及更多的间接内存访问。

4.编译器优化能力的区别

C++ 编译器可以在编译阶段进行大量优化，例如：

- 函数内联：减少函数调用开销。
- 循环展开：减少循环控制开销。
- SIMD 向量化：一条指令同时处理多个数据。
- 常量折叠：提前计算能够确定的表达式。
- 寄存器分配：尽量将变量放在 CPU 寄存器中。
- 死代码消除：删除没有实际作用的代码。

例如：

```shell
g++ main.cpp -O3
```

开启优化后，编译器甚至可能改变代码底层的执行方式。Python 由于动态类型和动态语言特性，传统 CPython 很难提前进行同等程度的优化。

5.GIL 限制多线程并行

传统 CPython 中存在 GIL（Global Interpreter Lock，全局解释器锁）。在同一个解释器中，即使创建了多个线程，通常也只有一个线程能够执行 Python 字节码。

不过，GIL 并不是 Python 单线程执行慢的原因，而是限制了纯 Python 多线程计算的扩展能力。Python 也可以通过多进程、释放 GIL 的 C/C++ 扩展以及新版 CPython 的自由线程构建实现真正的多核并行。

### Basics

1.标识符,关键字.

2.import, from...import.

3.运算符

|            运算符             |         描述         |
| :---------------------------: | :------------------: |
|           [] 、 [:]           |      索引、切片      |
|               ~               |   按位取反（-x-1）   |
|   **  、 * 、 / 、 % 、 //    | 幂、乘、除、模、整除 |
|           >> 、 <<            |      右移、左移      |
|         is 、 is not          |      身份运算符      |
|         in 、 not in          |      成员运算符      |
|       not 、 or 、 and        |      逻辑运算符      |
| **= 、 &= 、 ^= 、 >>= 、 <<= |      赋值运算符      |

其中，切片 [:] 的取值是左闭右开；

```python
b=[0,1,2,3,4,5,6]
print(b[2:5])
# 输出[2, 3, 4]
```

4.结构

- 分支结构

  - if-else

  - match-case

    ```python
    status = 100
    match status:
        case 90:
           print("太轻了")
        case 100:
            print("刚好")
    ```

    

- 循环结构
  - for in循环
  - while循环
  - break-continue

### 标准数据类型

> 变量是数据的载体，简单的说就是一块用来保存数据的内存空间。

1.number(int, float,bool,complex),str（不可变类型，不能直接修改某一个字符）,bool.

Python3中只有一种整数类型int，表示为长整型。

2.list：由一系元素按特定顺序构成的数据序列。

操作列表：list.remove(), list.pop(), list.clear(), list.index("element",1), list.count("element"), list.sort(), list.reverse().

索引，切片运算，元素遍历，嵌套列表。

3.tuple：多个元素按照一定顺序构成的序列。tuple和list最核心的区别就是：元组的元素不能修改。

4.set：是一种无序、可变的数据类型，用于存储唯一的元素。集合中的元素不会重复，并且可以进行交集、并集、差集等常见的集合操作。

5.dict：字典是一种映射类型，用 {} 标识，它是一个键(key) : 值(value)的集合。

```python
item_list = [1, 2, 3, 4, 5]   # list[]
item_tuple=(1,2,3,4,5) # tuple()
item_set = {1, 2, 3, 4, 5}  # set{}
item_str = "1,2,3,4,5" #str""
```

|     list     |    tuple     |      set       |   str    |
| :----------: | :----------: | :------------: | :------: |
|     有序     |     有序     |      无序      |   有序   |
| 允许重复元素 |              | 不允许重复元素 |   允许   |
| 支持索引访问 | 支持索引访问 | 不支持索引访问 | 支持索引 |

6.bytes
