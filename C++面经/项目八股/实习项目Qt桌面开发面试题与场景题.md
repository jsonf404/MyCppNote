# 实习项目：Qt5 桌面应用开发 面试题与场景题

> 技术栈：Qt5 / Qt Multimedia / Qt Multimedia / 多线程 / 面向对象 / 模块化设计

---

# 第一部分：技术知识问答

## 一、音乐播放器模块

### Q1：Qt Multimedia 中 QMediaPlayer 的核心工作原理是什么？你用它实现了哪些功能？

**答：**

`QMediaPlayer` 是 Qt Multimedia 模块的核心类，封装了底层媒体引擎（Windows 上依赖 DirectShow/WMF，Linux 上依赖 GStreamer），对外暴露统一 API。

**核心工作流程：**
```
QMediaPlayer::setSource(url)
    → 后台加载/解码媒体文件
    → 通知 durationChanged()、metaDataChanged() 等信号
    → play() 后解码音频流送入 QAudioOutput（Qt6）或直接输出（Qt5）
    → 播放位置变化时周期性发出 positionChanged(ms) 信号
```

**项目中实现的功能：**
- `setSource()` + `play()` / `pause()` / `stop()` 控制播放状态
- 监听 `positionChanged()` 信号更新进度条
- 监听 `durationChanged()` 获取总时长显示
- `setVolume()` 控制音量，连接滑块 `valueChanged` 信号
- `mediaStatusChanged()` 信号监听播放完成（`EndOfMedia`），自动切换下一首

---

### Q2：你说用多线程处理音频加载与解析，具体是哪些操作放到了子线程？为什么不能在主线程做？

**答：**

**放到子线程的操作：**

1. **本地文件扫描：** 扫描用户选择的文件夹，遍历所有音频文件（`.mp3`/`.flac`/`.wav`），收集文件路径列表。文件数量多时（数千首），I/O 遍历会耗时数秒，阻塞主线程导致界面卡死。

2. **音频元数据解析：** 读取 ID3 Tag（歌曲名、艺术家、专辑、封面图片）——这通常需要打开文件读取文件头，I/O 密集，且要处理各种格式的 Tag 版本，耗时不可控。

3. **封面图片解码：** 将嵌入在 Tag 中的封面图片数据解码为 `QImage`，图片解码是 CPU 密集操作。

**为什么不能在主线程：**
Qt 的 UI 渲染和用户事件处理都在主线程的事件循环中进行。若主线程被阻塞（超过约 16ms 就能被用户感知），界面会停止响应——按钮点不动、进度条不动、窗口拖不走，用户体验极差。

**Qt 多线程实现方式：**

```cpp
// 推荐方式：Worker 对象 + moveToThread
class MusicScanner : public QObject {
    Q_OBJECT
signals:
    void fileFound(const QString& path);
    void finished();
public slots:
    void scan(const QString& dir) {
        QDirIterator it(dir, {"*.mp3","*.flac"}, QDir::Files, QDirIterator::Subdirectories);
        while (it.hasNext()) {
            emit fileFound(it.next());  // 每找到一个文件就通知主线程
        }
        emit finished();
    }
};

// 主线程
QThread* thread = new QThread;
MusicScanner* scanner = new MusicScanner;
scanner->moveToThread(thread);
connect(thread, &QThread::started, scanner, [=]{ scanner->scan(dir); });
connect(scanner, &MusicScanner::fileFound, this, &MainWindow::addToList);  // QueuedConnection 自动跨线程
connect(scanner, &MusicScanner::finished, thread, &QThread::quit);
thread->start();
```

---

### Q3：跨线程更新 UI 时需要注意什么？你的项目是怎么处理的？

**答：**

**核心规则：Qt 的 UI 控件只能在主线程访问。** 在子线程中直接调用 `label->setText()`、`listWidget->addItem()` 等是未定义行为，轻则显示异常，重则崩溃。

**Qt 的解决方案——QueuedConnection：**

当信号和槽跨线程连接时，Qt 自动使用 `Qt::QueuedConnection`，将槽函数调用投递到接收对象所在线程的事件队列，由该线程的事件循环在安全时机执行。

```cpp
// 子线程 emit 信号 → Qt 自动队列化 → 主线程槽函数执行（安全更新 UI）
connect(scanner, &MusicScanner::fileFound,
        this, &MainWindow::addToPlaylist,
        Qt::QueuedConnection);  // 跨线程时 Qt 会自动推断，可显式指定
```

**项目中的具体处理：**
- 扫描线程每发现一个文件，`emit fileFound(path)`，主线程槽函数将其添加到播放列表 `QListWidget`。
- 元数据解析完成后，`emit metaDataReady(MusicInfo)`（`MusicInfo` 是可拷贝的结构体），主线程更新列表项的显示文字和封面。
- 进度通知：解析线程每处理 10 首，`emit progress(current, total)`，主线程更新进度条。

---

### Q4：播放列表管理是如何设计的？数据结构怎么选择？

**答：**

**数据结构选择：**

播放列表核心操作：顺序播放（按序访问）、随机播放（随机访问）、插入/删除（增删）、循环播放（循环遍历）。

选用 `QList<MusicInfo>`（Qt 封装的动态数组）：
- 随机访问 O(1)，顺序遍历高效，满足大部分场景。
- Qt 容器与信号槽、序列化接口天然兼容。

```cpp
struct MusicInfo {
    QString  filePath;
    QString  title;
    QString  artist;
    QString  album;
    int      duration;   // 毫秒
    QPixmap  cover;
};

class PlaylistManager : public QObject {
    QList<MusicInfo> m_list;
    int m_currentIndex = -1;
    PlayMode m_mode;  // Sequential / Random / RepeatOne / RepeatAll
public:
    MusicInfo next();
    MusicInfo previous();
    void shuffle();   // Fisher-Yates 洗牌算法生成随机序列
};
```

**随机播放的实现：** 不是每次随机取一首（会重复），而是预先对索引列表做一次 Fisher-Yates 洗牌，生成不重复的随机播放顺序，保证每首只播一次。

---

### Q5：用户自定义主题是如何实现的？

**答：**

基于 **QSS（Qt Style Sheets）动态切换** 实现：

1. **预设主题：** 将不同主题的 QSS 写成独立的 `.qss` 文件（如 `dark.qss` / `light.qss` / `pink.qss`），打包进 Qt 资源文件（`.qrc`）。

2. **运行时切换：**
```cpp
void ThemeManager::applyTheme(const QString& themeName) {
    QFile file(QString(":/themes/%1.qss").arg(themeName));
    file.open(QFile::ReadOnly);
    QString styleSheet = QLatin1String(file.readAll());
    qApp->setStyleSheet(styleSheet);  // 全局应用，立即生效
}
```

3. **用户自定义颜色：** 提供颜色选择器（`QColorDialog`），将用户选择的颜色写入 QSS 模板字符串中的占位符，动态生成并应用。

4. **持久化：** 用 `QSettings` 将用户选择的主题名称存入注册表/配置文件，下次启动时自动加载。

```cpp
// 保存
QSettings settings("MyCompany", "MusicPlayer");
settings.setValue("theme", themeName);

// 读取
QString theme = settings.value("theme", "dark").toString();
ThemeManager::applyTheme(theme);
```

---

## 二、吃豆人游戏模块

### Q6：游戏的主循环是如何实现的？Qt 中常见的游戏循环方式有哪些？

**答：**

**Qt 中实现游戏循环的方式：**

| 方式 | 原理 | 适用场景 |
|------|------|---------|
| `QTimer` 定时触发 | 每隔固定时间（如 16ms ≈ 60fps）触发 `timeout` 信号，调用 `update()` 重绘 | 简单游戏，精度够用 |
| `QElapsedTimer` + 事件循环 | 在事件循环空闲时（`QApplication::processEvents`）推进游戏逻辑 | 稍复杂但仍依赖事件循环 |
| 独立线程 | 游戏逻辑在独立线程中以固定步长推进，渲染在主线程 | 复杂游戏，逻辑与渲染分离 |

**本项目实现（QTimer 方式）：**
```cpp
class GameScene : public QGraphicsScene {
    QTimer* m_gameTimer;
    QElapsedTimer m_frameTimer;
public:
    GameScene() {
        m_gameTimer = new QTimer(this);
        m_gameTimer->setInterval(16);  // ~60fps
        connect(m_gameTimer, &QTimer::timeout, this, &GameScene::gameLoop);
        m_gameTimer->start();
    }
    void gameLoop() {
        float dt = m_frameTimer.restart() / 1000.0f;  // delta time（秒）
        updatePlayer(dt);
        updateGhosts(dt);
        checkCollisions();
        update();  // 触发重绘
    }
};
```

使用 **delta time（帧间隔时间）** 驱动移动，而非固定像素/帧，保证不同帧率下移动速度一致。

---

### Q7：碰撞检测是如何实现的？

**答：**

**基于 QGraphicsScene 的碰撞检测：**

Qt 的 `QGraphicsScene` 内置了碰撞检测接口，利用场景的空间索引（BSP 树）高效查询：

```cpp
void checkCollisions() {
    // 检测玩家与豆子的碰撞
    QList<QGraphicsItem*> items = m_player->collidingItems();
    for (auto* item : items) {
        if (auto* dot = dynamic_cast<Dot*>(item)) {
            dot->collect();        // 豆子消失
            m_score += dot->value();
            emit scoreChanged(m_score);
        }
        if (auto* ghost = dynamic_cast<Ghost*>(item)) {
            handlePlayerGhostCollision(ghost);
        }
    }
}
```

**手动 AABB（轴对齐包围盒）碰撞检测（备选）：**
```cpp
bool isColliding(const QRectF& a, const QRectF& b) {
    return a.intersects(b);
}
```

**地图碰撞（墙壁）：**
- 地图用二维数组（`int map[HEIGHT][WIDTH]`）表示，`1` = 墙，`0` = 通路。
- 角色移动前，将目标位置转换为格子坐标，检查 `map[row][col]` 是否为墙，是则阻止移动。

---

### Q8：敌人 AI 的路径规划是如何实现的？

**答：**

**基础实现——BFS（广度优先搜索）：**

吃豆人地图是规则网格，BFS 可以找到从敌人当前位置到目标（玩家位置）的最短路径：

```cpp
QList<QPoint> Ghost::findPath(QPoint start, QPoint target) {
    QQueue<QPoint> queue;
    QMap<QPoint, QPoint> parent;  // 记录路径
    queue.enqueue(start);
    parent[start] = start;

    while (!queue.isEmpty()) {
        QPoint cur = queue.dequeue();
        if (cur == target) break;

        for (auto& dir : {QPoint(0,1), QPoint(0,-1), QPoint(1,0), QPoint(-1,0)}) {
            QPoint next = cur + dir;
            if (!isWall(next) && !parent.contains(next)) {
                parent[next] = cur;
                queue.enqueue(next);
            }
        }
    }
    // 回溯路径
    return reconstructPath(parent, start, target);
}
```

**不同幽灵的 AI 差异化（经典吃豆人设计）：**

| 幽灵 | 策略 | 实现方式 |
|------|------|---------|
| 追踪型 | 直接追向玩家当前位置 | BFS 目标 = 玩家坐标 |
| 预判型 | 追向玩家前方 N 格 | 目标 = 玩家坐标 + 玩家方向 × N |
| 随机型 | 随机游走 | 随机选择可走方向 |
| 包抄型 | 与另一幽灵协作包围 | 目标 = 玩家坐标关于另一幽灵的对称点 |

**性能优化：** 不必每帧都重新 BFS，每隔 N 帧（如 10 帧）更新一次路径，减少计算开销。

---

### Q9：模块化与面向对象设计体现在哪里？类的层次结构是怎样的？

**答：**

**类层次结构：**

```
QGraphicsItem（Qt 基类）
    └─ GameEntity（游戏实体基类）
           ├─ Player（玩家）
           │     - 处理键盘输入
           │     - 移动逻辑
           │     - 无敌状态管理
           ├─ Ghost（幽灵基类）
           │     ├─ ChaserGhost（追踪型）
           │     ├─ AmbushGhost（预判型）
           │     └─ RandomGhost（随机型）
           └─ Collectible（可收集物基类）
                 ├─ Dot（普通豆子）
                 ├─ PowerPellet（大力丸）
                 └─ Fruit（水果加分）

GameScene（QGraphicsScene 子类）：游戏主场景，管理所有实体，驱动游戏循环
MapLoader：地图数据加载与解析
ScoreManager：计分逻辑
GameStateManager：游戏状态机（开始/运行/暂停/游戏结束）
```

**模块化体现：** 

- `Ghost` 基类定义移动、渲染、状态（追逐/逃跑/复活）的通用接口，子类只覆写 `calculateTarget()` 一个虚函数，不同 AI 策略完全解耦。
- `Collectible` 基类统一碰撞接口 `onCollected(Player*)`，新增道具只需继承并实现效果，不改动碰撞检测代码（开闭原则）。
- `MapLoader` 独立负责地图文件的读取和解析，与游戏逻辑完全解耦，支持不同地图格式扩展。

---

### Q10：游戏状态是如何管理的？暂停、重新开始、游戏结束是怎么实现的？

**答：**

使用**状态机（State Machine）**管理游戏状态，避免散乱的 `if/else` 分支：

```cpp
enum class GameState {
    Idle,       // 未开始
    Running,    // 游戏进行中
    Paused,     // 暂停
    GameOver,   // 游戏结束
    Victory     // 通关
};

class GameStateManager {
    GameState m_state = GameState::Idle;
public:
    void transition(GameState newState) {
        // 状态转移合法性检查（如不能从 GameOver 直接到 Paused）
        m_state = newState;
        emit stateChanged(newState);
    }
};
```

**各状态的处理：**
- **Paused：** `m_gameTimer->stop()` 暂停定时器，游戏循环停止；恢复时 `m_gameTimer->start()`。
- **GameOver：** 停止定时器，播放死亡动画（`QPropertyAnimation` 驱动），动画结束后显示 Game Over 界面，等待玩家选择重试/退出。
- **重新开始：** 销毁所有实体，重新从 `MapLoader` 加载地图，重置分数和生命值，恢复到 Running 状态。

---

## 三、通用技术题

### Q11：Qt 的事件系统（Event System）与信号槽有什么区别？在游戏中如何处理键盘输入？

**答：**

| 对比项 | 事件系统（Event） | 信号槽（Signal/Slot） |
|--------|-----------------|-------------------|
| 来源 | 系统事件（键鼠、窗口、绘制等），由 Qt 框架产生 | 应用层自定义通知，由开发者 emit |
| 分发方式 | 通过 `QApplication::sendEvent` / `postEvent` 投递，`QObject::event()` 接收 | 直接连接，灵活多样 |
| 用途 | 处理底层输入、绘制、生命周期事件 | 解耦模块间通信 |
| 可过滤 | 可通过 `eventFilter` 拦截 | 不可拦截 |

**游戏中键盘输入处理：**

```cpp
// 方式一：重写 keyPressEvent（适合简单场景）
void GameScene::keyPressEvent(QKeyEvent* event) {
    switch (event->key()) {
    case Qt::Key_Up:    m_player->setDirection(Direction::Up);    break;
    case Qt::Key_Down:  m_player->setDirection(Direction::Down);  break;
    case Qt::Key_Left:  m_player->setDirection(Direction::Left);  break;
    case Qt::Key_Right: m_player->setDirection(Direction::Right); break;
    case Qt::Key_P:     togglePause(); break;
    }
}

// 方式二：维护按键状态集合（支持同时按多键，适合复杂游戏）
QSet<int> m_pressedKeys;
void keyPressEvent(QKeyEvent* e)   { m_pressedKeys.insert(e->key()); }
void keyReleaseEvent(QKeyEvent* e) { m_pressedKeys.remove(e->key()); }
// 每帧检查 m_pressedKeys 集合决定移动方向
```

---

### Q12：QPainter 自定义绘制是如何在游戏中使用的？

**答：**

游戏实体继承 `QGraphicsItem`，重写 `paint()` 方法用 `QPainter` 自定义绘制：

```cpp
class PacMan : public QGraphicsItem {
    float m_mouthAngle = 45.0f;  // 嘴巴开合角度（动画用）
public:
    QRectF boundingRect() const override {
        return QRectF(-16, -16, 32, 32);
    }
    void paint(QPainter* painter, const QStyleOptionGraphicsItem*, QWidget*) override {
        painter->setRenderHint(QPainter::Antialiasing);
        painter->setBrush(Qt::yellow);
        painter->setPen(Qt::NoPen);
        // 绘制扇形（吃豆人身体），起始角度根据朝向旋转
        painter->drawPie(boundingRect().toRect(),
                         int(m_facingAngle + m_mouthAngle / 2) * 16,
                         int(360 - m_mouthAngle) * 16);
    }
};
```

**嘴巴动画：** 用 `QPropertyAnimation` 或在游戏循环中按 delta time 驱动 `m_mouthAngle` 在 5°~45° 之间来回变化，`update()` 触发重绘，实现吃豆人"咀嚼"动画效果。

---

---

# 第二部分：场景题

## 音乐播放器场景题

### S1：用户导入了一个有 5000 首歌的文件夹，你的程序加载时间超过 30 秒，界面一直转圈，用户投诉了，你怎么办？

**考察点：** 性能优化、懒加载、用户体验

**问题分析：**
5000 首歌，每首读取 ID3 Tag + 解码封面，即使子线程处理，也需要大量 I/O 时间；若结果批量返回，UI 仍需一次性渲染 5000 条列表项。

**解决方案：**

1. **渐进式加载（最重要）：**
   - 扫描到一首，立刻 `emit fileFound()`，UI 立即显示这首歌，不等全部扫描完。
   - 用户一秒内就能看到列表开始填充，感知等待时间大幅缩短。

2. **元数据懒加载：**
   - 第一阶段：只扫描文件路径，快速填充列表（文件名作为临时标题），这一步极快。
   - 第二阶段：后台线程逐步解析 ID3 Tag，解析完一首更新一首的显示。
   - 封面图片最后加载（最慢），列表项先显示占位图。

3. **虚拟列表（Virtual Scrolling）：**
   - `QListView` + `QAbstractItemModel` 代替 `QListWidget`，只渲染当前可见的列表项（约 20 条），5000 条数据不影响渲染性能。

4. **缓存持久化：**
   - 解析完的元数据序列化存入本地数据库（SQLite）或 JSON 文件。
   - 下次打开同一文件夹，直接读缓存，跳过 I/O 解析，加载时间从 30 秒缩短到 < 1 秒。

---

### S2：用户反映切换歌曲时有时会有 0.5-1 秒的卡顿，你如何排查和解决？

**考察点：** 性能分析、预加载、主线程阻塞定位

**排查步骤：**

```
第一步：确认卡顿发生在哪个阶段
  ├─ 点击切换按钮 → 到进度条开始动 之间的卡顿？
  │   → 主线程在 setSource 时做了阻塞操作
  └─ 进度条动了 → 但没声音的卡顿？
      → 解码器初始化延迟，属于 QMediaPlayer 的 buffering 状态

第二步：检查主线程是否有阻塞操作
  → 在 onSongChanged() 槽函数里是否有同步 I/O？（如读取封面）
  → 使用 Qt Creator 的 CPU Profiler 或在切换前后打时间戳日志
```

**解决方案：**

1. **预加载下一首：** 歌曲播放到 90% 时，后台线程提前加载下一首的元数据和封面。

2. **封面加载异步化：** 切换歌曲时，先显示上一首的封面（或占位图），封面加载完成后再更新，绝不在切换主流程上同步读取文件。

3. **使用 QMediaPlayer 的 `bufferStatusChanged` 信号：** 监听缓冲状态，在 Buffering 时显示加载动画，让用户感知到系统在工作而不是卡死。

---

### S3：用户希望增加"歌词同步显示"功能，你会怎么设计？

**考察点：** 需求拆解、文件解析、时间同步

**设计思路：**

**1. LRC 文件解析：**
```
[00:12.34]第一句歌词
[00:15.67]第二句歌词
```
解析为：`QList<QPair<qint64, QString>>`（时间戳ms → 歌词文本）

**2. 同步机制：**
监听 `QMediaPlayer::positionChanged(qint64 pos)` 信号，每次收到当前播放位置（ms），用二分查找在歌词列表中找到当前应显示的一句：

```cpp
void onPositionChanged(qint64 pos) {
    int idx = upperBound(m_lyrics, pos) - 1;  // 找最近一条时间戳 <= pos 的歌词
    if (idx != m_currentLyricIdx) {
        m_currentLyricIdx = idx;
        m_lyricLabel->setText(m_lyrics[idx].second);
        // 滚动歌词列表到当前行
        m_lyricListWidget->scrollToItem(m_lyricListWidget->item(idx));
    }
}
```

**3. 嵌入式歌词：** 有些 mp3 的 ID3 Tag 中直接嵌入 LRC 歌词，元数据解析时顺带提取，不需要单独的 `.lrc` 文件。

**4. 歌词偏移校正：** 提供 +/- 调整时间偏移的按钮，将偏移量加到所有时间戳上，解决歌词不同步问题。

---

### S4：用户要求"关闭窗口后音乐继续播放，在系统托盘显示控制按钮"，你怎么实现？

**考察点：** QSystemTrayIcon、窗口生命周期、事件处理

**实现步骤：**

1. **拦截关闭事件，改为隐藏：** 
```cpp
void MainWindow::closeEvent(QCloseEvent* event) {
    if (m_trayIcon->isVisible()) {
        hide();           // 隐藏窗口而非退出
        event->ignore();  // 忽略关闭事件
    }
}
```

2. **系统托盘图标与菜单：**
```cpp
m_trayIcon = new QSystemTrayIcon(QIcon(":/icon.png"), this);

QMenu* menu = new QMenu;
menu->addAction("播放/暂停", this, &MainWindow::togglePlay);
menu->addAction("下一首",   this, &MainWindow::nextSong);
menu->addAction("显示窗口", this, &MainWindow::show);
menu->addSeparator();
menu->addAction("退出",     qApp, &QApplication::quit);

m_trayIcon->setContextMenu(menu);
m_trayIcon->show();

// 双击托盘图标恢复窗口
connect(m_trayIcon, &QSystemTrayIcon::activated, this,
        [this](QSystemTrayIcon::ActivationReason reason) {
            if (reason == QSystemTrayIcon::DoubleClick) show();
        });
```

3. **真正退出：** 菜单中"退出"选项调用 `QApplication::quit()`，先确认 `QMediaPlayer` 停止播放，再退出进程。

---

## 吃豆人游戏场景题

### S5：游戏运行一段时间后帧率明显下降，从 60fps 掉到 20fps，你如何排查？

**考察点：** 性能分析、绘制优化、内存泄漏

**排查步骤：**

```
第一步：确认是 CPU 还是 GPU 瓶颈
  → 用任务管理器/top 查看 CPU 占用，高 CPU → 逻辑计算问题
  → 查看 GPU 占用，高 GPU → 绘制问题

第二步：查是否有内存泄漏
  → 游戏运行时内存持续增长 → 豆子被吃了但 QGraphicsItem 没删除
  → 检查 removeItem() 后是否 delete 对应对象

第三步：定位慢代码
  → Qt Creator 内置 Profiler，找出 gameLoop() 各阶段耗时
  → 常见问题：每帧都重新 BFS 路径规划（4个幽灵 × 每帧 BFS = 大量计算）
```

**常见原因与优化：**

1. **幽灵路径规划过频：** 每帧 BFS → 改为每 10 帧更新一次，中间帧沿已有路径移动。

2. **过度重绘：** `scene->update()` 刷新整个场景 → 改为只刷新变化的区域 `item->update()`（脏矩形优化）。

3. **QGraphicsItem 泄漏：** 被吃的豆子只从场景移除但未 delete，积累数千个对象 → 确保 `scene->removeItem(dot); delete dot;`。

4. **图片未缓存：** 每帧重新从文件加载精灵图 → 改为游戏启动时一次性加载到 `QPixmap` 缓存，运行时直接使用缓存。

---

### S6：玩家反映幽灵 AI "太聪明了，完全躲不开"，又有人说"太蠢了，原地转圈"，你如何调整 AI 难度？

**考察点：** AI 设计、参数化、难度系统

**"太聪明"（BFS 追踪）的问题：** 幽灵每帧都走最优路径，玩家完全无法摆脱，游戏体验很差。

**"太蠢"（纯随机）的问题：** 幽灵随机游走，在路口反复横跳，看起来愚蠢，缺乏威胁感。

**解决方案——参数化混合 AI：**

```cpp
class Ghost {
    float m_chaseRatio;  // 追踪概率，0.0=纯随机，1.0=纯追踪
public:
    Direction calculateNextMove() {
        if (QRandomGenerator::global()->generateDouble() < m_chaseRatio) {
            return bfsNextStep();       // 智能追踪
        } else {
            return randomValidDirection();  // 随机游走
        }
    }
};

// 难度设定
void setDifficulty(int level) {
    float ratio = 0.3f + level * 0.15f;  // 简单:0.3, 中等:0.45, 困难:0.6
    for (auto* ghost : m_ghosts) ghost->setChaseRatio(ratio);
}
```

**动态难度（自适应）：** 根据玩家当前得分/剩余生命动态调整——玩家表现好时提高追踪比例，玩家快死时降低，让游戏始终保持在"有挑战但不绝望"的区间（心流体验）。

**路口随机性：** 在路口选择时加入 15% 的随机性（即使是追踪模式），防止幽灵总走完全相同的路线，增加不可预测性。

---

### S7：产品经理说要加一个"双人对战模式"，一个人控制吃豆人，另一个人控制幽灵，你会怎么设计？

**考察点：** 需求分析、输入系统扩展、控制权切换

**设计思路：**

**输入系统扩展：**
```cpp
// 原来：只有一套键位（方向键）
// 新增：第二套键位（WASD 控制幽灵）

void keyPressEvent(QKeyEvent* e) {
    switch(e->key()) {
    // 玩家1（吃豆人）
    case Qt::Key_Up: case Qt::Key_Down:
    case Qt::Key_Left: case Qt::Key_Right:
        m_player->handleInput(e->key()); break;
    // 玩家2（幽灵）
    case Qt::Key_W: case Qt::Key_S:
    case Qt::Key_A: case Qt::Key_D:
        m_controlledGhost->handleInput(e->key()); break;
    }
}
```

**Ghost 基类扩展：**
- 新增 `HumanGhost` 子类，覆写 `calculateTarget()` 为接受玩家输入而非 AI 计算。
- 其余幽灵仍走 AI 逻辑，玩家只控制其中一只，保留游戏挑战性。

**平衡性考量：**
- 玩家控制的幽灵速度略低于 AI 幽灵（防止人类反应比 AI 更具威胁性）。
- 幽灵玩家视野限制（类似迷雾），增加信息不对等的博弈乐趣。

**UI 调整：**
- 分屏显示（左:吃豆人视角，右:幽灵视角）或同屏显示（共享视角，适合小地图）。

---

### S8：游戏上线后有用户反映"吃到大力丸后幽灵变蓝的持续时间，在关卡后期越来越短，感觉被骗了"，这是 bug 还是设计？你怎么处理？

**考察点：** 游戏设计意识、需求判断、用户沟通

**分析：**

这是个**设计意图 vs 用户预期**的经典冲突——

- 如果是**有意设计**（后期难度递增，大力丸效果衰减）：用户感到"被骗"说明设计意图没有被清晰传达，属于 UX 问题而非 bug。
- 如果是**无意行为**（如计时器单位用错导致后期时间算法出错）：则是 bug，需修复。

**排查方式：**
```cpp
// 检查大力丸持续时间的计算逻辑
int PowerPellet::getDuration(int level) {
    return BASE_DURATION - level * DECAY;  // 故意递减？
    // 还是 return BASE_DURATION;  // 应该固定？
}
```

**处理方案：**

1. **若是 bug：** 修复计算逻辑，在下一个版本中发布修复说明。

2. **若是有意设计：** 
   - 在大力丸效果激活时，UI 上显示倒计时进度条，让玩家清楚知道剩余时间——**信息透明是解决"被骗感"的关键**。
   - 在关卡说明或帮助文档中注明"随关卡推进，大力丸效果持续时间会缩短"。
   - 如果绝大多数用户都有负面反馈，重新评估这个设计决策是否值得保留。

---

*以上 20 道题（12 道知识题 + 8 道场景题）覆盖了 Qt Multimedia、多线程、游戏开发、面向对象设计、性能优化及用户体验等核心维度。实习项目面试中，面试官更看重的是你**遇到问题时的思考过程**，而非完美答案——建议结合自己真实遇到的 bug 和解决经历来作答，印象分会更高。*
