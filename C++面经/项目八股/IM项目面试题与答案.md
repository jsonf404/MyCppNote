# 即时通讯项目 C++ 技术面试题与答案

> 项目技术栈：Qt5 / Boost.Asio / gRPC / Redis / MySQL / Node.js / 分布式架构

---

## 一、网络编程与 Boost.Asio

### Q1：你的 ChatServer 采用 Asio 实现异步 TCP，请介绍 Asio 的 Proactor 模式与 Reactor 模式的区别？

**答：**

| 对比项 | Reactor | Proactor |
|--------|---------|----------|
| 触发时机 | I/O **就绪**时通知（可以读/写了） | I/O **完成**时通知（已经读/写完了） |
| 数据搬运 | 由用户线程完成实际 I/O | 由内核/OS 完成实际 I/O |
| 代表实现 | Linux epoll / select | Windows IOCP / Asio（模拟） |
| Asio 的做法 | 在 Linux 上用 epoll 模拟 Proactor，将回调封装成"完成事件" | 在 Windows 上原生使用 IOCP |

Boost.Asio 对外统一暴露 Proactor 接口（`async_read` / `async_write` + 完成回调），屏蔽了平台差异，开发者无需关心底层是 epoll 还是 IOCP。

---

### Q2：你封装了 IoContext 池来提升并发性能，请说明其原理与设计？

**答：** 

单个 `io_context` 在多线程下存在锁竞争，连接数量大时吞吐下降。IoContext 池的核心思路是：

1. **创建 N 个 `io_context`**（N 通常等于 CPU 核心数）。
2. **每个 `io_context` 绑定一个独立线程**，各自运行 `run()`，互不干扰。
3. **新连接以轮询方式分配**到某个 `io_context`，该连接后续所有异步操作都在同一个 `io_context` 线程中串行执行，避免连接内的竞态。
4. 用 `io_context::work`（或 `executor_work_guard`）防止 `io_context` 在无任务时退出。
5.  利用asio 的多线程模式，根据cpu核数封装iocontext连接池，每个连接池跑在独立线程，采用异步`async_read`和`assync_write`方式读写，通过消息回调完成数据收发。整个项目采用的网络模式是Proactor模式，每个连接通过Session类管理，通过智能指针管理Session,保证回调之前Session可用，底层绑定用户id和session关联，回调函数可根据session反向查找用户进行消息推送。客户端和服务器通信采用json, 通过tlv方式(消息头(`消息id+消息长度`)+消息内容)封装消息包防止粘包。通过心跳机制检测连接可用性。

```cpp
// 伪代码示意
class IoContextPool {
    std::vector<io_context> ctxs_;
    std::atomic<size_t> idx_{0};
public:
    io_context& get() {
        return ctxs_[idx_++ % ctxs_.size()];
    }
};
```

这样每条连接的回调始终在同一线程中调度，既消除了跨线程竞争，又充分利用多核。

---

### Q3：TCP 长连接如何处理粘包/拆包问题？你的项目是怎么做的？

**答：**

TCP 是字节流协议，没有消息边界，需要应用层自行界定。常见方案：

- **TLV（Type-Length-Value）/ 消息ID+消息头+消息体**：最通用。

本项目采用**消息ID + 消息头 + 消息体**方式：
- 消息头固定长度（如 4 字节表示消息类型，4 字节表示消息体长度）。
- 先 `async_read` 固定字节数读取头部，解析出 `body_len`，再 `async_read(body_len)` 读取正文。
- 通过 `asio::async_read`（而非 `async_read_some`）保证精确读取指定字节数，从根本上避免粘包。

---

### Q4：项目支持断线重连，客户端侧是如何实现的？服务端如何感知客户端断线？

**答：**

**客户端断线重连：**
1. 在 TCP 连接的错误回调中捕获断开事件（`error_code` 非零）。
2. 使用指数退避策略（如 1s、2s、4s、最大 30s）触发重连定时器。
3. 重连成功后重新登录，服务端重新建立会话映射。

**服务端感知断线：**
- **被动感知**：`async_read` 回调中若 `error_code == connection_reset / eof`，则判定断线，清理该连接的会话信息。
- **主动感知（心跳）**：客户端定期发送心跳包（如每 30s 一次），服务端维护最后心跳时间戳，定时器扫描超时连接并主动关闭，防止"僵尸连接"占用资源。

---

### Q5：单服务器支持 8000 连接，你是如何测试和优化达到这一结果的？有没有遇到瓶颈？

- 编写压测客户端，使用多线程/协程批量建立 TCP 连接，模拟并发收发消息。
- 用 `top`、`netstat -an | grep ESTABLISHED | wc -l` 监控连接数和 CPU/内存。
- 压力测试，看服务器性能，客户端初始多个线程定时间隔连接，单服务节点连接上限2w以上稳定连接，并未出现掉线情况

  测试稳定性，单服务节点连接数1W情况下，收发稳定未出现丢包和断线，并且延迟稳定在10ms

  保证10ms延迟情况下，增加连接数，测下连接数上限，这个看机器性能，8000~2W连接不等。

**常见瓶颈与优化：**

1. **文件描述符限制**：`ulimit -n` 默认 1024，需调整到 65535+，同时修改 `/etc/security/limits.conf`。
2. **端口/连接队列**：调整 `net.core.somaxconn` 和 `net.ipv4.tcp_backlog`。
3. **内存消耗**：每条连接的读写 Buffer 预分配大小影响总内存，采用按需分配 + 对象池复用减少 malloc 开销。
4. **线程数**：IoContext 池线程数与核心数匹配，过多线程反而增加切换开销。
5. **心跳风暴**：大量连接同时心跳时会产生集中处理压力，通过随机抖动（jitter）分散心跳时间。

---

## 二、分布式架构设计

### Q6：你的系统分为 GateServer、ChatServer、StatusServer、VerifyServer，为什么这样拆分？

**答：**

按**职责单一原则**和**扩展性**拆分：

| 服务 | 职责 | 可独立扩展的理由 |
|------|------|----------------|
| GateServer | 对外 HTTP，用户登录/注册入口，隐藏内部拓扑 | 是流量入口，可水平扩容 |
| StatusServer | 维护在线用户状态，负载均衡分配 ChatServer | 状态查询是热点，单独缓存更高效 |
| ChatServer | 维持 TCP 长连接，消息路由转发 | 连接数是瓶颈，可水平扩容 |
| VerifyServer | 验证码生成与校验（邮件/短信） | 依赖第三方服务，隔离故障域 |

这种拆分使各服务可以**独立部署、独立扩容、独立更新**，同时故障隔离，某一服务异常不会拖垮整体。

---

### Q7：登录时 GateServer 如何通过 StatusServer 实现负载均衡？具体算法是什么？

**答：**

流程如下：
1. 用户登录请求到达 GateServer（HTTP）。
2. GateServer 通过 gRPC 调用 StatusServer 的 `GetChatServer` 接口。
3. StatusServer 根据负载均衡策略返回最优 ChatServer 的 IP:Port 和 token。
4. GateServer 将结果返回给客户端。
5. 客户端拿到地址和 token 后直接与 ChatServer 建立 TCP 连接，并用 token 完成鉴权。

**负载均衡策略**（常见实现）：

- **最少连接数**：StatusServer 维护每个 ChatServer 当前连接数，分配给连接数最少的实例——本项目更可能采用此策略，因为连接数是 ChatServer 的核心资源指标。

```
GateServer 验证登录成功
    → 让 StatusServer 生成 token，存入 Redis（key=token, value=uid，设置过期时间）
    → token 回传给客户端
    → 客户端连接 ChatServer 时携带 token
    → ChatServer 去 Redis 验证 token 是否存在、对应哪个 uid
    → 验证通过后建立 TCP 长连接，删除或标记该 token 已使用
```

---

### Q8：各服务间通过 gRPC 通信，为什么选择 gRPC 而不是 REST HTTP？

**答：**

| 对比项 | gRPC | REST HTTP |
|--------|------|-----------|
| 协议 | HTTP/2 + Protobuf（二进制） | HTTP/1.1 + JSON（文本） |
| 性能 | 序列化体积更小，速度更快 | 文本解析开销较大 |
| 接口定义 | `.proto` 文件强类型，自动生成代码 | OpenAPI/手工维护 |
| 双向流 | 原生支持 | 需要 WebSocket 额外实现 |
| 服务间调用 | 非常适合，延迟低 | 更适合对外开放 API |

服务内部调用对延迟敏感，且调用频率高（如消息转发时大量状态查询），gRPC 的性能优势明显。同时 Protobuf 的强类型契约减少了接口联调的沟通成本。

---

### Q9：你封装了 gRPC 连接池，为什么需要连接池？gRPC 本身不是已经支持多路复用了吗？

**答：**

这是一个很好的问题。gRPC 基于 HTTP/2，单条 TCP 连接上支持多个 Stream 并发（多路复用），理论上一个 `Channel` 就可以支撑大量并发 RPC。

**但仍需连接池的原因：**
1. **单 Channel 的并发上限**：HTTP/2 的 `SETTINGS_MAX_CONCURRENT_STREAMS` 默认 100，高并发下单 Channel 会成为瓶颈。
2. **负载均衡粒度**：多个 Channel 可以连接到不同的后端实例，结合客户端负载均衡。
3. **连接故障隔离**：单个 Channel 断开时，池中其他 Channel 仍可用，提升可用性。
4. **gRPC Channel 创建开销**：建立 Channel 涉及 TLS 握手等，预建连接可降低首次调用延迟。

连接池的核心逻辑：维护一个 `Channel` 队列，获取时取出，用完归还，池满时等待或新建（有上限）。

---

## 三、存储层：MySQL 与 Redis

### Q10：你封装了 MySQL 连接池，请介绍其设计，以及为什么不直接用连接？

**答：**

**为什么需要连接池：**
- MySQL 每次建立连接涉及 TCP 握手 + 认证，耗时约 1-10ms。
- 高并发下频繁建立/销毁连接会耗尽数据库连接数（默认 151）。
- ​	首先多个线程使用同一个mysql连接是不安全的，所以要为每个线程分配独立连接，而连接数不能随着线程数无线增加，所以考虑连接池，每个线程想要操作mysql的时候从连接池取出连接进行数据访问。

  Mysql连接池封装包括Mgr管理层和Dao数据访问层，Mgr管理层是单例模式，Dao层包含了一个连接池，采用生产者消费者模式管理可用连接，并且通过心跳定时访问mysql保活连接。

**连接池设计：**
```
初始化：预建 min_size 个连接，放入空闲队列
获取连接：
  1. 从空闲队列取（有锁），若为空且总数 < max_size，新建
  2. 若总数 == max_size，条件变量等待，超时返回错误
归还连接：
  1. 若连接健康（ping 通），放回空闲队列，通知等待线程
  2. 若连接已断开，销毁并新建一个补充到池中
心跳检测：定时器定期对空闲连接执行 keep-alive 查询，防止 MySQL 的 wait_timeout 关闭连接
```

**线程安全：** 用 `std::mutex` + `std::condition_variable` 保护队列。

---

### Q11：Redis 在你的项目中具体缓存了哪些数据？缓存一致性是怎么保证的？

redis-plus-plus，连接本地的redis库之后就可以set、hash、lpush什么的

**缓存内容（推测+设计）：** 

- **用户会话 token**：登录后生成 token 存入 Redis（设过期时间），ChatServer 验证 token 时直接查 Redis，避免每次查 MySQL。
- **用户在线状态**：`user_id -> chatserver_addr`，StatusServer 维护，查询 O(1)。用户名等基本信息
- **验证码**：短信/邮件验证码存入 Redis，设 5 分钟过期，校验后立即删除（防重放）。
- **好友列表缓存**：减少频繁的 MySQL 联表查询。

**缓存一致性策略：**
- 采用 **Cache-Aside（旁路缓存）** 模式：读时先查 Redis，未命中再查 MySQL 并回填；写时先更新 MySQL，再删除（而非更新）Redis 缓存。
- 删除而非更新缓存，避免并发更新导致的脏数据（"删除后下次读自动回填"）。
- 对强一致性要求的数据（如账号余额类），直接走 MySQL，不过 Redis。

---

### Q12：Redis 连接池与 MySQL 连接池在设计上有何不同？

**核心对比**

|          | Redis                     | MySQL                   |
| -------- | ------------------------- | ----------------------- |
| 存储位置 | 内存                      | 磁盘                    |
| 读写速度 | 微秒级                    | 毫秒级                  |
| 数据结构 | String/Hash/List/Set/ZSet | 表、行、列              |
| 查询能力 | 按key查，不支持复杂查询   | SQL，支持JOIN/聚合/索引 |
| 数据量   | 受内存限制，几十GB        | 受磁盘限制，TB级        |
| 持久化   | 可选，重启可能丢数据      | 强持久化，不丢数据      |
| 事务     | 简单，不支持回滚          | 完整ACID事务            |

两者核心逻辑相似（队列 + 条件变量），差异在于健康检测命令（MySQL 用 `SELECT 1`，Redis 用 `PING`）和连接参数。



### 3.4 消息发送流程

**消息分发流程**

**双人聊天**

```
客户端A 发消息
    → ChatServer1 收到
    → 查 StatusServer：B 在哪台 ChatServer？
    → B 在 ChatServer2
    → ChatServer1 gRPC → ChatServer2
    → ChatServer2 推送给 客户端B
```

如果 B 不在线：

```
ChatServer1 → 消息存入数据库（离线消息表）
B 上线后 → 拉取离线消息 → 标记已读
```

**群聊**

```
客户端A 发消息到群
    → ChatServer 收到
    → 查群成员列表（数据库/缓存）
    → 遍历每个成员，找到各自在哪台 ChatServer
    → 分别推送
    → 不在线的存离线消息
```

群聊成员多的时候这个遍历很重，大厂会引入**消息队列（Kafka/RabbitMQ）**解耦：

```
ChatServer → 发布消息到 MQ
    → 各 ChatServer 订阅 → 推送给自己负责的在线用户
    → 离线存储服务订阅 → 写数据库
```

------

**聊天记录存在哪里**

**云端存储**

```
MySQL / PostgreSQL   存结构化消息记录
    ├── message_id
    ├── sender_id
    ├── receiver_id / group_id
    ├── content
    ├── msg_type（文字/图片/文件）
    └── created_at

Redis               存最近几百条热数据，加速拉取
MongoDB             存图片、文件等非结构化内容的元信息
对象存储(OSS/S3)     存图片、语音、视频文件本体
```

**本地存储**

客户端本地也会有一份 SQLite 数据库：

```
本地 SQLite
    ├── 最近会话列表
    ├── 已拉取的历史消息（避免重复请求云端）
    └── 草稿、未发送消息
```

------

**本地和云端的关系**

| 场景           | 走哪里                   |
| -------------- | ------------------------ |
| 打开最近聊天   | 先读本地 SQLite，秒开    |
| 拉取更早历史   | 请求云端数据库           |
| 换设备登录     | 全部从云端拉取           |
| 发送失败的消息 | 存本地，重试后同步云端   |
| 图片/视频      | 云端存 OSS，本地缓存文件 |

------

**消息可靠性怎么保证**

这是聊天系统最容易忽略的问题：

```
A 发消息 → 网络抖动 → ChatServer 没收到？
ChatServer 转发 → B 那边没收到？
```

通常用 **ACK 确认机制**：

```cpp
// 每条消息带一个序列号
struct Message {
    uint64_t seq_id;      // 客户端生成，单调递增
    uint64_t msg_id;      // 服务端生成，全局唯一
    string   content;
};

// 发送方：发出后等 ACK，超时重发
// 接收方：收到后回 ACK，重复消息用 msg_id 去重
// 服务端：先写数据库再推送，保证不丢
```

---

## 四、Qt 客户端

### Q13：气泡聊天框组件是如何用 QPainter 封装实现的？

**答：**

气泡聊天框是一个自定义 Widget，继承 `QWidget` 并重写 `paintEvent`：

1. **布局**：用 `QListWidget` 作为消息列表容器，每个 `QListWidgetItem` 对应一个气泡 Widget（通过 `setItemWidget` 挂载）。
2. **绘制气泡**：在 `paintEvent` 中用 `QPainter::drawRoundedRect` 绘制圆角矩形作为气泡背景，自己发送的消息靠右（蓝色/绿色），对方消息靠左（白色/灰色）。
3. **尾巴**：用 `QPainterPath` 绘制三角形拼接到气泡一侧，模拟消息指向箭头。
4. **文字自适应**：用 `QFontMetrics::boundingRect` 计算文本所需宽高，动态调整气泡大小，支持多行文本换行。
5. **头像**：在气泡旁绘制圆形头像（`QPainter::setClipPath` + 圆形路径裁剪图片）。

---

### Q14：Qt 的信号槽机制与直接函数调用相比有什么优缺点？在你的项目中如何运用？

**答：**

**优点：**
- **解耦**：发送方无需知道接收方的存在，符合观察者模式。
- **跨线程安全**：`Qt::QueuedConnection` 可将信号投递到目标线程的事件队列，解决跨线程 UI 更新问题。
- **一对多**：一个信号可连接多个槽。

**缺点：**
- **性能开销**：相比直接调用，信号槽有元对象系统的查找和调用开销（约 10x 于直接调用，但绝对值仍很小）。
- **类型不安全**（字符串连接方式）：`SIGNAL()`/`SLOT()` 宏在运行时检查，新式函数指针连接方式已解决。

**在项目中的运用：**
- 网络线程收到服务器消息后，`emit` 信号通知主线程（`QueuedConnection`），主线程的槽函数更新 UI（如追加气泡消息），保证 UI 操作在主线程执行。
- 好友列表点击信号连接到聊天窗口切换槽，实现模块解耦。

---

### Q15：项目用 QSS 优化界面，QSS 与 CSS 的主要区别是什么？

**答：**

QSS（Qt Style Sheets）语法与 CSS 高度相似，但有以下区别：

- **选择器不同**：支持 Qt 特有的选择器如 `QWidget`、`QPushButton:hover`、`QListWidget::item:selected`。
- **伪状态扩展**：`:checked`、`:focus`、`:disabled` 等与 CSS 类似，但也有 Qt 特有的如 `:on`/`:off`。
- **不支持盒模型继承**：子控件样式不会自动继承父控件，需显式指定。
- **部件（subcontrol）**：用 `::` 访问复合控件的子部件，如 `QScrollBar::handle`、`QComboBox::drop-down`。
- **无动画支持**：QSS 本身不支持 CSS3 的 `transition`/`animation`，动画需用 `QPropertyAnimation` 实现。

在项目中用 QSS 实现了仿微信风格：左侧深色导航栏、消息列表悬停高亮、输入框边框样式等。

---

## 五、设计模式

### Q16：项目中用到了哪些设计模式？请举例说明。

**答：**

1. **单例模式（Singleton）**：连接池（MySQL Pool、Redis Pool）、全局配置管理器通常设计为单例，保证全局唯一实例，避免重复初始化。

2. **对象池模式（Object Pool）**：连接池本质是对象池——预创建对象，复用而非频繁新建/销毁，降低开销。

3. **观察者模式（Observer）**：Qt 信号槽天然是观察者模式的实现，网络层数据到达时通知 UI 层更新。

4. **工厂模式（Factory）**：消息解析时，根据消息类型 ID 创建不同的消息处理对象（如 `LoginMsg`、`ChatMsg`、`FriendReqMsg`），用工厂方法封装对象创建逻辑。

5. **责任链 / 中间件模式**：GateServer 处理 HTTP 请求时，可按责任链依次经过认证、限流、路由等处理器。

6. **RAII（资源获取即初始化）**：连接池的获取/归还封装为 RAII 对象，析构时自动归还连接，防止连接泄漏。

---

### Q17：如何用 RAII 封装连接池的连接获取与归还？

```cpp
//类似于GO语言的资源管理模式，defer出作用域会自动释放。执行自己的析构函数，析构函数就会执行传入的function对象
class Defer
{
public:
	Defer(std::function<void()> func):func_(func){}

	~Defer()
	{
		func_();
	}
private:
	std::function<void()>func_;
};
```

```cpp
//类似于GO语言的Defer操作，C++ 保证：所有栈对象在离开作用域时析构。自动RALL。定义在const.h中
Defer defer([this, &con]() { pool_.push(std::move(con));});
```

---

## 六、综合与系统设计

### Q18：如果要支持离线消息（用户不在线时发来的消息），你会如何设计？

**答：**

1. **消息持久化**：ChatServer 收到消息后，先写入 MySQL 的 `messages` 表（`sender_id`, `receiver_id`, `content`, `timestamp`, `status=unread`），再尝试转发。

2. **在线判断**：ChatServer 查询 StatusServer，若接收方在线，直接通过 TCP 转发并标记已投递；若不在线，消息仅保存在 DB，等待上线拉取。

3. **上线拉取**：用户登录成功、TCP 连接建立后，客户端向服务端发送"拉取离线消息"请求，服务端从 MySQL 查询 `status=unread` 的消息批量下发，下发成功后更新 `status=read`。

4. **消息去重**：客户端本地维护已收到的消息 ID 集合，防止重复下发时重复展示。

5. **推送通知**（扩展）：结合 APNs/FCM 推送，在用户不在线时发送推送通知提醒查看。

---

### Q19：系统的消息转发流程是怎样的？端到端完整描述一次聊天消息的路径。

**答：**

```
用户A (Qt客户端)
  │  TCP长连接，发送消息包 [type=CHAT, to=B, content="Hello"]
  ▼
ChatServer-1（A所在的ChatServer）
  │  1. 解析消息包，取出接收方 B 的 user_id
  │  2. 查本地连接表：B 是否连接在本 ChatServer？
  │     ├─ 是：直接将消息写入 B 的发送队列，通过 B 的 TCP 连接异步发送
  │     └─ 否：查 StatusServer，获取 B 当前所在的 ChatServer 地址
  │           │
  │           ▼
  │         StatusServer（gRPC）
  │           返回 ChatServer-2 的地址
  │           │
  │           ▼
  │         ChatServer-1 通过 gRPC 将消息转发给 ChatServer-2
  │
  ▼
ChatServer-2（B所在的ChatServer）
  │  收到转发消息，查本地连接表找到 B 的 TCP 连接
  │  将消息写入 B 的发送队列，异步发送
  ▼
用户B (Qt客户端)
  收到消息，UI 显示气泡
```

全程异步，MySQL 落库可在 ChatServer-1 收到消息时异步写入，不阻塞转发链路。

---

### Q20：项目还有哪些可以改进的地方？如果继续迭代你会优先做什么？

**答：**

1. 端到端加密

1. 大文件的断线重传

1. 多设备登陆踢人

1. 数据表的结构优化，关联查询




## 官方给出答案示例

### 1 如何利用asio实现的tcp服务

 利用asio 的多线程模式，根据cpu核数封装iocontext连接池，每个连接池跑在独立线程，采用异步`async_read`和`assync_write`方式读写，通过消息回调完成数据收发。整个项目采用的网络模式是Proactor模式，每个连接通过Session类管理，通过智能指针管理Session,保证回调之前Session可用，底层绑定用户id和session关联，回调函数可根据session反向查找用户进行消息推送。客户端和服务器通信采用json, 通过tlv方式(消息头(`消息id+消息长度`)+消息内容)封装消息包防止粘包。通过心跳机制检测连接可用性。



### 2 如何保证服务高可用

1. **故障检测与自动恢复**：

- - 实施监控系统，实时检测服务的健康状况。

- - 配置自动重启或故障转移机制，确保在故障发生时能够迅速恢复服务。

1. **分布式架构**：

- - 采用微服务架构，将应用拆分为多个独立的服务，降低单个服务故障对整体系统的影响。

1. **数据备份与恢复**：

- - 定期备份数据，并进行恢复演练，确保在数据丢失或损坏时能够快速恢复。

1. **多活部署**：

- - 在不同地理位置部署多个活跃的数据中心，确保在某个数据中心发生故障时，其他数据中心可以继续提供服务。



### 5 用到哪些设计模式和思想

- Acto模式，逻辑解耦

- 生产者消费者模式（涉及线程池）

- 单例模式(网络管理和数据库管理类)

- RAII思想(defer 回收连接)

- 代理模式(数据库，redis等通过代理对接应用层调用，底层线程池隐藏技术细节)

- MVC控制思想，客户端通过MVC三层结构设计

- 线程分离，网络线程，数据处理线程，以及UI渲染线程分离

- 心跳服务

- 数据序列化压缩发送(Protobuf，Json)

- 队列解耦合，服务器采用发送队列保证异步顺序，通过接受队列缓存收到数据，通过逻辑队列处理数据。

- 分布式设计，多服务通过grpc通信，支持断线重连

- C++11 现代化技术，智能指针，伪闭包，模板类型推导，线程池，future, promise等

### 6   描述线程池封装

​	  描述线程池封装，线程池采用C++ 11 风格编写，整体来说线程池通过单例封装，内部初始化N个线程，采用生产者消费者方式管理线程，包含任务队列，任务队列采用package_task打包存储，提供对外接口commit提交任务，采用bind语法实现任务提交在commit内部自行绑定，通过智能指针伪闭包方式保证任务生命周期。同时使用C++ 11 future特性，允许外部等待任务执行完成。

### 7  为什么要设计心跳？

在网络情况下，会出现各种各样的中断，有些是网络不稳定或者客户端主动断开连接，这种服务器是可以检测到的。

PC拔掉网线，还有一种情况客户端突然崩溃，有时候服务器会检测不到断开连接，那么你这个用户就相当于僵尸连接。

当服务器有太多僵尸连接就会造成服务器性能的损耗。

另外心跳还有一个作用，保证连接持续可用，比如mysql，redis这种连接池，如果不设计心跳，

时间过长没有访问的时候连接会自动断开。

### 简单的伪闭包实现

```cpp
#include <iostream>
#include <functional>

// 方式1：函数对象（functor）
struct Adder {
    int base;
    Adder(int b) : base(b) {}
    int operator()(int x) const { return base + x; }
};

// 方式2：手动模拟闭包（捕获引用）
struct Counter {
    int& count;
    Counter(int& c) : count(c) {}
    void operator()() { ++count; }
};

int main() {
    // 方式1：functor 捕获值
    Adder add5(5);
    std::cout << add5(3) << "\n";  // 8
    std::cout << add5(10) << "\n"; // 15

    // 方式2：functor 捕获引用
    int count = 0;
    Counter inc(count);
    inc(); inc(); inc();
    std::cout << count << "\n"; // 3

    // 方式3：lambda（C++11，最简洁）
    int factor = 4;
    auto multiply = [factor](int x) { return factor * x; };
    std::cout << multiply(3) << "\n";  // 12

    // 方式4：lambda 捕获引用，可修改外部变量
    int total = 0;
    auto accumulate = [&total](int x) { total += x; };
    accumulate(10);
    accumulate(20);
    std::cout << total << "\n"; // 30

    // 方式5：std::function 存储闭包
    std::function<int(int)> makeAdder = [](int base) -> std::function<int(int)> {
        return [base](int x) { return base + x; };
    }(100);
    std::cout << makeAdder(7) << "\n"; // 107

    return 0;
}
```

