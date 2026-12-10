# Day 001：玩法框架一次吃透 —— 生命周期分层、Possess 控制链与 UE 底层对象树

> 第一层 · 阶段 1 · **第 1 / 45 天**
> **30 秒核心结论**：UE5 强制把游戏切成三层——**跨关不灭的 `GameInstance`**、**管单关规则与玩家意志的 `GameMode / GameState / PlayerController`**、**随时生灭的实体 `Pawn / Character / Actor`**。别嫌它啰嗦，Epic 这样拆只为死守两条底线：**别让“易碎的肉身”拖死“持久的身份和规则”**，以及**从第一天就把联机防作弊的墙砌好**。

---

## 一、先看全貌（整套类比只用《英雄联盟》）

![UE5 Gameplay Framework 三层生命周期与协作全景](../assets/day001_framework_layers.svg)

| 核心类 | LOL 对应物 | 活多久 | 归它管的事 |
| :--- | :--- | :--- | :--- |
| **`GameInstance`** | 游戏客户端进程 | 启动 → 退出（**切关不灭**） | 跨关金币、全局背包、音量设置、存档入口（注：只活在内存里，关游戏清空，和 LOL 云端账号不同） |
| **`GameMode`** | 游戏模式（峡谷/大乱斗） | 当前关卡（**仅服务器有**） | 胜负裁决、刷怪、复活倒计时、规定本关默认角色与控制器 |
| **`GameState` / `PlayerState`** | 全场记分板 / 个人战绩板 | 当前关卡（**同步给所有人**） | 剩余时间、人头比、玩家名字与分数，专门给客户端 UI 读 |
| **`PlayerController`** | 坐在电脑前的你 | 当前关卡（**英雄死了它还在**） | 键鼠手柄输入、鼠标显隐、菜单 UI、**`Possess` 附身控制身体** |
| **`Pawn` / `Character`** | 你这局操控的英雄 | 随时 `Spawn` / `Destroy` | 位置、碰撞、移动、血量（`Character` 是自带胶囊体+骨骼+移动组件的人形特化版） |
| **`Actor` + `Component`** | 地图上的野怪/防御塔/道具 | 随时生成 / 销毁 | 放进世界里的空壳 + 可插拔功能组件 |

---

## 二、为什么 UE 非要拆成这样？（Alex Forsythe 架构视角）

新手最常吐槽：“Unity 一个脚本挂上去就能跑，UE 干嘛搞出七八个类折磨我？” 看下面四个你迟早要撞的墙，就知道不拆会多惨：

![一个勇者类是如何被四个问题拆成标准框架的](../assets/day001_story_evolution.svg)

### 1. 灵魂与肉身分离：`PlayerController` vs `Pawn`
- **翻车现场**：把按键、菜单和复活逻辑全塞进主角蓝图，主角血条归零顺手一 `DestroyActor`——挂载在它身上的按键监听和 `Delay 3秒` 瞬间跟着蒸发。**指望一个已经销毁的角色等 3 秒复活自己，等于让火化完的人定个闹钟爬起来签字。**
- **UE 解法**：把“真实玩家的意志”抽给 `PlayerController`，把“物理肉身”留给 `Pawn`，中间用 **`Possess(Pawn)`** 像插 U 盘一样动态挂载。
- **顺带白嫖的三个大招**：
  1. **死了也不变砖**：英雄灰屏了，你依然能按 ESC 开菜单、逛商店、切观战镜头。
  2. **零 `if/else` 换载具**：走路 → 开坦克 → 飞无人机，只要 `UnPossess(人)` → `Possess(坦克)`，每个载具只管自己怎么开，互不污染。
  3. **玩家和 AI 共享同一具身体**：`PlayerController` 和 `AIController` 都是 `AController` 的亲兄弟，调用的 `Possess` 接口一模一样。LOL 掉线系统托管、战术游戏一键接管队友，**肉身代码一行不用改**。

### 2. 裁判与记分牌分离：`GameMode` vs `GameState / PlayerState`
- **翻车现场**：单机时把“杀 10 只怪算赢”和“UI 显示当前杀了几只”全塞在一起，等以后想加个双人联机，客户端手里捏着胜负逻辑，外挂改个内存就能直接判自己赢。
- **UE 解法**：裁决权锁死在 `GameMode`，公开数据拆到 `GameState`（全场）和 `PlayerState`（个人）。
- **设计真相**：UE 脱胎于《虚幻竞技场》这类多人联机 FPS。联机环境下，**`GameMode` 压根不存在于客户端**（客户端调 `GetGameMode` 必返空），规则永远只在服务器运行；服务器把能公开的比分写进 `GameState / PlayerState`，引擎自动同步给全员屏幕显示。
- **免费附赠（策划/美术零代码切模式）**：主菜单地图和 Boss 战地图只需在地图的 `World Settings → GameMode Override` 改一个下拉框，整套规则、出生角色和界面瞬间切换。

### 3. 这套架构的真实代价（别只听好话）
前期确实重。写个极简推箱子 Demo 也要面对 GameMode / PC / Pawn 一套流程，不如 Unity 起步轻快。但项目一旦超过 3 张地图、几种载具/状态，或者多人协作/联机，Unity 团队迟早要自己手写一套类似的管理层，而 UE 只是逼你在第 1 天先付了这笔“架构首付”。

---

## 三、引擎底层透视（大钊 InsideUE 视角：为什么 `GameInstance` 切关不死？）

不要靠死记硬背去记“谁切关会死、谁不会死”，看一眼 **UE 底层世界持有树**，原理瞬间透明：

```mermaid
flowchart LR
    Engine["UGameEngine (引擎本体)"] --> GI["UGameInstance (直接继承 UObject, 不属任何关卡)"]
    Engine --> WC["FWorldContext (世界上下文)"]
    WC --> World["UWorld (当前关卡世界, Open Level 时整棵重建)"]
    World --> GM["AGameModeBase (Actor)"]
    World --> GS["AGameStateBase / APlayerState (Actor)"]
    World --> PC["APlayerController / AAIController (Actor)"]
    World --> Level["ULevel (地图里所有普通 Actor / Pawn / Character)"]
```

- **看懂一条铁律就够了**：在 UE 源码里，**`AActor` 的本质就是“挂在某个 `UWorld` 下面讨生活的对象”**。`GameMode`、`GameState`、`PlayerController` 即使在场景里看不见模型，它们都继承自 `AActor`，所以执行 `Open Level` 拆掉旧 `UWorld` 时，它们一个都跑不掉。
- **`UGameInstance` 根本不是 `Actor`**：它直接继承自 `UObject`，挂在顶层 `UGameEngine` 身上，压根不住在任何关卡里——所以切关对它毫发无伤。

---

## 四、引擎实际怎么跑？（启动与复活标准流）

```mermaid
sequenceDiagram
    participant E as UGameEngine
    participant GM as GameMode (裁判)
    participant PC as PlayerController (灵魂)
    participant H1 as 旧 Character
    participant H2 as 新 Character

    E->>GM: 1. 读关卡 World Settings 创建 GameMode
    GM->>PC: 2. 生成 PlayerController + PlayerState
    GM->>H1: 3. 在 PlayerStart 生成默认 Character
    GM->>PC: 4. 调用 Possess 绑定控制权
    Note over PC,H1: 战斗中... H1 血量归零
    H1->>GM: 5. 把 GetController() 传给裁判请求复活
    H1->>H1: 6. Destroy 销毁自己
    Note over PC: PC 稳稳活着，此时可弹复活 UI 或切观战
    GM->>H2: 7. Delay 3 秒后生成新 Character
    GM->>PC: 8. Possess 新肉身，瞬间恢复操控
```

**蓝图关键步骤**：
1. **肉身（`BP_Hero`）**：`Event AnyDamage` 扣血 → `HP <= 0` → `Get Controller` → 调用 `GameMode.RequestRespawn(Controller)` → `Destroy Actor`。
2. **裁判（`GM_Battle`）**：收到 `RequestRespawn` → `Delay 3.0s` → `Find Player Start` → `SpawnActor` → 对传入的 Controller 调 `Possess`。

**一眼看源码（C++ 入口）**：UE 直接在 `AGameModeBase` 里内置了标准复活入口，证明复活天生归裁判管：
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

---

## 五、4 条必记避坑铁律

1. **切关金币清零**：存在了 `Character` 或 `GameMode` 上，切关随 `UWorld` 一起被扫地出门 → 跨关数据存 `GameInstance`（关游戏不丢则再落盘到 Day 026 的 `SaveGame`）。
2. **复活 Delay 失效**：把 `Delay` 写在刚调用 `DestroyActor` 的角色身上 → Actor 销毁会立刻斩断其上所有延迟节点，定时重生必须写在 `GameMode` 或 `PlayerController`。
3. **客户端调 `GetGameMode` 报空**：联机时客户端压根没有 `GameMode` → UI 拿比分/时间一律找 `GameState` 或 `PlayerState`。
4. **把图纸当实物改**：内容浏览器里的 `BP_Coin` 是类（图纸），场景里 20 个金币是 20 个独立实例；吃掉 3 号金币只删 3 号实例，改 1 号实例属性也不会污染图纸默认值。

---

## 六、官方视频 + 三位大神精读指引

### Epic 官方资源
1. [BeginPlay 官方零基础学习路径](https://dev.epicgames.com/community/learning/learning-path/vP8/beginplay) — Epic 官方新手入口，建立关卡与框架第一印象。
2. [Blueprints and Gameplay for Game Designers](https://dev.epicgames.com/community/learning/courses/4J/blueprints-and-gameplay-for-game-designers) — 官方蓝图与玩法框架课程，看 GameMode / PC / Pawn 实际配置协作。
3. [Unreal Engine 官方 YouTube：Gameplay Framework 专题](https://www.youtube.com/@UnrealEngine/search?query=Gameplay%20Framework) — 推荐看 *Understanding Unreal Engine Gameplay Framework*（Switching to Unreal）和 Tom Looman 的 *Inside Unreal* 专场。
4. 官方字典文档：[Gameplay Framework Quick Reference](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-quick-reference-in-unreal-engine) · [Player Controllers](https://dev.epicgames.com/documentation/en-us/unreal-engine/player-controllers-in-unreal-engine) · [Controllers](https://dev.epicgames.com/documentation/en-us/unreal-engine/controllers) · [Pawn](https://dev.epicgames.com/documentation/en-us/unreal-engine/pawn)

### 三位标杆老师对应资源（强烈建议收藏频道）
1. **Alex Forsythe**：[YouTube 频道 @AlexForsythe](https://www.youtube.com/@AlexForsythe) — 重点看他的 *Unreal Engine Architecture* 与 *Blueprints vs C++* 系列，极简动画把本课框架讲得极其通透（B站可搜“Alex Forsythe 虚幻架构”看中文字幕）。
2. **大钊（Epic Games 技术专家）**：[《InsideUE4》架构系列参考（知乎）](https://zhuanlan.zhihu.com/p/637380907) 与 [UnrealSpecifiers 源码宏百科（GitHub）](https://github.com/fjz13/UnrealSpecifiers) — 中文圈解剖 `UWorld / GameInstance / Gameplay 框架` 底层源码的最高水准，后续学 C++ 和 GAS 也会反复用到。
3. **PrismaticaDev**：[YouTube 频道 @PrismaticaDev](https://www.youtube.com/@PrismaticaDev) — 后续进入材质、着色器与 Niagara 阶段时的王牌快节奏频道，先提前收藏。

---

## 七、3 道快准狠实战自测

**1. 秒判归属**：下面 5 项分别归谁？（`GameInstance` / `GameMode` / `GameState` / `PlayerController` / `Character`）
(a) 跨关保留的总金币；(b) 角色当前是否浮空；(c) 本关“60 秒内击杀 Boss”胜负判定；(d) 屏幕顶部同步给全队的倒计时；(e) 按 Tab 开背包并切出鼠标光标。

<details>
<summary>展开解析</summary>

(a) `GameInstance`（跨关不灭）；(b) `Character`（肉身瞬时状态）；(c) `GameMode`（规则裁判，仅服务器）；(d) `GameState`（公开同步记分牌，供客户端 UI 读取）；(e) `PlayerController`（玩家操作与 UI，肉身死了它也能响应）。

</details>

**2. 观战模式**：角色死后 3 秒内让玩家在天上自由飞行观战，3 秒后切回新复活的角色。怎么零耦合实现？

<details>
<summary>展开解析</summary>

用 UE 内置的 `SpectatorPawn`（或自建一个无碰撞可飞行的 Pawn）。角色死后，`GameMode` 生成它并让原 `PlayerController` 执行 `Possess`；3 秒后再生成新 `Character`，让 `PlayerController` 改 `Possess` 新角色并销毁观战 Pawn。角色蓝图全程不知道观战模式的存在。

</details>

**3. 为什么不把所有变量全塞进 `GameInstance` 省事？**

<details>
<summary>展开解析</summary>

两条死穴：(1) **数据活多久，就该住在活多久的对象里**——把“本关击杀数”放进 `GameInstance`，进第二关没清零会直接秒判通关；(2) 全塞一起会把 `GameInstance` 养成人人不敢动的超级上帝类（Day 009 我们会学用 UE5 `Subsystem` 优雅拆分全局功能）。

</details>

---

## 明日预告（Day 002）
刚搭好骨架，明天直接拆 UE 新手最容易踩爆内存的暗雷——**Hard Reference vs Soft Reference 与引用链雪崩**：为什么你在主角蓝图里随便拖了一个 Boss 类型变量，一进游戏内存就直接暴涨 2GB？
