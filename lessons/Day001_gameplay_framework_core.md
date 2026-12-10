# Day 001：用玩过的游戏看懂 UE5 —— 玩法框架的 4 个核心角色

> 第一层 · 阶段 1 · **第 1 / 50 天** · 配套本地交互模拟器：[demos/day001_framework_sim.html](../demos/day001_framework_sim.html)（离线双击即可点着玩）

不管一个 UE 游戏画面有多复杂，后台管事的核心就 **4 样东西**：**玩家本人**、**屏幕里的身体**、**这一关的规则书**、**跨关记事本**。今天用你平时玩过的游戏画面，5 分钟把它们各自干嘛、为什么必须拆开彻底理顺。

![UE5 玩法框架三层总览](../assets/day001_framework_layers.svg)

| 说人话 | UE 里的英文名 | 干嘛用的 |
| :--- | :--- | :--- |
| **玩家本人**（拿手柄/键鼠的你） | `PlayerController` | 接收按键输入、管理暂停菜单和鼠标光标 |
| **操控的身体**（屏幕里的角色/载具） | `Character` / `Pawn` | 在地图里跑、跳、碰撞、掉血 |
| **本关规则书** | `GameMode` | 决定怎么算赢、死了几秒复活、开局生成什么角色 |
| **跨关记事本** | `GameInstance` | 存总金币、背包、音量设置，换地图不会被清空 |

---

## 一、为什么 UE 非要拆成这 4 样？看 3 个真实游戏画面

![用 3 个真实游戏画面看懂 UE 玩法框架](../assets/day001_game_examples.svg)

### 1. 看《英雄联盟》：为什么“玩家本人”和“英雄身体”要分开？

打《英雄联盟》时，你的英雄阵亡、屏幕变灰，但你照样能拖小地图、打开商店买装备、看复活倒计时。

如果一个新手做游戏图省事，把“按键盘移动”“按 ESC 开菜单”“血量归零后等 3 秒复活”全部写在英雄蓝图里，会发生什么？英雄一死被销毁，挂在它身上的按键监听和 3 秒倒计时也会跟着一起消失——角色没了，菜单打不开，复活也永远不会触发。

所以 UE 把这两件事拆开了：
- **`PlayerController` 代表坐在电脑前的你**。只要还在这一关，英雄死了它也好好活着，按键和菜单永远有效。
- **`Pawn` 代表地图里能被操控的身体**（人形角色最常用，UE 提前帮它装好了碰撞胶囊、骨骼和行走跳跃能力，叫做 **`Character`**）。

### 2. 看《GTA 5》：为什么按一下 F 就能从走路秒变开跑车？

玩《GTA 5》时，你上一秒还在街头跑步，按一下 F 坐进跑车，WASD 立刻变成踩油门和打方向盘；换上直升机，按键又变成拉升和悬停。

如果所有代码都写死在主角身上，每加一种载具就要在主角蓝图里写一大堆判断：“我现在在车里吗？在直升机里吗？”。

拆开之后就非常干净：主角是一个 `Character`，跑车是一个 `Pawn`，直升机是另一个 `Pawn`，它们各自只管好“自己怎么动”。上车时，引擎只做一件事：让你的 `PlayerController` 离开主角，改去连接跑车——UE 把“连接并操控某个身体”这个动作叫做 **`Possess`（附身）**。

这样做还有一个额外好处：电脑控制的敌人用的叫 `AIController`，和你的 `PlayerController` 用的是同一套 `Possess` 接口。就像《英雄联盟》里队友掉线后系统自动接管他的英雄一样，肉身本身一行代码都不用改，换个控制器接管就行了。

### 3. 看《黑神话：悟空》或闯关游戏：换地图为什么不能把金币存在角色身上？

玩闯关游戏时，打完第一章黑风山进入第二章，上一章地图里的地形、小怪、机关全都要清场释放内存，换上新地图。

在 UE 里，切换关卡时，**旧关卡里的一切都会清空重建**——地图、怪物、主角、`PlayerController`、`GameMode` 全部销毁，新关卡再重新生成一套。如果把攒下的金币存在主角身上，切进第二章直接归零。

唯有 **`GameInstance`** 独立在所有关卡之外，从你双击打开游戏一直活到退出程序。所以总金币、已解锁装备、音量设置这类“换地图不能丢”的数据，要放在 `GameInstance` 里。

> 注意一点区别：和网游云端账号不同，`GameInstance` 只活在电脑内存里，**彻底关掉游戏程序还是会清空**。想要明天再打开游戏还在，后面 Day 030 会学用存档（`SaveGame`）写进硬盘。

### 4. 再顺手认 1 个名字：为什么《英雄联盟》不能把规则放在玩家电脑上？

《英雄联盟》里，同一套引擎可以玩“召唤师峡谷 5v5”，也可以切“极地大乱斗”，规则完全不同——在 UE 里，这就是给不同地图选不同的 **`GameMode`**（在地图设置里选一个下拉框就能切换，不用改代码）。

而如果是多人联机游戏，裁判规则（`GameMode`）只能跑在官方服务器上，不能发到玩家电脑里，否则玩家改一下本地数据就能直接判自己赢。可玩家屏幕上又必须看到“当前比分 12:8、还剩 5 分钟”，所以 UE 另外配了一块公开的**记分牌（`GameState`）**和**个人战绩牌（`PlayerState`）**：服务器算完结果抄到牌子上，自动同步给所有玩家看。

> **公平说一下代价**：这套分工在做一个很小的单机 Demo 时，会让你觉得有点绕——明明只想让一个方块动起来，却要配齐 `GameMode`、`PlayerController`、`Pawn`。但只要游戏做到多关卡、多载具或者以后想加联机，这套提前铺好的结构会省下大量推倒重来的麻烦。

---

## 二、游戏跑起来时，它们怎么配合？（以角色死亡复活为例）

```mermaid
sequenceDiagram
    participant GM as 本关规则书 (GameMode)
    participant PC as 玩家本人 (PlayerController)
    participant H1 as 旧角色 (Character)
    participant H2 as 新角色 (Character)

    Note over GM,H1: 开局自动完成
    GM->>PC: 1. 生成玩家控制器
    GM->>H1: 2. 在出生点生成角色
    GM->>PC: 3. 让玩家附身 (Possess) 到角色
    Note over PC,H1: 游玩中：角色血量归零
    H1->>GM: 4. 通知规则书“我阵亡了”，并交出自己的控制器
    H1->>H1: 5. 销毁旧角色
    Note over PC: 玩家本人还活着，按 ESC 菜单依然正常
    GM->>H2: 6. 规则书等 3 秒后，在出生点生成新角色
    GM->>PC: 7. 让玩家重新附身到新角色，恢复操控
```

实际在蓝图里落地，只分成非常清楚的两段：
1. **角色蓝图里**：扣血到 0 → 拿到控制自己的 `PlayerController` → 通知 `GameMode` 准备复活 → 销毁自己。
2. **规则书（`GameMode`）里**：收到通知 → 等 3 秒（因为规则书没死，倒计时不会中断）→ 找到出生点生成新角色 → 让原来的 `PlayerController` 重新 `Possess` 新角色。

---

## 三、新手最容易踩的 4 个坑

1. **切到下一关，金币和装备变 0 了**：原因在于把数据存在了角色或 `GameMode` 里，换关卡全被清场了。跨关卡要带走的数据放 `GameInstance`。
2. **角色死了之后永远不复活**：原因是在角色蓝图里先执行了“销毁自己”，后面接的“等 3 秒复活”跟着一起失效了。倒计时复活交给 `GameMode`。
3. **做联机时，客户端读 `GameMode` 报错为空**：客户端电脑里没有 `GameMode`。客户端界面要显示比分、时间，统一读 `GameState` 或 `PlayerState`。
4. **分不清“图纸”和“实物”**：内容浏览器里的金币蓝图是**设计图纸**，摆在地图里的 20 个金币是造出来的 20 个**独立实物**。吃掉其中一个并销毁，另外 19 个和图纸都不会受影响。

---

## 四、官方视频与推荐老师

**Epic 官方资源**
- [BeginPlay 官方入门学习路径](https://dev.epicgames.com/community/learning/learning-path/vP8/beginplay) — Epic 官方零基础视频路线，建立对引擎和关卡的整体直觉。
- [Blueprints and Gameplay for Game Designers](https://dev.epicgames.com/community/learning/courses/4J/blueprints-and-gameplay-for-game-designers) — 官方蓝图与玩法课程，看 `GameMode`、`PlayerController`、`Pawn` 怎么在编辑器里配在一起。
- [Unreal Engine 官方 YouTube：Gameplay Framework 专题](https://www.youtube.com/@UnrealEngine/search?query=Gameplay%20Framework) — 推荐看 *Understanding Unreal Engine Gameplay Framework*（Switching to Unreal 系列）。
- 官方速查文档：[Gameplay Framework Quick Reference](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-quick-reference-in-unreal-engine) · [Player Controllers](https://dev.epicgames.com/documentation/en-us/unreal-engine/player-controllers-in-unreal-engine) · [Pawn](https://dev.epicgames.com/documentation/en-us/unreal-engine/pawn)

**三位高口碑老师频道（建议收藏）**
- **Alex Forsythe**：[@AlexForsythe (YouTube)](https://www.youtube.com/@AlexForsythe) — 用清晰动画把 UE 架构和设计原因讲得非常直观（B站可搜“Alex Forsythe 虚幻架构”看中文字幕）。
- **大钊（Epic Games 技术专家）**：[《InsideUE4》架构系列（知乎）](https://zhuanlan.zhihu.com/p/637380907) · [UnrealSpecifiers（GitHub）](https://github.com/fjz13/UnrealSpecifiers) — 后面学到第三层引擎底层和 C++ 时极具价值的中文资料。
- **PrismaticaDev**：[@PrismaticaDev (YouTube)](https://www.youtube.com/@PrismaticaDev) — 讲材质、渲染和特效非常生动直白，留给第二层重点看。

---

## 五、3 道练习题（结合真实游戏想想看）

**1. 像做《黑神话》或《塞尔达》一样，下面 5 样东西分别该放进哪一个类？**（`GameInstance` / `GameMode` / `GameState` / `PlayerController` / `Character`）
- (a) 第一章攒下、带到第二章继续用的金币
- (b) 主角当前是不是正在跳跃
- (c) “60 秒内击败 Boss 即胜利”的判定规则
- (d) 联机模式下，显示在所有人屏幕顶部的倒计时
- (e) 按 Tab 打开背包界面并呼出鼠标光标

<details>
<summary>展开解析</summary>

- (a) **`GameInstance`**：跨地图不能丢。
- (b) **`Character`**：属于身体此刻的动作状态。
- (c) **`GameMode`**：属于这一关的规则。
- (d) **`GameState`**：公开同步给所有玩家屏幕看的数据。
- (e) **`PlayerController`**：玩家的操作和界面管理，即使角色刚阵亡也能正常响应。

</details>

**2. 玩《CS2》或吃鸡时，你阵亡后镜头可以在地图里自由飞着观战，等下一回合开始再切回新生成的角色。用今天学的 UE 思路怎么实现？**

<details>
<summary>展开解析</summary>

准备一个只能自由飞行、没有血量和碰撞的观战身体（UE 已经自带了一个现成的观战 Pawn）。角色阵亡时，`GameMode` 生成观战身体，让你的 `PlayerController` 去 `Possess` 它；新回合开始时，`GameMode` 再生成新角色，让 `PlayerController` 切回去 `Possess` 新角色，并销毁观战身体。整个过程不需要在角色蓝图里写任何观战代码。

</details>

**3. 既然 `GameInstance` 换地图不会清空，为什么不把所有数据都放进 `GameInstance` 省事？**

<details>
<summary>展开解析</summary>

两个原因：第一，很多数据**本来就应该随关卡重置**（比如“这一关已经打倒的怪物数量”，如果放进 `GameInstance`，进第二关没清零会直接误判通关）；第二，把所有东西都塞进同一个地方会让它变得非常臃肿难维护。原则很简单：**数据该活多久，就放在活多久的对象上。**

</details>

---

## 明日预告（Day 002）
今天先搭好了全局地图，接下来四天我们把玩法框架和关卡世界**逐个拆开单独精讲**（Day 002 `PlayerController/AIController` → Day 003 `Actor/Pawn/Character/Component` → Day 004 `GameMode/GameState/GameInstance` → Day 005 `World/Level/Level Blueprint/Volume`）。明天先讲最先接管你键盘鼠标的 **`PlayerController` 与 `AIController`**。
