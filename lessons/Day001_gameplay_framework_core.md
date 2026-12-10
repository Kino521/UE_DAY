# Day 001：别背概念，先亲手“弄死”主角 —— 一次看穿 UE5 玩法框架

> 第一层 · 阶段 1 · **第 1 / 45 天** · 配套本地交互模拟器：[demos/day001_framework_sim.html](../demos/day001_framework_sim.html)（下载或本地双击直接点着玩）

一句话剧透今天的全部内容：**UE5 把游戏强行拆成 `GameInstance`、`GameMode / GameState`、`PlayerController`、`Pawn / Character`，根本不是为了折磨新手，而是为了保住两条命——“别让易碎的身体拖死玩家和规则”，以及“别让客户端手里攥着能作弊的裁判权”。**

先扫一眼整张地图（全课只用你最熟的《英雄联盟》来类比）：

![UE5 Gameplay Framework 三层生命周期与协作全景](../assets/day001_framework_layers.svg)

---

## 一、凭直觉写主角，5 秒钟原地去世

如果你刚打开 UE5，手肯定比脑子快：建一个 `BP_Hero` 蓝图，WASD 往里塞、按 ESC 开菜单往里塞、血条归零就 `Destroy Actor` 再 `Delay 3 秒` 复活。逻辑顺滑得像德芙，对吧？

点 Play，故意让小怪把主角拍死。主角“啪”一声消失了——然后整个游戏陷入死一般的寂静。3 秒过去了，30 秒过去了，人没复活，连按 ESC 暂停都没反应。

引擎没卡死，它只是太听话了：你刚才亲手把主角销毁了，而你写在它身上的那个 3 秒倒计时和键盘监听，**正背在主角的尸体上一起火化了**。你不能指望一个刚火化完的人，3 秒后自己爬起来签复活协议。

想想打 LOL 的时候：亚索 0-10 死了屏幕变灰，死的是峡谷里那具肉身，坐在电脑前的**你本人**可没死——你照样能拖小地图、逛商店、打字指挥队友。UE 就是把这层窗户纸捅破，硬把“人”一刀切成了两半：

- 坐在屏幕前、永远握着键鼠和菜单的你，叫 **`PlayerController`**（玩家控制器）；
- 场上跑来跑去挨打的那具肉身，叫 **`Pawn`**（人形特化版自带胶囊体、骨骼和强力移动组件，叫 **`Character`**）。

把你的灵魂插到哪具肉身上，就靠一句 **`Possess(Pawn)`（附身）**。这一刀下去，白嫖三个爽到飞起的好处：

1. 主角死了被 `Destroy`，`PlayerController` 稳稳活着，菜单照开、镜头照切观战；
2. 走到一辆坦克旁边按 F，不用在主角蓝图里写满恶心的 `if (我在坦克里)`，直接 `UnPossess(人)` → `Possess(坦克)`，按键立刻开始转炮塔；
3. 更骚的是，AI 也有个亲兄弟叫 **`AIController`**，调的也是同一个 `Possess`。LOL 队友掉线系统托管、战术游戏一键接管 AI 队友，**角色蓝图一行都不用改**——换个大脑插上去就完事了。

---

## 二、那复活谁管？为什么还要拆个 `GameState` 出来？

既然肉身会死，复活倒计时、刷怪、杀够 10 只怪算赢这些“规矩”显然不能放肉身上。UE 给了每张地图一个专职裁判：**`GameMode`**（就像 LOL 的“召唤师峡谷 5v5”和“极地大乱斗”，同一张引擎，换个模式规则全变）。主菜单和 Boss 关甚至不用写代码，直接在地图的 `World Settings → GameMode Override` 换个下拉选项就行。

但新手马上会疑惑：*既然有了 `GameMode` 管规则，干嘛还多造一个 `GameState` 和 `PlayerState`？*

因为 UE 是靠《虚幻竞技场》这种大型联机射击游戏起家的，**反作弊刻在骨子里**。联机的时候，**`GameMode` 压根不会发到玩家的电脑上**——你在客户端蓝图里调 `GetGameMode`，拿到的永远是个冷冰冰的空指针（`None`）。外挂就算把客户端内存翻个底朝天，也碰不到裁判一根毫毛。

可客户端屏幕上总得显示“当前比分 3:1、还剩 45 秒”吧？所以 Epic 把**裁判权**锁死在服务器的 `GameMode`，再把**允许全员围观的公开记分牌**拆成 `GameState`（全场）和 `PlayerState`（个人战绩），服务器算完往牌子上一写，引擎自动同步给所有人看。

![一个勇者类是如何被四个问题拆成标准框架的](../assets/day001_story_evolution.svg)

---

## 三、切到第二关，金币怎么清零了？（大钊 InsideUE 底层视角）

第一关顺顺利利打完，你兴奋地调了一句 `Open Level` 进第二关，低头一看：第一关辛辛苦苦攒的 500 金币直接归零。

为什么？别去死记硬背“谁切关死、谁不死”，直接看穿 **UE 底层源码的对象持有树**，一秒就记一辈子：

```mermaid
flowchart LR
    Engine["UGameEngine (引擎本体)"] --> GI["UGameInstance (直接继承 UObject, 不属任何关卡)"]
    Engine --> WC["FWorldContext"]
    WC --> World["UWorld (当前关卡, Open Level 时连根拆掉重建)"]
    World --> GM["AGameModeBase (Actor)"]
    World --> GS["AGameStateBase / APlayerState (Actor)"]
    World --> PC["APlayerController (Actor)"]
    World --> Level["ULevel (普通 Actor / Pawn / Character)"]
```

在 UE 里，**`AActor` 真正的意思就是“寄宿在某个 `UWorld` 里的生物”**。`GameMode`、`GameState`、`PlayerController` 哪怕你在地图里看不见模型，它们骨子里全都是 `AActor`。一调 `Open Level`，旧 `UWorld` 连锅端，锅里所有 Actor 一个活口不留。

唯有最上面那个 **`UGameInstance`** 根本不是 Actor——它直接继承自 `UObject`，死死抱在引擎本体 `UGameEngine` 大腿上，压根不住在任何关卡里。所以跨关金币、背包、音量设置放它身上，切十张地图也纹丝不动。（唯一要注意它和 LOL 云端账号的区别：它只活在电脑内存里，**关掉整个游戏程序也会清空**，想明天开机还在得靠 Day 026 的 `SaveGame` 写进硬盘。）

> **公平说一句代价**：这套分层前期确实“重”。做个极简 Demo 都要配齐 GameMode / PC / Pawn，远不如 Unity 拖个脚本上场那么随手。但只要你的游戏超过 3 张地图、几种载具，或某天老板突然说“加个双人联机吧”，今天先付的这点架构首付，能救你免于推倒重写。

---

## 四、按下 Play 到死亡复活：引擎真实一秒发生了什么

```mermaid
sequenceDiagram
    participant E as UGameEngine
    participant GM as GameMode (裁判)
    participant PC as PlayerController (灵魂)
    participant H1 as 旧 Character
    participant H2 as 新 Character

    E->>GM: 1. 按关卡配置创建裁判
    GM->>PC: 2. 创建 PlayerController + PlayerState
    GM->>H1: 3. 在出生点 Spawn 默认勇者
    GM->>PC: 4. 调 Possess 把你插进勇者身体
    Note over PC,H1: 战斗中... 勇者血条归零
    H1->>GM: 5. 死前托孤: 把 GetController() 交给裁判
    H1->>H1: 6. Destroy 销毁旧尸体
    Note over PC: 你本人稳稳活着，ESC 菜单照常弹
    GM->>H2: 7. 裁判等 3 秒后生成新勇者
    GM->>PC: 8. 重新 Possess，瞬间满血复活
```

落在蓝图上干净得像两句对话：
1. **勇者 `BP_Hero`（只管临终托孤）**：`Event AnyDamage` 扣血 → `HP <= 0` → `Get Controller` → 通知 `GameMode.RequestRespawn(Controller)` → 安心 `Destroy Actor`。
2. **裁判 `GM_Battle`（稳坐后台发新肉身）**：收到通知 → `Delay 3.0s` → `Find Player Start` → `SpawnActor` → 令原 `Controller` 执行 `Possess`。

翻开 UE 的 C++ 源码，你会发现 Epic 早就料到每个人都要写这套逻辑，直接在 `AGameModeBase` 里送了你一个现成函数：
```cpp
void AMyGameMode::RequestRespawn(AController* DeadController)
{
    if (DeadController)
    {
        // 自动找出生点 -> 生成 DefaultPawn -> 令 DeadController 重新 Possess
        RestartPlayer(DeadController);
    }
}
```
看函数长在谁身上，就彻底明白谁该干什么活。

---

## 五、4 个新手必踩的雷（一句话避开）

- **切关金币归零**：塞进了 `Character` 或 `GameMode`，一换 `UWorld` 全灭 → 跨关数据进 `GameInstance`，关机不丢写 `SaveGame`。
- **复活倒计时人间蒸发**：`DestroyActor` 后面接了 `Delay` → 尸体一烧所有延迟当场腰斩，定时重生交给 `GameMode`。
- **联机客户端 `GetGameMode` 疯狂报空**：客户端根本没裁判 → 客户端 UI 读时间/比分统统找 `GameState / PlayerState`。
- **把设计图当成品改**：内容浏览器里的 `BP_Coin` 是图纸（Class），场景里 20 个金币是 20 个实体（Instance）；吃掉 3 号只删 3 号，改 1 号的属性也不会污染图纸默认值。

---

## 六、官方视频 + 三位大神对应精读

**Epic 官方资源**
- [BeginPlay 官方入门学习路径](https://dev.epicgames.com/community/learning/learning-path/vP8/beginplay) — 官方新手视频路线，建立关卡与编辑器全局直觉。
- [Blueprints and Gameplay for Game Designers](https://dev.epicgames.com/community/learning/courses/4J/blueprints-and-gameplay-for-game-designers) — 官方蓝图与玩法课程，对照看 GameMode / PC / Pawn 实操配置。
- [Unreal Engine 官方 YouTube：Gameplay Framework 专题](https://www.youtube.com/@UnrealEngine/search?query=Gameplay%20Framework) — 优先刷 *Understanding Unreal Engine Gameplay Framework*（Switching to Unreal）与 Tom Looman 的 *Inside Unreal*。
- 官方查字典：[Gameplay Framework Quick Reference](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-quick-reference-in-unreal-engine) · [Player Controllers](https://dev.epicgames.com/documentation/en-us/unreal-engine/player-controllers-in-unreal-engine) · [Controllers](https://dev.epicgames.com/documentation/en-us/unreal-engine/controllers) · [Pawn](https://dev.epicgames.com/documentation/en-us/unreal-engine/pawn)

**三位标杆老师频道（建议直接收藏）**
- **Alex Forsythe**：[@AlexForsythe (YouTube)](https://www.youtube.com/@AlexForsythe) — 看他的 *Unreal Engine Architecture* 动画解析（B站搜“Alex Forsythe 虚幻架构”有熟肉），看完对本课豁然开朗。
- **大钊（Epic Games 技术专家）**：[《InsideUE4》架构剖析（知乎）](https://zhuanlan.zhihu.com/p/637380907) · [UnrealSpecifiers 宏百科（GitHub）](https://github.com/fjz13/UnrealSpecifiers) — 中文圈解剖 `UWorld / GameInstance / Gameplay` 源码的顶级教材。
- **PrismaticaDev**：[@PrismaticaDev (YouTube)](https://www.youtube.com/@PrismaticaDev) — 节奏极快、风趣通透的材质/渲染/特效王牌频道，提前收藏留给第二层。

---

## 七、3 道快准狠自测

**1. 下面 5 样东西分别该塞给谁？**（`GameInstance` / `GameMode` / `GameState` / `PlayerController` / `Character`）
(a) 第一关带到第二关的 500 金币；(b) 主角此刻是不是正在空中二段跳；(c) “60 秒内干掉 Boss 算赢”的判定；(d) 挂在屏幕顶上给全队看的剩余倒计时；(e) 按 Tab 打开背包并切出鼠标光标。

<details>
<summary>展开解析</summary>

(a) `GameInstance`（不住在关卡里，切关不丢）；(b) `Character`（肉身瞬时物理状态）；(c) `GameMode`（规则裁判，锁在服务器）；(d) `GameState`（公开同步记分牌，给客户端 UI 读）；(e) `PlayerController`（玩家操作与 UI，肉身死了也能按）。

</details>

**2. 主角死后 3 秒内，你想让玩家像 CS 观战一样在天上自由飞来飞去，3 秒后自动拉回新复活的主角。怎么改最干净？**

<details>
<summary>展开解析</summary>

UE 早就替你想好了，内置了一个无碰撞纯飞行的 `SpectatorPawn`。主角死后，`GameMode` 生成它并让原 `PlayerController` 执行 `Possess`；3 秒后生成新 `Character`，再把 `PlayerController` 切回去 `Possess` 新主角并删掉观战 Pawn——主角蓝图从头到尾压根不知道观战模式的存在。

</details>

**3. 既然 `GameInstance` 切关不死，我把所有变量全塞进去不就永远不会丢数据了吗？**

<details>
<summary>展开解析</summary>

第一，**数据该活多久就该放活多久的对象上**——把“本关杀怪数”塞进 `GameInstance`，进第二关没清零会直接秒判通关；第二，全塞进去会把 `GameInstance` 养成人人不敢碰的垃圾场（Day 009 我们会用 UE5 的 `Subsystem` 把全局功能切得干干净净）。

</details>

---

## 明日预告（Day 002）
刚搭完骨架，明天直接拆 UE 新手最容易原地爆内存的暗雷——**硬引用 vs 软引用与引用链雪崩**：为什么你只在主角蓝图里随手连了一个 Boss 变量，游戏一启动内存就凭空暴涨 2GB？
