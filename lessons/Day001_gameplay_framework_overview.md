# Day 001：UE5 玩法框架全景 —— GameInstance / World / GameMode / PlayerController / Pawn 为什么这样分层？

> **所属体系**：第一层（玩法框架与蓝图筑基）· 阶段 1（引擎世界观与玩法框架）· **第 1 / 90 天**
> **前置课程**：无（零基础第一课，搭建整座 UE5 冰山最核心的认知骨架）
> **学习目标**：在打开 UE5 编辑器写第一行逻辑之前，彻底搞懂 UE 把一个游戏拆成哪些核心类、它们的生死边界在哪里、**Epic 为什么执意这样设计**，从而彻底告别“代码不知道写在哪儿”和“切关/死亡就出 Bug”。

---

## 一、先建立全局坐标：为什么第一课不教“怎么建蓝图节点”？

很多零基础同学学 UE5 的第一周，会在编辑器里照着教程连出一堆节点：让方块动起来、让角色跳起来、让屏幕弹出文字。但只要自己一上手做稍微复杂一点的功能，立刻就会卡死在四个灵魂拷问上：

1. “我第一关捡了 50 个金币，进入第二关怎么变 0 了？”
2. “我的主角被怪打死销毁后，怎么连复活按钮和 ESC 菜单都按不出来了？”
3. “我想让主角上车开坦克，是不是得在主角蓝图里写满 `if (在车里)` 的分支？”
4. “以后想改成双人联机，怎么发现别人完全看不到我的分数？”

这些问题的根源都不是“节点记不住”，而是**没有先理解 UE5 的顶层秩序——Gameplay Framework（玩法框架）**。

在 Unity 等自由度极高的引擎里，一切几乎都是空白的 `GameObject + Script`，怎么分层全靠团队自己发明；而 **Unreal Engine 诞生于《虚幻竞技场》（Unreal Tournament）这类大型 3D 联机射击游戏，Epic 提前把 20 多年商业大作沉淀下来的最佳实践，焊死成了一套标准骨架**。读懂这套骨架，后面 89 天的动画、AI、GAS、联机、性能优化全部都能严丝合缝地卡进正确位置。

---

## 二、核心概念与引擎内部机制（图文详解）

### 1. 一张图看懂三层生命周期与 8 大核心类

请先仔细看下面这张全景图——它按**生命周期（什么时候出生、什么时候死亡）**把 UE 游戏世界严格切成了三层：

![UE5 Gameplay Framework 三层生命周期与核心类协作全景图](../assets/day001_framework_layers.svg)

我们可以用**「拍一场大型连续剧」**来把每个抽象的英文类名翻译成人话：

| 核心类（C++ 底层名） | 人话比喻 | 生命周期边界 | 核心职责与典型归属 |
| :--- | :--- | :--- | :--- |
| **`GameInstance`** (`UGameInstance`) | **跨关卡总制片人** | 游戏启动创建 → **关闭程序才销毁**（切关不灭） | 跨关卡总金币、全局背包、音量/画质设置、存档管理器、联机房间会话 |
| **`World / Level`** (`UWorld`) | **当前片场与舞台** | 加载地图创建 → `Open Level` 切关时**整体重建** | 承载当前关卡的地形、灯光、物理世界和所有场景里的 Actor |
| **`GameMode`** (`AGameModeBase`) | **本关规则裁判** | 随当前关卡生灭（**联机时仅存在于服务器**） | 规定本关默认角色/控制器/HUD、玩家出生与复活、胜负条件、刷怪节奏 |
| **`GameState` & `PlayerState`** | **公开记分牌 & 个人档案** | 随当前关卡生灭（自动同步给所有客户端） | `GameState` 存全场倒计时/剩余敌人；`PlayerState` 存个人得分/击杀/名字 |
| **`PlayerController`** (`APlayerController`) | **玩家灵魂 / 大脑** | 当前关卡内常驻（**角色死亡它不死**） | 接收键盘/鼠标/手柄输入、管理鼠标显隐、镜头、创建 UI、**附身（Possess）肉身** |
| **`Pawn` / `Character`** (`APawn` / `ACharacter`) | **可操控肉身** | 随时 `Spawn` 生成 / `Destroy` 销毁 | 实体在世界中的位置、碰撞、移动、动画；`Character` 是自带胶囊体+骨骼+移动组件的人形特化类 |
| **`Actor` + `Component`** | **万物空壳 + 功能插件** | 随时生成与销毁 | 场景里的一切（门、金币、子弹、陷阱）都是 Actor，靠拼装组件获得外形和能力 |
| **`UMG Widget`** (`UUserWidget`) | **屏幕 HUD / 菜单** | 按需创建与移除（仅存在于客户端屏幕） | 血条、准星、背包、暂停菜单、结算面板 |

### 2. 类继承血缘图：别把 Actor、Pawn、Character 混为一谈

很多新手分不清 `Actor`、`Pawn`、`Character` 到底是谁包含谁。在 UE 引擎底层，它们是一条非常干净的**单继承链**：

```mermaid
flowchart LR
    UObj["UObject (万物基类: 反射、序列化与 GC)"]
    Actor["AActor (可放进三维世界、可挂组件)"]
    Pawn["APawn (可被 Controller 附身接收控制)"]
    Char["ACharacter (人形特化: 胶囊体 + 骨骼 + CharacterMovement)"]
    PC["APlayerController (玩家大脑)"]
    AIC["AAIController (AI 大脑)"]
    GI["UGameInstance (跨关卡总管: 不在三维场景里)"]

    UObj --> GI
    UObj --> Actor
    Actor --> Pawn
    Pawn --> Char
    Actor --> PC
    Actor --> AIC
```

> **一个极易忽略的真相**：注意看左上方！`UGameInstance` 直接继承自 `UObject`，**它不是 `Actor`**——因为它不占据三维世界里的坐标 `(X, Y, Z)`，它凌驾于所有关卡（`World`）之上。而 `PlayerController` 和 `GameMode` 虽然你看不见它们的模型，但它们继承自 `AActor`，所以它们是活在当前 `World` 里的（切关会跟着 `World` 一起销毁）。

### 3. 切关与死亡时序：谁死了？谁还活着？

用时序图看清两个最关键的瞬间——**「角色战死复活」**与**「通关切换下一关」**：

```mermaid
sequenceDiagram
    participant GI as GameInstance
    participant GM as GameMode
    participant PC as PlayerController
    participant C1 as Character_旧肉身
    participant C2 as Character_新肉身

    Note over GI,C1: 场景 1: 战斗中角色血量归零
    C1->>GM: 通知本关裁判: 我阵亡了
    GM->>C1: Destroy 销毁旧肉身
    Note over PC: PlayerController 依然存活! 可弹复活 UI / 切观战镜头
    GM->>C2: 倒计时 3 秒后在出生点 Spawn 新肉身
    GM->>PC: 调用 Possess 附身到新肉身
    PC->>C2: 玩家立刻恢复操控!

    Note over GI,C2: 场景 2: 执行 Open Level 进入第二关
    Note over GM,C2: 旧 World 的 GameMode / PC / Character 全部销毁!
    Note over GI: 唯有 GameInstance 纹丝不动, 跨关金币安全保留!
```

---

## 三、为什么 UE 要这样设计？（Design Rationale & 架构权衡）

学习引擎绝不能只背“它规定如此”，必须追问：**Epic 的顶尖架构师为什么宁愿让新手多学 8 个概念，也要死守这套分层？**

![为什么 UE 要把游戏拆成这么多类？朴素方案 vs UE5 分层架构对比](../assets/day001_why_separate_comparison.svg)

### 设计动机 1：把“易碎的物理实体”与“持久的逻辑身份”彻底隔离
游戏世界里的物理实体（角色、载具、门、子弹）天生就是**高频率生灭、极其易碎**的：角色会掉下悬崖销毁、会被炸成布娃娃、会被传送卸载。
- 如果把“玩家输入总管”“鼠标状态”“复活计时器”“UI 管理器”绑在易碎的肉身上，肉身一死整个游戏控制权就跟着殉葬。
- 把 `PlayerController` 抽离成“永生灵魂”，肉身想怎么死、怎么换、怎么销毁重组，玩家与引擎的通信通道始终稳如泰山。

### 设计动机 2：一套大脑控制任意形态，且玩家与 AI 共享同一套肉身！
观察上面的继承图你会发现：`PlayerController` 和 `AIController` 同属 `AController` 家族，它们都能调用完全相同的 `Possess(APawn*)`！
- **玩家切载具**：走路 → 开坦克 → 操控无人机 → 死亡后自由观战，不需要在角色里塞一堆 `if/else` 布尔开关，只要 `Unpossess` 旧肉身、`Possess` 新肉身，每种肉身只管好自己怎么动，代码干净度提升十倍。
- **接管 AI / 联机托管**：一款游戏里的角色（比如《GTA》或战术小队游戏），平时由 `AIController` 附身自动战斗，玩家一键就能踢掉 `AIController`、用 `PlayerController` 附身接管它——**肉身蓝图一行代码都不用改！**

### 设计动机 3：刻在基因里的多人联机权威与反作弊设计
这是 UE 区别于很多轻量化引擎最深刻的地方：**即使你今天在做单机游戏，UE 的框架也在默默按“C/S 联机权威模型”替你铺路。**
- **为什么要拆 `GameMode` 和 `GameState`？**
  - `GameMode` 存放裁判裁决逻辑（胜负判定、刷怪算法、掉落概率），联机时**只存在于服务器内存**，客户端根本拿不到它——外挂就算反编译客户端也改不了裁判逻辑！
  - 但客户端的屏幕上需要显示“当前 3:2、还剩 45 秒”啊！所以 UE 拆出了 `GameState`（全场公开记分牌）和 `PlayerState`（玩家公开档案），由服务器写入、自动同步给所有客户端只读展示。
- **这就是“安全逻辑”与“公开状态”的物理级隔离。**

### 设计动机 4：大型团队并行协作（程序 / 策划 / 关卡美术互不打架）
在 50 人以上的商业团队中：
- 关卡设计师做“主菜单地图”和“Boss 战地图”时，不需要写代码，只需在地图的 **World Settings（世界场景设置）** 里把 `GameMode Override` 下拉框从 `GM_MainMenu` 换成 `GM_BossBattle`，整套规则、默认角色、UI 方案一键替换！
- 策划改数值配 `GameMode` 或 `DataAsset`，角色程序员改 `Character`，UI 同学改 `PlayerController + UMG`，大家改的不是同一个文件，极大减少了二进制资产（`.uasset`）的团队冲突。

### 架构权衡（Trade-offs）：这套设计的“代价”是什么？
任何伟大架构都不是免费的：
- **代价**：上手门槛高（做个最简单的贪吃蛇也要面对 GameMode/PC/Pawn 一堆概念），极小型 2D Demo 会觉得有点“杀鸡用牛刀”。
- **收益**：一旦项目超过 3 个关卡、5 种玩法交互或涉及联机/多人协作，这套框架会为你省下成百上千小时的重构灾难——这也是为什么大中型商业团队高度信赖 UE 的核心原因。

---

## 四、实战推演：蓝图执行流 + 对应 C++ 底层视角

即使你现在还没打开编辑器，跟着下面这段推演，你也能彻底看清 **点击编辑器 Play（PIE）那一毫秒起，UE 引擎内部发生了什么**。

### 场景推演：游戏启动 → 角色死亡 → 3 秒后自动重生并重新附身

#### 1. 启动瞬间（引擎自动执行，无需你手写）
```text
[引擎启动]
  ├─ 1. 创建全局唯一的 UGameInstance（若尚未创建）
  ├─ 2. 加载当前地图 UWorld，读取 World Settings 中配置的 GameMode（例如 GM_Dungeon）
  ├─ 3. GM_Dungeon 自动生成：
  │     ├─ GameState (GS_Dungeon)
  │     ├─ PlayerController (PC_Player) + 对应的 PlayerState (PS_Player)
  │     └─ 在地图 PlayerStart 出生点生成 DefaultPawn (BP_HeroCharacter)
  └─ 4. GM_Dungeon 调用 PC_Player->Possess(BP_HeroCharacter)
        └─ 触发各 Actor 的 Event BeginPlay，游戏正式开始！
```

#### 2. 战斗中角色死亡并重生的蓝图逻辑流（规范分工版）

- **在肉身 `BP_HeroCharacter` 里（只管自己血量归零和上报）**：
  ```text
  [Event AnyDamage]
     ──► CurrentHP = Clamp(CurrentHP - Damage, 0, MaxHP)
     ──► [Branch: CurrentHP <= 0 ?]
           ├─ True ──► Get Controller (拿到附身自己的 PC_Player)
           │      ──► Get Auth GameMode ──► Cast to GM_Dungeon
           │      ──► 调用自定义事件: GM_Dungeon.RequestRespawn(DeadController = PC_Player)
           │      ──► Destroy Actor (销毁自己这个旧肉身)
           └─ False ──► 广播事件 OnHealthChanged(CurrentHP) 通知 UI 刷新血条
  ```

- **在裁判 `GM_Dungeon` 里（负责延迟与重新生成，因为裁判不会随肉身一起死）**：
  ```text
  [Custom Event: RequestRespawn (输入: AController* DeadController)]
     ──► [Delay: 3.0 Seconds]  (安全！裁判一直活着，倒计时绝不会中断)
     ──► Find Player Start (找到地图里的安全出生点 Transform)
     ──► SpawnActor BP_HeroCharacter (在该位置生成全新满血肉身 NewHero)
     ──► DeadController ──► Possess (InPawn = NewHero)
  ```

#### 3. 对应 C++ 底层视角（提前建立源码直觉）
你在蓝图里拖出的每一个核心节点，底层都直接对应 UE 源码里的标准类与方法：
```cpp
// 1. 获取跨关卡总管（任何能拿到 World 的地方都能查）
UMyGameInstance* GI = GetWorld()->GetGameInstance<UMyGameInstance>();

// 2. 在 GameMode（仅服务端）中重生并让原 PlayerController 重新附身
void AMyGameMode::RequestRespawn(AController* DeadController)
{
    if (!DeadController) return;

    // UE 内置的标准重生流程：自动寻找 PlayerStart、Spawn DefaultPawn 并调用 Possess
    RestartPlayer(DeadController);
}
```
> 看到了吗？UE 的 `AGameModeBase` 甚至已经内置了 `RestartPlayer(AController*)` 这个官方方法——正因为引擎早就料到“角色死了灵魂还在，需要裁判按出生点重新发一个肉身并附身”！

---

## 五、高频新手踩坑清单（必读避雷）

| 踩坑现象 | 底层根因 | 商业级正确解法 |
| :--- | :--- | :--- |
| **坑 1：切关后金币、装备、设置全部清零** | 把数据存在了 `BP_HeroCharacter` 或 `GameMode` 中，执行 `Open Level` 时旧 `World` 连同里面所有 `Actor` 全部销毁。 | 凡是需要跨关卡存活的数据，统一放进 **`GameInstance`**（或阶段 3 将学的 `GameInstanceSubsystem`）中，必要时同步落盘到 `SaveGame`。 |
| **坑 2：角色死后调用 `Delay 3秒` 复活，结果永远不复活** | 紧接着 `Delay` 后面或同时调用了 `Destroy Actor` 销毁了角色自己；Actor 一销毁，挂载在它身上的所有延迟任务和定时器瞬间终止！ | 肉身只负责发出“我死了”的通知，把延迟重生逻辑交给关卡内常驻的 **`GameMode`** 或 **`PlayerController`** 来执行。 |
| **坑 3：在 Widget/角色里调用 `GetGameMode`，一开联机客户端全报空指针（Accessed None）** | 联机架构下 `GameMode` **只存在于服务器**，客户端根本没有 `GameMode` 实例。 | 客户端要读取全局比赛状态（时间、比分），统一从 **`GameState`** 或 **`PlayerState`** 读取；要修改规则状态，发请求给服务器由 `GameMode` 执行。 |
| **坑 4：混淆“蓝图资产（Class）”与“场景物体（Instance）”** | 内容浏览器里的 `BP_Enemy` 是**设计图纸（Class）**，拖进场景的 10 个怪是 10 个独立**实例（Instance）**。在运行中修改图纸不会直接改已生成的单个实例，销毁第 3 个怪也不会删掉图纸。 | 修改全品类默认属性改 Class（蓝图默认值）；修改单个物体（如 3 号怪扣血）必须拿到该实例的 **Object Reference（对象引用）**。 |

---

## 六、官方视频与权威文档精读指引

以下资源均为 **Epic Games 官方学习平台与官方 YouTube 频道** 的真实权威内容，建议按顺序配合本课精读：

### 1. 官方视频课程与演讲
1. **Epic Games 官方零基础完整视频学习路径 —— BeginPlay**
   - 链接：[BeginPlay Learning Path (Epic Developer Community)](https://dev.epicgames.com/community/learning/learning-path/vP8/beginplay)
   - **观看重点**：这是 Epic 官方为纯新手打造的权威视频路径，建议先看开篇的引擎概览与 **Gameplay** 章节，建立对 World、Actor、Framework 的官方第一印象。
2. **Epic Games 官方蓝图与玩法框架系统视频课 —— Blueprints and Gameplay for Game Designers**
   - 链接：[Blueprints and Gameplay for Game Designers (Epic Official Course)](https://dev.epicgames.com/community/learning/courses/4J/blueprints-and-gameplay-for-game-designers)
   - **观看重点**：重点看前两章关于 GameMode、PlayerController、Pawn 如何协同配置一个完整玩法的演示，与本课图谱相互印证。
3. **Epic Games 官方完整项目实操视频 —— Your First Game in Unreal Engine 5**
   - 链接：[Your First Game in Unreal Engine 5 (Epic Official Tutorial)](https://dev.epicgames.com/community/learning/tutorials/e2V/your-first-game-in-unreal-engine-5)
   - **观看重点**：当你准备好后续打开编辑器时，这是官方最经典的端到端视频入门参考，现在可先看目录结构了解标准项目是如何组织 GameMode 和角色的。
4. **Unreal Engine 官方 YouTube 频道（`@UnrealEngine`）深度技术演讲**
   - 链接：[Unreal Engine Official YouTube — Gameplay Framework 专题检索](https://www.youtube.com/@UnrealEngine/search?query=Gameplay%20Framework)
   - **重点推荐检索列表中的两场官方演讲**：
     - *Switching to Unreal | Understanding Unreal Engine Gameplay Framework*（清晰拆解核心类层级与职责）
     - *Developing a C++ Gameplay Framework with Tom Looman | Inside Unreal*（进阶视野，看懂这套框架如何从蓝图平滑延伸到商业 C++）

### 2. 官方权威架构文档（随时当字典查阅）
- **必收藏总表**：[Gameplay Framework Quick Reference in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-quick-reference-in-unreal-engine)
- **灵魂控制器文档**：[Player Controllers in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/player-controllers-in-unreal-engine)
- **附身机制文档**：[Controllers in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/controllers)
- **肉身基类文档**：[Pawn in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/pawn)

---

## 七、分层课后练习题与自检解析

请合上上文，先独立思考并写下你的答案，再点击下方折叠区核对参考解析！

### 题 1（基础 · 数据归属判断）
假设你在开发一款 3 关制动作闯关游戏，以下 5 份数据/逻辑分别应该放进哪个核心类？（候选：`GameInstance` / `GameMode` / `GameState` / `PlayerController` / `Character`）
- **(A)** 玩家在第 1 关存下来、进入第 2 关继续使用的“总金币数”与“已解锁武器清单”
- **(B)** 角色当前是否正在空中跳跃、当前奔跑速度
- **(C)** 本关“击杀 10 个敌人即胜利”的规则判定与刷新下一波怪物的逻辑
- **(D)** 屏幕正上方显示给所有玩家看的“当前剩余敌人数量：4 / 10”数据来源
- **(E)** 玩家按 `ESC` 键打开暂停界面并显示鼠标指针

<details>
<summary>点击展开题 1 参考解析</summary>

- **(A) `GameInstance`**：只有它跨越 `Open Level` 切换关卡而不销毁，是跨关数据的天然归宿。
- **(B) `Character`**：属于当前物理肉身的瞬时运动状态，肉身销毁这些状态本来就该一起清空。
- **(C) `GameMode`**：属于本关独有的“规则裁判”逻辑，只管当前地图，且联机时必须留在服务器防作弊。
- **(D) `GameState`**：`GameMode` 算完剩余敌人数后同步写入 `GameState`，让所有客户端 UI 安全读取（切忌让客户端 UI 直接找 `GameMode` 要数据！）。
- **(E) `PlayerController`**：属于真实玩家的交互意愿、输入模式切换与 UI 控制，即使角色暂时死了或切了载具，按 `ESC` 暂停依然必须有效。

</details>

---

### 题 2（中级 · 排错分析）
某新手做了一个单人射击 Demo，在 `BP_PlayerCharacter` 里写了一段死亡逻辑：
`血量 <= 0` → `播放死亡粒子特效` → `Destroy Actor (Self)` → `Delay 3 秒` → `SpawnActor BP_PlayerCharacter` → `Possess`。
结果实际测试时，角色死掉消失后，等了一分钟也没有复活！请指出**两个致命问题**并给出正确架构。

<details>
<summary>点击展开题 2 参考解析</summary>

1. **致命问题 1（生命周期自杀）**：`Destroy Actor (Self)` 执行后，当前 `BP_PlayerCharacter` 实例立刻被标记销毁，挂载在它身上的 `Delay 3 秒` 及后续所有节点根本不会被执行！
2. **致命问题 2（职责越界）**：“出生与复活规则”属于本关裁判（`GameMode`），不应由即将死掉的肉身自己包办。
3. **正确解法**：在销毁自己之前，先通过 `Get Controller` 取出当前操控自己的 `PlayerController`，调用 `GameMode` 上的 `RequestRespawn(PlayerController)`，然后肉身安心 `Destroy Actor`。由一直活着的 `GameMode` 等待 3 秒后在 `PlayerStart` 生成新角色，并命令原来的 `PlayerController` 执行 `Possess` 重新附身。

</details>

---

### 题 3（中级 · 架构设计）
你想做一个开放世界游戏：玩家可以步行探索、按下 `F` 坐进跑车飙车、按下 `T` 放出侦察无人机在天上飞，且无人机电量耗尽炸毁时，视角自动切回原地站着的人类主角。
请简述用 UE Gameplay Framework 怎么组织这套切换流程（说明哪些类保持不变、谁执行什么操作）。

<details>
<summary>点击展开题 3 参考解析</summary>

- **始终不变的核心**：`PlayerController`（玩家灵魂）全程只有一个，不销毁、不重建。
- **三个独立肉身类**：人类主角（`ACharacter`）、跑车（`APawn` 子类）、无人机（`APawn` 子类），三者各自封装自己的物理移动方式，互相零 `if/else` 污染。
- **切换流程**：
  1. 上车时：`PlayerController` 记录下人类主角的引用（把主角隐藏或塞进驾驶座），调用 `Possess(跑车)`，并切换输入映射（后续 Day 20 会学 Enhanced Input IMC）。
  2. 放无人机时：在天空 `Spawn` 一架无人机，`PlayerController` 保存原主角引用，调用 `Possess(无人机)`。
  3. 无人机炸毁前：通知 `PlayerController` 先 `Possess(原人类主角)`，再销毁无人机实例——玩家无缝回到主角身上，丝滑无卡顿！

</details>

---

### 题 4（概念辨析 · 类与实例）
你在内容浏览器里创建了 `BP_HealthPotion`（回血药水蓝图），在关卡里摆放了 15 瓶药水。玩家喝掉 5 号药水触发 `Destroy Actor` 后：
1. 其余 14 瓶药水会受影响吗？
2. 如果你修改了 1 号药水实例的“回血量”变量（设为 100），内容浏览器里的 `BP_HealthPotion` 默认值（设为 30）会变吗？

<details>
<summary>点击展开题 4 参考解析</summary>

1. **不会受影响**。`BP_HealthPotion` 是类（模板/图纸），场景里的 15 瓶药水是 15 个在内存中彼此独立的实例（Instance），销毁 5 号实例只释放 5 号实例的内存。
2. **不会改变**。修改单个场景实例的暴露属性只会覆盖该实例自己的值，不会反向修改蓝图类（Class Default Object, CDO）的默认值；反过来，修改蓝图默认值则会影响所有未单独覆盖该属性的实例以及之后新生成的实例。

</details>

---

### 题 5（进阶思考 · 埋下 Day 003 / Day 074 伏笔）
为什么说 `GameInstance` 并不是 `Actor`，而 `GameMode` 和 `PlayerController` 却是 `Actor`？这跟它们是否受 `World`（关卡）管辖有什么关系？

<details>
<summary>点击展开题 5 参考解析</summary>

- 在 UE 中，`AActor` 的本质定义是 **“隶属于某个 `UWorld`（关卡世界）的对象”**，它的诞生、Tick、网络复制（Replication）和销毁全部由所属的 `UWorld` 统一驱动。因此 `GameMode`、`GameState`、`PlayerController` 继承自 `AActor`，既享受了关卡内完整的生命周期管理与网络同步设施，也意味着**切换 `UWorld` 时它们必然随之销毁**。
- 而 `UGameInstance` 的使命正是**超越单个 `UWorld`**、管理整个游戏进程的连续性，所以它直接继承自 `UObject`，由引擎顶层 `UGameEngine` 直接持有，完全不受单个关卡切换的影响。

</details>

---

### 明日预告（Day 002）
明天早上 07:00，我们将深入放大今天最精妙的设计——**《灵魂与肉身分离的奥秘：PlayerController、AIController 与 Possess 附身机制深挖》**，彻底搞懂输入路由优先级、角色与 AI 如何无缝互换控制权，以及多控制器场景的底层机制！
