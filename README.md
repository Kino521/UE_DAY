# Unreal Engine 5 完整 45 天高密度课程（UE_DAY）

> 覆盖 Unreal Engine 5 完整技术冰山（4 大层级 · 12 阶段），每天早上 **07:00（北京时间）** 自动生成一节高密度深度课并推送更新。
> **三师合体标准**：融合 **Alex Forsythe**（极简高密度架构图解 + 讲透为什么）、**大钊 InsideUE**（UE 底层对象树与源码透视）、**PrismaticaDev**（快节奏、有锐度、说人话不枯燥），每课配 SVG/Mermaid 图、Epic 官方视频与三位老师精读资源。

---

## 学习进度总览

- **当前进度**：`1 / 45` 天（`2.2%`）
- **当前阶段**：第一层（玩法框架、物理、蓝图与 UI）· 阶段 1
- **最近更新**：`2026-12-10` — [Day 001：玩法框架一次吃透](lessons/Day001_gameplay_framework_core.md)
- **完整 45 天高密度课表**：查看 [SYLLABUS.md](SYLLABUS.md)

```mermaid
flowchart LR
    T1["第一层: 玩法框架、物理、蓝图与 UI (Day 1-12)"] --> T2["第二层: 动画、AI、渲染大世界与游戏流 (Day 13-28)"]
    T2 --> T3["第三层: UE C++、GAS 与多人联机 (Day 29-39)"]
    T3 --> T4["第四层: 三线程底层、性能剖析与工程发布 (Day 40-45)"]
```

---

## 课程目录（每日自动更新）

### 第一层：玩法框架、物理、蓝图与 UI（Day 001 – Day 012）

| 课次 | 更新日期 | 所属阶段 | 课程主题 | 配套原理图 |
| :---: | :---: | :--- | :--- | :--- |
| **Day 001** | 2026-12-10 | 阶段 1：玩法框架 | [别背概念，先亲手“弄死”主角（玩法框架一次看穿）](lessons/Day001_gameplay_framework_core.md) | [交互模拟器](demos/day001_framework_sim.html) · [三层全景图](assets/day001_framework_layers.svg) · [拆分演化图](assets/day001_story_evolution.svg) |

---

## 仓库目录结构

```text
UE_DAY/
├── README.md          # 课程总导航与实时进度看板
├── STYLE_GUIDE.md     # 快节奏高密度课程写作规范
├── SYLLABUS.md        # 4 大层级 · 12 阶段 · 45 天高密度 UE5 总课表
├── PROGRESS.json      # 自动化进度状态机
├── lessons/           # 每日完整课程讲义（Day001 ~ Day045）
├── demos/             # 每课配套零依赖交互式 HTML 原理模拟器（双击直接玩）
└── assets/            # 每课配套高清 SVG 原理架构图
```
