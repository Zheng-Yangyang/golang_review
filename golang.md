本文记录一下golang学习面经 总结出来的一些常见的面试题



### 数据结构篇

```mermaid
graph LR
    %% 中心节点
    A["数据结构"] --> B["数组"]
    A --> C["切片"]
    A --> D["哈希表"]
    A --> E["字符串"]
    
    %% 定义样式（不同颜色的节点）
    classDef redNode fill:#f44336,color:#ffffff
    classDef orangeNode fill:#ff9800,color:#ffffff
    classDef greenNode fill:#4caf50,color:#ffffff
    classDef blueNode fill:#2196f3,color:#ffffff
    
    %% 给节点应用样式
    class B redNode
    class C orangeNode
    class D greenNode
    class E blueNode
```











### 语言特性篇

```mermaid
graph LR
    %% 中心节点
    A["语言特性"] --> B["函数调用"]
    A --> C["接口"]
    A --> D["反射"]

    
    %% 定义样式（不同颜色的节点）
    classDef redNode fill:#f44336,color:#ffffff
    classDef orangeNode fill:#ff9800,color:#ffffff
    classDef greenNode fill:#4caf50,color:#ffffff
    classDef blueNode fill:#2196f3,color:#ffffff
    
    %% 给节点应用样式
    class B redNode
    class C orangeNode
    class D greenNode
    class E blueNode
```



### 常用关键字篇

```mermaid
graph LR
    A["常用关键字"] --> B["for和range"]
    A --> C["select"]
    A --> D["defer"]
    A --> E["panic和recover"]
    A --> F["make和new"]
```



### 并发编程篇

```mermaid
graph LR
    A["常用关键字"] --> B["for和range"]
    A --> C["select"]
    A --> D["defer"]
    A --> E["panic和recover"]
    A --> F["make和new"]
```





### 内存管理篇

```mermaid
graph LR
    A["内存管理"] --> B["内存分配器"]
    A --> C["垃圾回收器"]
    A --> D["栈空间管理"]
```

