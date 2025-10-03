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







#### slice

slice底层由三个部分组成，cap，len，ptr 其中cap表示当前slice的底层可以装载的容量，len表示当前已经装载了的东西，ptr表示当前第一个元素的位置。

slice的扩容规则，如果<1024个元素个数每次都是加倍扩容，>1024是1.25倍扩容

多个slice指向的都是同一个地方，如果某个slice扩容了，其会指向新的数组部分

slice每次扩容推荐用copy深拷贝

区分一下空slice和nil slice，空slice指的是make了还没有放元素，nil slice指的是一个只定义了的slice var s []int 没有去new 内存 nil slice和nil对比是true 空slice和nil对比是false



#### map和sync.map

map就是正常的哈希表，底层由key和value组成

sync.map底层由两个表组成，readmap处理读操作，dirtymap处理写操作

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



#### 接口

空接口指的是eface，也就是interface{} 在golang 1.18之后也可以用any来代替，eface有两个部分，分别是eface.type和eface.data 由这两个内容一起才可以确认一个空接口

非空接口为iface，iface底层有一个itab 表示接口表和指针，表示指向的数据，其中itab的 fun字段 是连接接口和实现的关键

Go 语言接口的简洁语法背后，是一套精巧的运行时机制。理解其底层实现，能让你更清晰地把握代码的行为。下面我们深入看看接口的两种核心底层表示：`eface`和 `iface`。

| 特性维度     | **空接口 (`eface`)**                 | **非空接口 (`iface`)**                       |
| ------------ | ------------------------------------ | -------------------------------------------- |
| **代表类型** | `interface{}`, `any`                 | 任何定义了方法的接口，如 `io.Reader`         |
| **底层结构** | `_type`+ `data`                      | `tab`(指向 `itab`) + `data`                  |
| **核心用途** | 存储任意类型的值，提供极致灵活性     | 实现方法调用和多态，定义行为契约             |
| **方法支持** | 无方法（空）                         | 通过 `itab`的方法表 (`fun`) 动态派发方法     |
| **类型断言** | 需借助 `_type`信息进行类型判断或断言 | 借助 `itab`中的 `hash`字段等进行快速类型判断 |

💾 空接口：`eface`

空接口 `interface{}`（Go 1.18 后内置别名 `any`）可以容纳任何值，其底层是 `eface`结构：

```go
type eface struct {
    _type *_type     // 指向值的类型元信息 
    data  unsafe.Pointer // 指向实际数据的指针 
}
```

- **`_type`**：这是类型的“身份证”，包含了类型的所有元信息，如类型名称、大小、对齐方式、哈希值等。Go 运行时依赖这些信息来管理值（比如进行垃圾回收）和类型判断 。
- **`data`**：这是一个指向实际数据的指针。无论你赋值给空接口的是值类型还是指针类型，`data`指向的都是该值在内存中的位置。如果是值类型，接口持有的是该值的副本；如果是指针类型，则持有指针的副本 。

🔄 非空接口：`iface**

当你定义的接口包含方法时（例如 `type Speaker interface { Speak() string }`），底层使用 `iface`结构：

```go
type iface struct {
    tab  *itab          // 接口表，核心枢纽 
    data unsafe.Pointer  // 指向实际数据的指针（与 eface.data 作用相同）
}
```

`iface`的关键在于 `itab`（接口表），它连接了接口和具体类型：

```go
type itab struct {
    inter *interfacetype  // 接口本身的类型信息（包含接口的方法集）
    _type *_type         // 赋值给接口的具体值的类型信息（与 eface._type 相同）
    hash  uint32         // 从 _type.hash 复制而来，用于快速类型断言 
    fun   [1]uintptr     // **方法函数指针数组的起始位置** 
}
```

`itab`的 `fun`字段是**动态方法派发**的核心。它保存了具体类型实现接口方法的函数地址。当调用 `var s Speaker; s.Speak()`时，Go 运行时通过 `s.tab.fun`找到正确的 `Speak`方法地址并执行 。

⚙️ 接口如何工作

1. **接口赋值** 当你将具体类型实例赋给接口变量时（如 `var s Speaker = Person{}`），Go 会确保该类型实现了接口的所有方法。然后，无论是 `eface`还是 `iface`，都会设置 `data`字段指向实际数据。对于 `iface`，还会初始化 `tab`字段，填充 `fun`方法表 。
2. **方法调用：动态派发** 通过接口调用方法时，Go 通过 `itab.fun`中的函数指针找到具体类型的方法实现。这个过程在运行时决定，是实现多态的关键 。
3. **类型断言** 类型断言（如 `v, ok := i.(T)`）依赖接口底层的类型信息。对于 `eface`，直接比较 `_type`；对于 `iface`，会利用 `itab._type`或 `hash`字段进行快速比较 。

💡 理解接口的实用意义

- **`nil`接口的判断**：一个接口变量是否为 `nil`，取决于其底层结构是否被初始化。一个接口变量可能 `data`为 `nil`（存储了 nil 指针），但只要其类型信息（`_type`或 `tab`）存在，它本身就不等于 `nil`。判断接口是否“有效”应同时检查值和类型 。
- **性能考量**：接口方法调用比直接调用有轻微开销，主要源于间接寻址（通过函数指针）和可能的缓存不命中。但在绝大多数应用中，这种开销可忽略不计。其带来的设计灵活性收益巨大 。
- **小接口优势**：遵循“小接口”原则（如 `io.Reader`只一个 `Read`方法）。小接口更易实现和组合，减少复杂依赖，利于测试和维护。

**⚠️ 注意一个易错点：`nil`接口不等于 `nil`值**

这是一个关键区别：

```go
var p *Person = nil // p 是一个 nil 指针
var s Speaker = p   // 此时 s 并不是 nil 接口
fmt.Println(s == nil) // false
```

因为 `s`的类型信息 (`itab`) 是 `*Person`，只是 `data`指向 `nil`。所以 `s`本身不为 `nil`。

希望这份关于 Go 接口底层的解析，能帮助你更好地理解和使用接口。如果你对接口的某个特定应用场景或细节还有疑问，我们可以继续探讨。

#### 反射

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
    A["并发编程"] --> B["上下文"]
    A --> C["同步原语和锁"]
    A --> D["计时器"]
    A --> E["Channel"]
    A --> F["调度器"]
    A --> G["网络轮询器"]
    A --> H["系统监控"]
```



#### context

你的理解基本正确，但有一个关键点需要澄清和细化。Context 的核心功能确实是**传递信息**和**传播控制信号**，但其作用范围和在 RPC 中的实现方式需要准确理解。

下面这个表格可以清晰地对比这两大功能：

| 功能维度     | 跨协程（Goroutine）传递数据                                  | 跨进程（如 RPC 服务）传递数据与控制信号                      |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **核心机制** | 在单个进程内，通过创建 Context 树，在 Goroutine 之间直接传递键值对和取消信号。 | Context **本身无法直接传输**。其包含的**元数据（如超时、追踪ID）和取消信号**被序列化后，通过 RPC 协议的头部（如 HTTP2 Headers）进行传递。 |
| **实现方式** | 使用 `context.WithValue`存储数据，使用 `WithCancel`/`WithTimeout`等产生取消信号，通过 `ctx.Done()`通道监听。 | 发送方从 Context 提取数据放入请求元数据（如 gRPC 的 metadata），接收方从元数据中解析并基于 `context.Background()`重建新的 Context。 |
| **传递内容** | 请求范围的元数据（如 TraceID、用户令牌）和取消信号。         | 主要是超时截止时间、追踪ID、认证信息等元数据。跨进程的取消也是通过传播超时或接收取消信号来实现。 |
| **本质**     | **直接的上下文继承与管理**。                                 | **间接的上下文“传播”与“重建”**。                             |

💡 核心功能：取消信号与超时控制

除了数据传递，Context 一个更核心且基础的功能是**取消信号和超时控制**。这就像是给一系列关联操作（例如，一个 HTTP 请求所触发的所有数据库查询、RPC 调用等）设置了一个统一的“紧急停止”和“倒计时器”。

- **作用**：当父操作（如用户请求）被取消或超时，这个信号会透明地传播给所有由它衍生的子操作。这能有效避免资源浪费，防止协程泄漏，并提升系统的整体健壮性。
- **使用方式**：通过 `context.WithCancel`, `context.WithTimeout`, `context.WithDeadline`来创建可取消或带超时的 Context，并在需要监听终止信号的地方检查 `ctx.Done()`通道。

⚠️ 使用建议与最佳实践

为了更安全有效地使用 Context，这里有一些关键建议：

- **数据传递要谨慎**：`context.WithValue`应仅用于传递和请求链相关的**元数据**（如跟踪ID、用户认证令牌），而非函数的核心业务参数。关键参数应显式传递。
- **Context 是不可变的**：每次调用 `With`系列函数都会基于父 Context 创建一个新的子 Context，不会修改原对象。
- **取消函数务必调用**：只要调用了 `WithCancel`、`WithTimeout`或 `WithDeadline`，就应使用 `defer cancel()`来确保资源被正确释放，避免潜在的内存泄漏。

总结来说，你的理解方向是对的。Context 确实通过类似“哈希表”的机制在**协程间**传递数据，并通过标准化流程在**进程间（如RPC）** 传播控制信息和元数据。但请务必记住，其最根本的价值在于提供了一套强大而统一的**取消和超时控制机制**，这是编写健壮、高效 Go 并发程序的基石。

希望这些解释能帮助你更清晰地理解 Go 的 Context。如果你对某个具体的使用场景有更深入的疑问，我们可以继续探讨。

### 内存管理篇

```mermaid
graph LR
    A["内存管理"] --> B["内存分配器"]
    A --> C["垃圾回收器"]
    A --> D["栈空间管理"]
```





### 代码实战篇