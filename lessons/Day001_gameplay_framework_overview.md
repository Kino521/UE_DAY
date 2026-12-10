# Day 001：一个勇者类，是怎么被“逼”成四个类的

> 第一层 · 阶段 1 · 第 1 / 90 天
> 今天的主题是 UE5 的 **Gameplay Framework（玩法框架）**。不背概念，我们假装从零做一个小游戏，每撞到一个坑，就看 UE 是怎么填的。

---

## 开场：我们要做的游戏

游戏名叫《勇者三关》，需求很朴素：

- 玩家用 WASD 操控一个勇者，打怪、捡金币
- 勇者死了，3 秒后在出生点复活
- 打完第一关进入第二关，金币要带过去
- 第二关有一辆坦克，可以上去开
- 将来也许要做双人联机

先别管 UE 有什么类，按你最直觉的想法来写。

---

## 第一版：全写在勇者身上

大多数人第一反应都是：建一个勇者蓝图 `BP_Hero`，什么都往里放。

- 按键输入、移动、跳跃
- 血量、金币
- 死亡后 3 秒复活
- “杀够 10 只怪就通关”
- 按 ESC 打开暂停菜单

点 Play，第一关跑得挺好。问题从勇者第一次死亡开始。

---

## 坑一：勇者死了，谁来复活他？

你写的死亡逻辑大概是这样：

1. 血量归零
2. 销毁自己（`Destroy Actor`）
3. 等 3 秒（`Delay`）
4. 在出生点生成一个新勇者

结果是：勇者消失后，永远不会复活。

原因很简单：第 2 步把勇者销毁了，挂在他身上的第 3、4 步也跟着一起没了。**你不能让一个人在自己的葬礼上主持自己的复活仪式。**

更糟的是，在勇者死掉的这几秒里，你按 ESC 也没反应——处理按键的代码同样写在勇者身上，已经一起被销毁了。

### 想想英雄联盟

你在 LOL 里阵亡时，死的是你这局选的英雄。**你本人**还坐在电脑前：可以看小地图、打字、开商店，复活倒计时也照常在走。

“玩家”和“玩家此刻操控的身体”是两样东西。我们的第一版把它们混在了一起。

### UE 的解法：PlayerController + Pawn

UE 把这两样东西拆成了两个类：

- **PlayerController**：代表“坐在电脑前的你”。负责接收键盘鼠标、管理菜单和鼠标光标。勇者死了，它还在。
- **Pawn**：代表“你操控的身体”。负责在世界里移动、碰撞、被打。**Character** 是 Pawn 的一个子类，专门用于人形角色，自带胶囊碰撞体、骨骼模型和一套很完善的行走/跳跃移动组件。

两者之间的连接动作叫 **Possess（附身）**：PlayerController 附身到某个 Pawn 上，你的按键就开始驱动这具身体。

---

## 坑二：坦克怎么开？

第二关有坦克。在第一版的写法里，你得在勇者蓝图中加判断：“如果在坦克里，WASD 控制炮塔；否则控制走路。” 以后再加飞机、马、无人机，每加一种就多一层 `if`。

有了上面的拆分，这件事就很自然了：坦克是另一个 Pawn，它只需要知道“坦克怎么开”。上车的时候，PlayerController 离开勇者（`UnPossess`），附身到坦克上（`Possess`）。**你还是你，只是换了一具身体。**

顺带一个好处：控制者不一定是玩家。UE 里还有 **AIController**，它和 PlayerController 是兄弟类，也能附身任何 Pawn。同一个敌人蓝图，可以被 AI 控制，也可以在某些玩法里被玩家接管，蓝图本身不用改。类比一下：LOL 里有人掉线了，系统托管他的英雄，英雄还是那个英雄，只是背后的“大脑”换了。

---

## 坑三：规则该写在哪？

现在复活逻辑不能写在勇者身上了。那么下面这些东西写在哪？

- 死后多久复活、在哪复活
- 杀够 10 只怪算通关
- 这一关开局给玩家生成哪种角色

写在勇者身上不行，他会死；写在某个怪身上更奇怪。我们需要一个“这一关的规则管理者”，它在这关里始终存在，不会随谁死亡而消失。

### UE 的解法：GameMode

**GameMode** 就是干这个的，名字直接翻译过来就是“游戏模式”。LOL 里同样是这张地图，“召唤师峡谷 5v5”和“极地大乱斗”的规则就不一样：能不能回城买装备、复活要多久，都由模式决定。

UE 里也是这样：

- 主菜单关卡用一个 GameMode：不生成勇者，只显示菜单
- 战斗关卡用另一个 GameMode：生成勇者、管理复活和通关

切换方法也很简单：每张地图的 **World Settings（世界设置）** 里都有一项 `GameMode Override`，选哪个就用哪套规则，不用写代码。

所以坑一的正确写法是：勇者死时通知 GameMode “我死了”，然后安心销毁自己；GameMode 等 3 秒，生成新勇者，再让原来的 PlayerController 附身上去。

> **联机伏笔**：LOL 里判定谁赢的逻辑跑在官方服务器上，不在你电脑上，否则改一下内存就能赢。UE 也一样：联机时 GameMode **只存在于服务器**，客户端根本拿不到它。那客户端屏幕上的比分从哪来？UE 另外准备了 **GameState**（全场比分板）和 **PlayerState**（每个玩家的公开信息），由服务器写入、同步给所有人。这部分 Day 003 和 Day 074 会细讲，今天知道有这回事就够了。

---

## 坑四：进入第二关，金币没了

第一关打完，你调用 `Open Level` 加载第二关，发现金币清零了。

原因是：切换关卡时，UE 会把**整个旧关卡**拆掉重建。勇者、PlayerController、GameMode 全部销毁，第二关再重新生成一套。金币不管存在其中哪一个，都会跟着消失。

再想想 LOL：一局打完，这局的英雄、装备、比分都清空了；但你的账号、皮肤、等级还在。那些东西不属于“这一局”。

### UE 的解法：GameInstance

**GameInstance** 从游戏启动时创建，直到你关闭游戏才销毁，中间切多少次关卡都不受影响。跨关卡要带着走的数据，比如总金币、已解锁的武器、音量设置，就放在这里。

这个比喻有一处不太准确：LOL 的账号数据存在服务器上，永久保存；GameInstance 只活在内存里，**关掉游戏就没了**。要永久保存，还需要存档系统（Day 053 会讲）。

---

## 回头看：四个类的全貌

把刚才的过程串起来，就是下面这张图。每个类都是为了解决一个具体问题才拆出来的：

![一个勇者类是怎么被逼成四个类的](../assets/day001_story_evolution.svg)

按“活多久”来分，它们刚好落在三个层次里：

![UE5 Gameplay Framework 三层生命周期](../assets/day001_framework_layers.svg)

| 类 | LOL 里对应什么 | 活多久 | 放什么 |
| :--- | :--- | :--- | :--- |
| GameInstance | 你的游戏客户端 | 开游戏到关游戏 | 跨关数据、全局设置 |
| GameMode | 游戏模式（峡谷 / 大乱斗） | 这一关 | 规则：复活、通关、生成谁 |
| PlayerController | 坐在电脑前的你 | 这一关（角色死了它还在） | 输入、菜单、附身哪个身体 |
| Pawn / Character | 你这局选的英雄 | 随时生成、随时死亡 | 移动、碰撞、血量 |

### 一个容易忽略的细节

从继承关系看，这几个类并不平级：

```mermaid
flowchart LR
    UObject["UObject"] --> GI["GameInstance"]
    UObject --> Actor["Actor（属于某个关卡）"]
    Actor --> GM["GameMode"]
    Actor --> PC["PlayerController"]
    Actor --> Pawn["Pawn"]
    Pawn --> Char["Character"]
```

GameMode、PlayerController、Pawn 都继承自 **Actor**。在 UE 里，Actor 的含义是“属于某个关卡的对象”，所以关卡被拆掉时，它们必然一起消失。

GameInstance 直接继承自 UObject，**它不是 Actor**，不属于任何关卡。这正是它能跨关卡存活的原因：不是它“特别耐打”，而是它从一开始就不住在关卡里。

---

## 为什么 UE 要这样设计？

故事里已经能看出大部分原因，这里收拢成三点：

**1. 让会死的东西和不会死的东西分开。** 游戏里的角色、载具、子弹天生就是频繁生成和销毁的。把“玩家的输入和界面”“这一关的规则”“跨关的数据”从这些易碎的对象上拿走，死亡和切关就不再会连带破坏其他系统。

**2. 一套控制，任意身体。** PlayerController 和 AIController 用同一个 Possess 接口，所以“玩家开坦克”“AI 控制敌人”“玩家接管队友”都是同一件事。新增一种可操控的东西，只需写一个新 Pawn。

**3. 从第一天起就为联机留好位置。** UE 起家于《虚幻竞技场》这样的联机射击游戏。GameMode 只在服务器、GameState 负责同步比分，这种拆分在单机里看起来多余，但一旦要做联机，规则和显示早就分开了，不需要推倒重来。

### 代价

这套设计并不免费。做一个很小的单机 Demo 时，你也得面对 GameMode、PlayerController、Pawn 这些概念，会觉得有点绕。对比一下，Unity 没有规定这些分层，起步更自由，但项目变大之后，团队往往要自己发明一套类似的结构。UE 的选择是：**让你在起步时多学一点，换取项目变大后少踩坑。**

---

## 按下 Play 时，引擎里发生了什么

前面讲的是“为什么”，这里看一下“实际怎么跑”。你点击编辑器的 Play 按钮后，引擎大致按这个顺序工作：

```mermaid
sequenceDiagram
    participant E as 引擎
    participant GI as GameInstance
    participant GM as GameMode
    participant PC as PlayerController
    participant H as 勇者 Character

    E->>GI: 创建（整个游戏只有一个）
    E->>GM: 加载关卡，按 World Settings 创建 GameMode
    GM->>PC: 为玩家创建 PlayerController
    GM->>H: 在 PlayerStart 出生点生成勇者
    GM->>PC: 让 PlayerController 附身勇者（Possess）
    Note over PC,H: 你的按键开始驱动勇者
```

### 正确的复活流程

勇者蓝图里（只负责报告死亡）：

1. 受到伤害后扣血
2. 如果血量 ≤ 0：拿到当前控制自己的 PlayerController（`Get Controller`）
3. 拿到 GameMode，调用它的 `RequestRespawn`，把 PlayerController 传过去
4. 销毁自己

GameMode 里（负责复活）：

1. 收到 `RequestRespawn`
2. 等 3 秒——GameMode 不会死，所以这个等待一定能执行完
3. 找到出生点，生成新勇者
4. 让传进来的 PlayerController 附身新勇者

### 对应的 C++

不用现在就学 C++，但值得看一眼：UE 早就预料到了这个需求，GameMode 自带一个现成的函数。

```cpp
void AMyGameMode::RequestRespawn(AController* DeadController)
{
    if (DeadController)
    {
        // 引擎内置：找出生点 → 生成默认 Pawn → 让 Controller 附身
        RestartPlayer(DeadController);
    }
}
```

`RestartPlayer` 放在 GameMode 而不是 Character 上，本身就说明了 Epic 的设计意图：复活是规则的事，不是身体的事。

---

## 常见的坑

**金币切关后清零。** 数据存在了勇者或 GameMode 上，而它们会随关卡销毁。跨关数据放进 GameInstance。

**复活的 Delay 永远不执行。** 把 Delay 写在了即将被销毁的 Actor 上。延迟逻辑交给 GameMode 或 PlayerController 这类不会随死亡消失的对象。

**联机后 Get GameMode 返回空。** 客户端上没有 GameMode。客户端要显示比分，从 GameState / PlayerState 读。

**分不清“蓝图”和“场景里的物体”。** 内容浏览器里的 `BP_Coin` 是图纸，场景里摆的 20 个金币是用图纸造出的 20 个独立物体。吃掉其中一个，只销毁那一个，图纸和其他 19 个都不受影响。

---

## 官方视频与文档

以下都是 Epic 官方资源。

**视频**

1. [BeginPlay 学习路径](https://dev.epicgames.com/community/learning/learning-path/vP8/beginplay) —— Epic 为新手准备的官方入门路径，适合配合本课建立对编辑器和关卡的整体印象。
2. [Blueprints and Gameplay for Game Designers](https://dev.epicgames.com/community/learning/courses/4J/blueprints-and-gameplay-for-game-designers) —— 官方蓝图与玩法课程。看的时候留意 GameMode、PlayerController、Pawn 是在哪里配置、怎样配合的。
3. [Your First Game in Unreal Engine 5](https://dev.epicgames.com/community/learning/tutorials/e2V/your-first-game-in-unreal-engine-5) —— 官方的完整小项目教程，等后面打开编辑器动手时再跟着做。
4. [Unreal Engine 官方 YouTube：Gameplay Framework 相关视频](https://www.youtube.com/@UnrealEngine/search?query=Gameplay%20Framework) —— 推荐在结果里找 *Understanding Unreal Engine Gameplay Framework*（“Switching to Unreal” 系列）。

**文档（当字典查）**

- [Gameplay Framework Quick Reference](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-quick-reference-in-unreal-engine) —— 所有框架类的一页总览
- [Player Controllers](https://dev.epicgames.com/documentation/en-us/unreal-engine/player-controllers-in-unreal-engine)
- [Controllers](https://dev.epicgames.com/documentation/en-us/unreal-engine/controllers) —— Possess / UnPossess 机制
- [Pawn](https://dev.epicgames.com/documentation/en-us/unreal-engine/pawn)

---

## 练习

还是在《勇者三关》里，先自己想，再展开看解析。

**1. 下面这些东西各放在哪个类里？**（GameInstance / GameMode / PlayerController / Character）

- (a) 玩家累计获得的总金币
- (b) 勇者当前是否在空中
- (c) 第二关的“60 秒内打败 Boss，否则失败”
- (d) 按 Tab 打开背包界面

<details>
<summary>展开解析</summary>

- (a) **GameInstance**：要跨关卡保留。
- (b) **Character**：这是身体此刻的状态，身体没了它也该没了。
- (c) **GameMode**：这是第二关的规则。
- (d) **PlayerController**：这是玩家的操作和界面。即使勇者刚死、正在等复活，按 Tab 也应该有反应。

</details>

**2. 你想加一个“观战模式”：勇者死后，镜头可以在地图上自由飞行，直到复活。怎么用今天学的东西实现？**

<details>
<summary>展开解析</summary>

做一个只能飞、没有碰撞和血量的 Pawn（UE 其实自带一个叫 `SpectatorPawn` 的类）。勇者死后，GameMode 生成一个观战 Pawn，让 PlayerController 附身上去；3 秒后再生成新勇者，让 PlayerController 改为附身勇者，并销毁观战 Pawn。

整个过程中 PlayerController 从没换过，勇者蓝图也不需要知道观战模式的存在。

</details>

**3. 有人说：“GameInstance 能跨关卡，那我把所有东西都放进 GameInstance 不就没问题了？” 你怎么看？**

<details>
<summary>展开解析</summary>

不行。会出现两类问题：

- 本该随关卡重置的东西不再重置。比如“本关已杀怪数”放进 GameInstance，进第二关时它还是 10，第二关直接判定通关。
- GameInstance 会越来越臃肿，变成一个什么都管的超大类，谁都不敢改。

原则是：**数据该活多久，就放在活那么久的对象上。** 另外，UE5 提供了 Subsystem 来拆分 GameInstance 里的逻辑，Day 018 会讲。

</details>

**4. 为什么 GameInstance 能跨关卡，而 GameMode 不能？试着从继承关系解释。**

<details>
<summary>展开解析</summary>

GameMode 继承自 Actor，而 Actor 属于某个关卡，关卡被拆掉时它所有的 Actor 都会被销毁。GameInstance 直接继承自 UObject，不属于任何关卡，由引擎直接持有，所以切关对它没有影响。

</details>

---

## 明天

Day 002 会把今天的 PlayerController 和 Possess 拆开细看：按键是怎么一路传到 Pawn 上的？玩家和 AI 交换控制权时，引擎里具体发生了什么？
