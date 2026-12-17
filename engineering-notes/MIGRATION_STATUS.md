# 工程进阶课程归档迁移记录（已完成）

- 迁入日期：2026-12-16。
- 唯一写入仓库：[Kino521/UE_DAY](https://github.com/Kino521/UE_DAY)，独立连续课程目录为 `engineering-notes/`。
- 历史资料只读来源：[Kino521/UE5-Engineering-Notes](https://github.com/Kino521/UE5-Engineering-Notes)，对应原仓库提交 `b4b5d1e6b8ecf2d53b8c506a313bc000e2d8a622`。
- **源仓库已存在的 68 个受版本控制文件全部复制到 UE_DAY；最终各文件 Git Blob SHA 与源仓库一致。** 包括旧仓库的目录索引、进度、讲义、图片、HTML、ZIP、PDF、脚本和 Shader 实验资料。没有修改原仓库。

## 已归档的正式课程

| 类型 | 已存在并迁入的正文 |
| --- | --- |
| 基础 | 第 001–010 课，共 10 篇 |
| 渲染 | 第 122–124 课，共 3 篇 |
| Pak 连载 | 第 125–129 课，共 5 篇 |
| 关卡 | W01–W06，共 6 篇 |
| 材质 | EX01、《追踪一个像素》及其互动 HTML、PDF、离线 ZIP 和源码 |

共迁入上述 **26 篇有独立正文的课程/实验讲义**，以及其他配套资料。 注意，这 26 篇仅指 2026-12-16 从原仓库直接复制的历史正文；后来重建的第 11、12 课属于**新增课程**，不计入原始 68 文件的原样迁移数量。请通过 [归档首页](README.md) 和 [全量目录](lessons/README.md) 打开。

## 历史讲义缺失与后续补录（区分原始迁移和新写重建版）

- **第 011–012 课**：原始完整 Markdown 未从历史仓库找回，但可从旧对话确认第 11 课是 RHI、第 12 课是 RDG；于 2026-12-17 按官方资料重建并新建独立讲义。**这些是新写的重建版，不是原文迁移**：[第 11 课](lessons/rendering/011-rhi-render-hardware-interface.md) · [第 12 课](lessons/rendering/012-rdg-render-dependency-graph.md)。
- **第 013–014 课**：原始历史课程主题和原文均未核实。2026-12-17 新写了 [第13课 Global Shader/Compute](lessons/rendering/013-global-shader-compute-rdg.md) 和 [第14课 GPU Readback](lessons/rendering/014-gpu-readback-sync-async.md) 作为承接 RDG 的**新衔接讲义**，附 SVG 和 HTML；它们**不是原主题恢复、不是原文迁移**。未来如果找到原课，可另行核对。
- **第 015–016 课**：原始主题与全文均未核实。新写了 [Texture Streaming](lessons/rendering/015-texture-streaming-mip-budget.md) 和 [Streaming Virtual Texturing](lessons/rendering/016-streaming-virtual-texturing-tile-pool.md) 两节自绘图文、离线实验的衔接课；**不代表历史课程原题或原文恢复**，不属于 50 天体系的 Day015/016。
- **第 017–121 课**：原仓库仍缺少完整 Markdown，历史主题也未逐课核实。不能凭课号猜测历史内容，不计为已恢复。
- **第 130–134 课**：旧仓库只有[Pak 专项课纲](lessons/packaging/PAK_SERIES.md)，还不是正式已发布讲义。
- **M01–M12**：属于[材质专项课纲](lessons/materials/MATERIAL_SERIES.md)，不计作已发布正文。
- 原有 UE_DAY 的 Day001–Day050 课纲属于另一套独立学习体系；该套仅 Day001 已正式发布。
- **发布 ≠ 已学习 ≠ 已掌握**：实际学习掌握状态尚未确认。

接下来每日开放式课程继续从实际首个未发布的进阶课号开始（预计第 130 课），不设 50 天上限。更新记录见 [ADVANCED_PROGRESS.md](../ADVANCED_PROGRESS.md)。
