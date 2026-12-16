# Unreal Engine 5 完整 50 天体系化课程（UE_DAY）

> 覆盖 Unreal Engine 5 完整技术冰山（4 大层级 · 12 阶段），每天早上 **07:00（北京时间）** 自动生成一节高密度深度课并推送更新。
> **写作标准**：纯说人话、结合真实知名游戏（《英雄联盟》《GTA 5》《黑神话》等）讲清“为什么这样设计”，零油腻段子、不超纲堆砌黑话；每课配中文清晰 SVG 图、可点击交互 HTML 演示页、Epic 官方视频与高口碑老师资源。

---

## 开放式 UE5 源码进阶连载（不限 50 天）

**这是与下方 Day001–Day050 不同的一条课程线。** 持续沿原有基础/进阶连载编号讲授，每天北京时间 08:00 生成并尝试上传；历史课程分批迁入，不因为切换 Git 仓库而从 Day002 重排。

- [开放式进阶课程目录](lessons/advanced/README.md)
- [开放式课程归档与迁移进度](ADVANCED_PROGRESS.md)
- **已迁入：** [第 2 课 · UObject → Actor → Pawn → Character](lessons/advanced/foundations/002-uobject-actor-pawn-character.md)，附两张类关系 SVG 和[离线控制器演示](demos/advanced/002-pawn-possession.html)。

以下内容仍是原来独立的 50 天体系及其历史进度，不因为本次迁移改变。

---

## 学习进度总览

- **当前进度**：`1 / 50` 天（`2.0%`）
- **当前阶段**：第一层（玩法框架、物理、蓝图与 UI）· 阶段 1
- **最近更新**：`2026-12-10` — [Day 001：用玩过的游戏看懂 UE5 玩法框架](lessons/Day001_gameplay_framework_core.md)
- **完整 50 天体系化课表**：查看 [SYLLABUS.md](SYLLABUS.md)

```mermaid
flowchart LR
    T1["第一层: 玩法框架、物理、蓝图与 UI (Day 1-16)"] --> T2["第二层: 动画、AI、渲染大世界与游戏流 (Day 17-32)"]
    T2 --> T3["第三层: UE C++、GAS 与多人联机 (Day 33-43)"]
    T3 --> T4["第四层: 三线程底层、性能剖析与工程发布 (Day 44-50)"]
```

---

## 课程目录（每日自动更新）

### 第一层：玩法框架、物理、蓝图与 UI（Day 001 – Day 016）

| 课次 | 更新日期 | 所属阶段 | 课程主题 | 配套原理图 |
| :---: | :---: | :--- | :--- | :--- |
| **Day 001** | 2026-12-10 | 阶段 1：玩法框架 | [用玩过的游戏看懂 UE5：玩法框架的 4 个核心角色](lessons/Day001_gameplay_framework_core.md) | [交互演示](demos/day001_framework_sim.html) · [三层总览图](assets/day001_framework_layers.svg) · [真实游戏对照图](assets/day001_game_examples.svg) |

---

## 仓库目录结构

```text
UE_DAY/
├── README.md          # 课程总导航与实时进度看板
├── STYLE_GUIDE.md     # 快节奏高密度课程写作规范
├── SYLLABUS.md        # 4 大层级 · 12 阶段 · 50 天完整 UE5 总课表
├── PROGRESS.json      # 自动化进度状态机
├── lessons/           # 每日完整课程讲义（Day001 ~ Day050）
├── demos/             # 每课配套零依赖交互式 HTML 原理模拟器（双击直接玩）
└── assets/            # 每课配套高清 SVG 原理架构图
```
