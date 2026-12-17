# UE_DAY · UE5 每日源码与工程进阶

> **当前主线：每日开放式 UE5 源码研读，不设 50 天上限。** 每天北京时间 **08:00** 继续按已发布的进阶课号连载并上传本仓库。原有 Day001–Day050 是另一份独立课纲，不作为每日课程的编号限制，也不覆盖原有 Day 文件。

## 每日源码进阶连载

- **完整进阶讲义及配套材料**：[进入 engineering-notes 归档](engineering-notes/README.md)。
- **进阶发布索引与下一课**：[ADVANCED_PROGRESS.md](ADVANCED_PROGRESS.md)。
- **旧仓库补传与缺失说明**：[迁移记录](engineering-notes/MIGRATION_STATUS.md)。
- **已核实发布至第 130 课**：[加密了，为什么还要签名？](engineering-notes/lessons/packaging/130-pak-encryption-signing.md)（2026-12-17）。历史补归档 001–010、122–129、W01–W06、材质独立课程与配套图文；下一课 131。
- **第 11、12 课已按原历史主题重建归档**：[RHI：跨平台接口](engineering-notes/lessons/rendering/011-rhi-render-hardware-interface.md) · [RDG：渲染依赖图](engineering-notes/lessons/rendering/012-rdg-render-dependency-graph.md)；原始全文未找回，重建版有自绘 SVG 与离线交互实验，不改变正在进行的第 130→131 课主线。
- **第 13、14 课为新编过渡课（原历史主题未能核实）**：[Global Shader / RDG Compute](engineering-notes/lessons/rendering/013-global-shader-compute-rdg.md) · [GPU Readback](engineering-notes/lessons/rendering/014-gpu-readback-sync-async.md)。它们是可学习的新讲义，**不是恢复的历史第13、14课**；各附自绘图与离线实验，不影响每日已发布到第130课、下一课131的开放式主线。
- **第 15、16 课继续新编纹理资源专题（历史原题未知）**：[Texture Streaming / Mip Pool](engineering-notes/lessons/rendering/015-texture-streaming-mip-budget.md) · [Streaming Virtual Texturing / Tile Cache](engineering-notes/lessons/rendering/016-streaming-virtual-texturing-tile-pool.md)；均配中文 SVG 与离线交互实验。**它们不是原历史讲义恢复，且不改变第 130→131 课的每日开放式主线。**
- **课程 ≠ 掌握**：仓库已发布仅说明讲义归档，不代表学习者已经完成实验或掌握知识。

---

## 原有 50 天专题课纲（独立保留）

> 以下为原有 Day001–Day050 课程计划，独立保存；**当前每日进阶连载不按这个计划重新排课**。
> **写作标准**：纯说人话、结合真实知名游戏（《英雄联盟》《GTA 5》《黑神话》等）讲清“为什么这样设计”，零油腻段子、不超纲堆砌黑话；每课配中文清晰 SVG 图、可点击交互 HTML 演示页、Epic 官方视频与高口碑老师资源。

---

## 开放式 UE5 源码进阶连载（不限 50 天）

**这是与下方 Day001–Day050 不同的一条课程线。** 持续沿原有基础/进阶连载编号讲授，每天北京时间 08:00 生成并尝试上传；历史课程分批迁入，不因为切换 Git 仓库而从 Day002 重排。

- [开放式进阶课程目录](engineering-notes/lessons/README.md)
- [开放式课程归档与迁移进度](ADVANCED_PROGRESS.md)
- **开放式历史课程归档：** [完整基础第 1～10 课](engineering-notes/lessons/README.md#基础架构) · [第 11～12 课重建版](engineering-notes/lessons/README.md#渲染)。

以下内容仍是原来独立的 50 天体系及其历史进度，不因为本次迁移改变。

---

### 原 50 天计划的独立进度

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

### 原 50 天计划的课程目录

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
