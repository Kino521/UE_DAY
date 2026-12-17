# 每日 UE5 源码进阶 · 独立发布进度

> 这是**不设 50 天上限**的每日源码研读连载，与 UE_DAY 原有 `SYLLABUS.md` / `PROGRESS.json` 中的 50 天计划**互相独立**。仅此文档记录进阶发布进度，不把归档当作用户学习完成。

- 每日执行：北京时间 08:00（Asia/Shanghai）。
- 唯一上传仓库：`Kino521/UE_DAY`，分支 `main`。
- 正文归档根目录：[engineering-notes/](engineering-notes/README.md)。
- 当前已确认最近发布：**第 131 课**（2026-12-18）。
- **下一课：第 132 课**《有了 Pak，为什么还要引入 IoStore？》。第 132–134 课仍以[Pak 课程计划](engineering-notes/lessons/packaging/PAK_SERIES.md)为准，未发布前不得计入正文。
- 用户实际学习完成与掌握：未确认。
- **新编第 15、16 课（2026-12-17）**：原历史主题和全文仍无法确认，独立新写 Texture Streaming / SVT 过渡课程，每篇各有两张自绘中文 SVG、单文件离线交互实验、编辑器练习与主题直接相关的 Epic 官方资料。历史原文未恢复，且未实测 UE5.8/Android Vulkan，用户掌握状态未确认。
- **第 13、14 课新编衔接内容（2026-12-17）**：因无法核实历史原第13/14课主题或完整正文，按第11课 RHI → 第12课 RDG 的知识依赖新写 Global Shader/Compute 与 GPU Readback，明确不标为原文恢复。各有两张自绘中文 SVG、离线交互 HTML、UE5.8 官方文档/C++ API、最近似 Epic 官方演讲。未在 UE Editor / Android 真机实测，用户学习掌握状态未确认。
- **历史第 11、12 课重建（2026-12-17）**：主题分别为 RHI、RDG，经历史对话确认；原讲义全文未能找回，已依 UE5.8 官方资料新建明确标注的“历史主题重建版”，每课附两张自绘 SVG、1 个可离线互动 HTML、阅读入口、实践与复盘。**仅记录讲义已提交，不代表复原原文，也不代表已实际学会。**
- **基础第 9、10 课配套图文与交互实验（2026-12-17）**：每课补两张中文自绘 SVG 与一份可离线使用的交互 HTML，已更新课程正文与索引；所有性能数字和宏行为均为明示的教学模型，尚未在 UE Editor / Android 真机实测。
- **基础第 7、8 课配套图文及交互演示（2026-12-17）**：每课补充两张中文自绘 SVG 和一个零依赖可交互 HTML，正文及课程目录已链接。未在 UE5.8 Editor / Android 真机运行测量，源讲义历史状态保持原记录。
- **基础第 5、6 课补齐配套资料（2026-12-17）**：各新增两张自绘中文 SVG 和一份离线可操作 HTML，已更新课文与索引；未完成 UE 编辑器和 Android 真机实测。
- **第 3、4 课配套资料已补齐（2026-12-16）**：每课新增两张中文自绘 SVG 和一个单文件离线可交互 HTML，正文及课程目录已经链接。教学图与演示不是 Editor 截图，尚未在目标 UE/Android 运行实测。

| 课程范围 | 已归档状态 | 链接 |
| --- | --- | --- |
| 001–010 基础讲义 | 已迁入 | [基础目录](engineering-notes/lessons/README.md#基础架构) |
| 011–012 | **依据历史确认主题重建，非原始讲义恢复** | [第 11 课 RHI](engineering-notes/lessons/rendering/011-rhi-render-hardware-interface.md) · [第 12 课 RDG](engineering-notes/lessons/rendering/012-rdg-render-dependency-graph.md) |
| 013–014 衔接补课 | **新编课程，原历史主题/原文均未核实；不计为旧课恢复** | [第13课 Global Shader / RDG Compute](engineering-notes/lessons/rendering/013-global-shader-compute-rdg.md) · [第14课 GPU Readback](engineering-notes/lessons/rendering/014-gpu-readback-sync-async.md) |
| 015–016 新编衔接课 | **新编，原历史主题与原文未核实；不计为旧课恢复** | [第15课：Texture Streaming](engineering-notes/lessons/rendering/015-texture-streaming-mip-budget.md) · [第16课：SVT](engineering-notes/lessons/rendering/016-streaming-virtual-texturing-tile-pool.md) |
| 017–121 历史缺失 | **原始完整讲义未找回，尚未归档** | [补传边界](engineering-notes/MIGRATION_STATUS.md) |
| 122–124 渲染 | 已迁入 | [渲染目录](engineering-notes/lessons/README.md#渲染) |
| 125–129 Pak | 已迁入 | [Pak 连载](engineering-notes/lessons/packaging/PAK_SERIES.md) |
| 130 Pak | 已发布 · 2026-12-17 | [加密与签名](engineering-notes/lessons/packaging/130-pak-encryption-signing.md) |
| 131 Pak | 已发布 · 2026-12-18 · Python 合成日志单测通过；UE 未实测 | [清单分析工具](engineering-notes/lessons/packaging/131-pak-list-audit.md) |
| 132–134 Pak | 仅课纲，未发布正文 | [课表](engineering-notes/lessons/packaging/PAK_SERIES.md) |
| W01–W06 关卡独立专题 | 已迁入 | [World 专题](engineering-notes/lessons/README.md#关卡专题) |
| 材质 EX01、《追踪一个像素》 | 已迁入正文及全部配套资源 | [材质目录](engineering-notes/lessons/README.md#材质专项) |
| 材质 M01–M12 | 仅课纲，未发布正文 | [计划](engineering-notes/lessons/materials/MATERIAL_SERIES.md) |

[全部 68 个历史文件的迁移记录](engineering-notes/MIGRATION_STATUS.md)。
