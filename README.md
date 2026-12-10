# Unreal Engine 5 完整 90 天冰山体系课程（UE_DAY）

> 从零基础到商业级 UE5 全栈架构的每日深度课程仓库。每天早上 **07:00（北京时间）** 自动生成一节完整课程并推送更新。
> 每课用一个具体的小游戏场景串起来：先用直觉写法撞坑，再看 UE 怎么解决、为什么这样设计。配 SVG 与 Mermaid 图解、引擎运行过程、常见坑、Epic 官方视频与文档，以及带解析的练习。

---

## 学习进度总览

- **当前进度**：`1 / 90` 天（`1.1%`）
- **当前阶段**：第一层（玩法框架与蓝图筑基）· 阶段 1（引擎世界观与玩法框架）
- **最近更新**：`2026-12-10` — [Day 001：一个勇者类，是怎么被“逼”成四个类的](lessons/Day001_gameplay_framework_overview.md)
- **完整 90 天总课表**：查看 [SYLLABUS.md](SYLLABUS.md)

```mermaid
flowchart LR
    T1["第一层: 玩法框架与蓝图筑基 (Day 1-25)"] --> T2["第二层: 动画、AI、渲染大世界与游戏流 (Day 26-58)"]
    T2 --> T3["第三层: UE C++、GAS 与多人联机 (Day 59-80)"]
    T3 --> T4["第四层: 三线程性能剖析、渲染管线与工程发布 (Day 81-90)"]
```

---

## 课程目录（每日自动更新）

### 第一层：玩法框架与蓝图筑基（Day 001 – Day 025）

| 课次 | 更新日期 | 所属阶段 | 课程主题 | 配套原理图 |
| :---: | :---: | :--- | :--- | :--- |
| **Day 001** | 2026-12-10 | 阶段 1：引擎世界观 | [一个勇者类，是怎么被“逼”成四个类的（Gameplay Framework）](lessons/Day001_gameplay_framework_overview.md) | [演化图](assets/day001_story_evolution.svg) · [三层生命周期图](assets/day001_framework_layers.svg) |

---

## 仓库目录结构

```text
UE_DAY/
├── README.md          # 课程总导航与实时进度看板
├── STYLE_GUIDE.md     # 课程写作规范
├── SYLLABUS.md        # 4 大层级 · 12 阶段 · 90 天完整 UE5 冰山总课表
├── PROGRESS.json      # 自动化进度状态机（供每日任务衔接下一课）
├── lessons/           # 每日完整课程讲义（Day001 ~ Day090）
└── assets/            # 每课配套高清 SVG 原理架构图
```
