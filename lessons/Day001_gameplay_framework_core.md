# Day 001：玩法框架一次吃透 —— 生命周期分层、Possess 控制链与 GameMode/GameState 分离

> 第一层 · 阶段 1 · **第 1 / 45 天**
> **今日核心结论**：UE5 把一个游戏强制拆成三层——**跨关卡的 `GameInstance`**、**管单关规则与玩家意志的 `GameMode / GameState / PlayerController`**、**随时生灭的实体 `Pawn / Character / Actor`**。所有拆分的底层逻辑只有两条：**让“易碎的身体”和“持久的身份/规则”隔离**，以及**天生按联机防作弊模型切分权限**。

---

## 一、30 秒看懂全貌

打开任何 UE5 项目，下面这 8 个类构成了整个引擎的玩法骨架（整套类比只用你熟悉的《英雄联盟》）：

![UE5 Gameplay Framework 三层生命周期与协作全景](../assets/day001_framework_layers.svg)

| 核心类 | LOL 对应物 | 活多久 | 归它管的事 |
| :--- | :--- | :--- | :--- |
| **`GameInstance`** | 游戏客户端进程 | 启动 → 退出（**切关不灭**） | 跨关金币、全局背包、音量设置、存档接口（注：只活在内存里，关游戏会清空，与 LOL 云端账号不同） |
| **`GameMode`** | 游戏模式（峡谷/大乱斗） | 当前关卡（**仅服务器有**） | 胜负规则、刷怪、复活倒计时、指定本关默认角色和控制器 |
| **`GameState` / `PlayerState`** | 全场记分板 / 个人战绩板 | 当前关卡（**同步给所有人**） | 剩余时间、人头比、玩家名字与分数，供客户端 UI 读取 |
| **`PlayerController`** | 坐在电脑前的你 | 当前关卡（**角色死了它还在**） | 键鼠手柄输入、鼠标显隐、菜单 UI、**Possess 附身控制身体** |
| **`Pawn` / `Character`** | 你这局操控的英雄 | 随时 `Spawn` / `Destroy` | 物理位置、碰撞、移动、血量（`Character` 自带胶囊体 + 骨骼 + 移动组件） |
| **`Actor` + `Component`** | 场景里的野怪/塔/道具 | 随时生成 / 销毁 | 放进地图的万物空壳 + 可插拔功能组件 |

---

## 二、四个直击痛点的核心机制（以及 UE 为什么这样设计）

新手最容易问：“把逻辑全写进主角蓝图里不行吗，为什么要拆成这么多类？” 看下面四组冲突就懂了：

![一个勇者类是如何被四个问题拆成标准框架的](../assets/day001_story_evolution.svg)

### 1. 为什么拆 `PlayerController` 和 `Pawn`？（灵魂与肉身分离）
- **痛点**：把按键、暂停菜单、复活倒计时都写在角色里，角色血量归零一 `Destroy`，挂载在它身上的 `Delay` 和按键监听跟着一起消失——人一死，键盘变砖、永远复活不了。
- **UE 解法**：把“真实玩家”抽成 `PlayerController`，把“物理实体”抽成 `Pawn`，靠 **`Possess(Pawn)`（附身）** 动态绑定。
- **一石三鸟的设计红利**：
  1. **死亡不掉线**：英雄死了（LOL 灰屏），`PlayerController` 依然活着，照常开商店、看小地图、切观战镜头。
  2. **热切换载具**：步行 → 开坦克 → 飞无人机，只需 `UnPossess(人)` → `Possess(坦克)`，不用在角色里写满 `if (bInTank)`。
  3. **玩家与 AI 共用同一具身体**：`PlayerController` 和 `AIController` 同属 `AController`，都能调用 `Possess`。LOL 掉线系统托管、战术游戏一键接管队友，**肉身蓝图一行代码都不用改**。

### 2. 为什么拆 `GameMode` 和 `GameState / PlayerState`？（联机安全基因）
- **痛点**：单机时代很容易把“杀 10 只怪算赢”和“界面显示当前击杀数”写在一个类里；一做联机，外挂直接改客户端内存就能篡改胜负。
- **UE 解法**：把**裁决权**锁进 `GameMode`，把**公开状态**拆给 `GameState`（全场）和 `PlayerState`（个人）。
- **设计原因**：UE 诞生于《虚幻竞技场》等大型联机 FPS。联机时 **`GameMode` 根本不会下发给客户端**（客户端调用 `GetGameMode` 必然返回空），彻底断绝客户端篡改规则的可能；服务器算完比分后写入 `GameState / PlayerState`，由引擎自动同步给所有客户端显示。
- **附加红利（关卡解耦）**：主菜单地图和战斗地图只需在关卡的 `World Settings → GameMode Override` 换个下拉选项，整套规则与出生角色一键切换，策划/关卡美术改地图完全不碰代码。

### 3. 为什么 `GameInstance` 切关不死，而 `GameMode / PC` 会死？（继承血缘真相）
看下面这张底层继承链，谜底就藏在父类里：

```mermaid
flowchart LR
    UObject["UObject (反射与GC基类)"] --> GI["UGameInstance (不属于任何关卡)"]
    UObject --> Actor["AActor (隶属于当前 World 关卡)"]
    Actor --> GM["AGameModeBase"]
    Actor --> GS["AGameStateBase / APlayerState"]
    Actor --> Ctrl["AController (PlayerController / AIController)"]
    Actor --> Pawn["APawn"]
    Pawn --> Char["ACharacter (胶囊体 + 骨骼 + 移动组件)"]
```

- 在 UE 里，**`AActor` 的本质定义就是“活在某个 `UWorld` 里的对象”**。执行 `Open Level` 切换关卡时，旧 `World` 整块拆掉，所有 `Actor`（包括 `GameMode`、`PlayerController`、`Character`）全数销毁重建。
- `UGameInstance` 直接继承自 `UObject`（**它不是 Actor**），由顶层引擎直接持有，凌驾于所有关卡之上——所以第一关攒的金币放进它才不会切关清零。

### 4. 这套架构的真实代价（权衡）
没有免费的设计。这套分层的代价是**前期门槛高**：哪怕做个极简 Demo 也要配 GameMode / PC / Pawn，不像 Unity 一张白纸那样随手挂脚本就能跑。但项目一旦超过 3 个关卡、5 种载具/状态，或将来接入联机与多人协作，它能直接省掉推倒重构的代价。

---

## 三、引擎实际怎么跑？（启动与复活标准流）

点击 Play 后，引擎自动初始化核心框架；角色死亡时，职责严格按“肉身报丧 → 裁判重生 → 灵魂重新附身”运转：

```mermaid
sequenceDiagram
    participant E as 引擎
    participant GM as GameMode (裁判)
    participant PC as PlayerController (灵魂)
    participant H1 as 旧 Character (肉身)
    participant H2 as 新 Character (肉身)

    E->>GM: 1. 按关卡 World Settings 创建 GameMode
    GM->>PC: 2. 创建 PlayerController 与 PlayerState
    GM->>H1: 3. 在 PlayerStart 生成默认 Character
    GM->>PC: 4. 调用 Possess 绑定控制权
    Note over PC,H1: 游戏运行中... H1 血量归零
    H1->>GM: 5. 传入 GetController() 请求复活
    H1->>H1: 6. Destroy 销毁自己
    Note over PC: PC 依然存活，可切观战或弹 UI
    GM->>H2: 7. Delay 3 秒后生成新 Character
    GM->>PC: 8. Possess 新肉身，瞬间恢复操控
```

**对应的蓝图关键步骤**：
- **肉身（`BP_Hero`）**：`Event AnyDamage` 扣血 → `HP <= 0` → `Get Controller` → 调用 `GameMode.RequestRespawn(Controller)` → `Destroy Actor`。
- **裁判（`GM_Battle`）**：收到 `RequestRespawn` → `Delay 3.0s`（裁判不死，定时不会断）→ `Find Player Start` → `SpawnActor` → 对传入的 Controller 调 `Possess`。

**看一眼底层 C++**：UE 早就把第 7–8 步封装成了 `AGameModeBase` 的内置函数：
```cpp
void AMyGameMode::RequestRespawn(AController* DeadController)
{
    if (DeadController)
    {
        // 自动找 PlayerStart -> Spawn DefaultPawn -> 令 DeadController Possess
        RestartPlayer(DeadController);
    }
}
```
`RestartPlayer` 直接长在 `GameMode` 上而不是 `Character` 上，就是这套架构分工最直观的证据。

---

## 四、4 条必记避坑铁律

1. **切关丢数据**：把跨关金币/装备存进 `Character` 或 `GameMode`，一 `Open Level` 全清零 → 跨关数据放 `GameInstance`（持久落盘靠 Day 026 的 `SaveGame`）。
2. **死亡复活卡死**：在即将 `Destroy Actor` 的角色身上写 `Delay 3秒 -> Spawn` → 实体一销毁其上所有延迟立刻终止，复活定时必须交给 `GameMode` 或 `PlayerController`。
3. **联机客户端拿 `GameMode` 报空**：客户端内存里根本没有 `GameMode` → UI 读全场时间/比分统一找 `GameState` / `PlayerState`。
4. **混淆 Class（蓝图图纸）与 Instance（场景实例）**：内容浏览器里的 `BP_Coin` 是图纸，场景里 20 个金币是 20 个独立实例；销毁第 3 个金币不影响图纸和其他 19 个，改 1 号实例属性也不改图纸默认值。

---

## 五、官方视频与权威文档

**Epic 官方视频资源**
1. [BeginPlay 官方入门视频学习路径](https://dev.epicgames.com/community/learning/learning-path/vP8/beginplay) — Epic 官方面向新手的系统视频路径，配合建立编辑器与关卡整体框架认知。
2. [Blueprints and Gameplay for Game Designers](https://dev.epicgames.com/community/learning/courses/4J/blueprints-and-gameplay-for-game-designers) — Epic 官方蓝图与玩法框架课程，直观演示 GameMode / PlayerController / Pawn 配置协作。
3. [Your First Game in Unreal Engine 5](https://dev.epicgames.com/community/learning/tutorials/e2V/your-first-game-in-unreal-engine-5) — 官方完整项目实战视频，适合后续进编辑器时对照结构动手。
4. [Unreal Engine 官方 YouTube：Gameplay Framework 专题](https://www.youtube.com/@UnrealEngine/search?query=Gameplay%20Framework) — 优先看 *Understanding Unreal Engine Gameplay Framework*（Switching to Unreal 系列）与 *Developing a C++ Gameplay Framework with Tom Looman*（Inside Unreal）。

**官方文档（随手查字典）**
- [Gameplay Framework Quick Reference](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-quick-reference-in-unreal-engine)
- [Player Controllers](https://dev.epicgames.com/documentation/en-us/unreal-engine/player-controllers-in-unreal-engine) · [Controllers (Possess)](https://dev.epicgames.com/documentation/en-us/unreal-engine/controllers) · [Pawn](https://dev.epicgames.com/documentation/en-us/unreal-engine/pawn)

---

## 六、3 道快准狠实战自测

**1. 快速归类**：下面 5 项分别归哪个类？（`GameInstance` / `GameMode` / `GameState` / `PlayerController` / `Character`）
- (a) 第一关带到第二关的总金币；(b) 角色当前是否浮空；(c) 本关“60 秒内击杀 Boss”胜负判定；(d) 屏幕顶部同步给全队看的剩余倒计时；(e) 按 Tab 打开背包并显示鼠标指针。

<details>
<summary>展开解析</summary>

(a) `GameInstance`（跨关不灭）；(b) `Character`（肉身瞬时状态）；(c) `GameMode`（单关规则，仅服务器）；(d) `GameState`（公开同步记分牌，供客户端 UI 读取）；(e) `PlayerController`（玩家操作与 UI，角色死亡也不受影响）。

</details>

**2. 观战模式设计**：角色死亡后 3 秒内，想让玩家视角自由飞行观战，3 秒后自动切回复活的新角色。最干净的做法是什么？

<details>
<summary>展开解析</summary>

准备一个只能飞、无碰撞的观战 Pawn（UE 内置了 `SpectatorPawn`）。角色死后，`GameMode` 生成 `SpectatorPawn` 并让原 `PlayerController` `Possess` 它；3 秒后 `GameMode` 生成新 `Character`，让 `PlayerController` 切回去 `Possess` 新角色并销毁观战 Pawn。全程零 `if/else` 污染角色蓝图。

</details>

**3. 为什么不把所有数据都丢进 `GameInstance` 一劳永逸？**

<details>
<summary>展开解析</summary>

两条铁律：(1) **数据该活多久，就放活多久的对象上**——把“本关杀怪数”塞进 `GameInstance`，进第二关没清零会直接误判通关；(2) 全塞进去会把 `GameInstance` 养成人人不敢动的超级上帝类（后续 Day 009 会学用 UE5 `Subsystem` 优雅拆分全局逻辑）。

</details>

---

## 明日预告（Day 002）
刚搭好类骨架，明天直接捅破 UE 新手最大的隐形性能炸弹——**硬引用 vs 软引用与引用链雪崩**：为什么你只在主角蓝图里随便连了一个 Boss 变量，游戏加载内存就直接暴涨 2GB？
