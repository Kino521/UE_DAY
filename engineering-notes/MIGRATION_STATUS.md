# 已有 UE5 工程讲义补传记录

日期：2026-12-16。目标仓库：[Kino521/UE_DAY](https://github.com/Kino521/UE_DAY)，仅写入此仓库。
历史只读来源：[Kino521/UE5-Engineering-Notes](https://github.com/Kino521/UE5-Engineering-Notes)，快照提交 `b4b5d1e6b8ecf2d53b8c506a313bc000e2d8a622`。

## 本次已迁入

- 基础讲义：第 001–010 课，共 10 篇，`lessons/foundations/`。
- 渲染讲义：第 122–124 课，共 3 篇，`lessons/rendering/`。
- Pak 连载：第 125–129 课，共 5 篇，`lessons/packaging/`。
- World/关卡独立专题：W01–W06，共 6 篇，`lessons/world/`。
- 材质：EX01、《追踪一个像素》、源代码与图像资料，`lessons/materials/`。
- 完整迁入旧仓库 68 个受版本控制文件中的 **66 个**；其中 65 个逐字节保持原内容，材质《追踪一个像素》README 为修复下面的大文件链接而有定向修改。
- 以上复制文件均保留旧仓库相对层级，课程索引及内部相对链接可以在该目录独立使用。

## 仍未复制的两份大文件

下列二进制文件本次 GitHub 连接器的大文件上传出现连接错误，**尚未存储在 UE_DAY**。为避免 Markdown 链接失效，材质 README 临时指向原仓库源文件：

- [PDF：trace-a-pixel.pdf](https://github.com/Kino521/UE5-Engineering-Notes/blob/main/lessons/materials/trace-a-pixel/trace-a-pixel.pdf)（约 4.9 MB）
- [离线 ZIP：pixel-lab.zip](https://github.com/Kino521/UE5-Engineering-Notes/blob/main/lessons/materials/trace-a-pixel/pixel-lab.zip)（约 6.8 MB）

配套的 `pixel-lab.html`、图片、脚本、HLSL、实验文本已复制。上述两份文件必须在后续迁入成功、校验 SHA 后，才能改为本仓库相对链接。

## 已写与计划的边界

- 此次只复制 GitHub 源仓库实际存在的文件；没有补造不存在的讲义。
- **第 011–121 课**：源仓库没有可供逐文件核验的完整 Markdown 讲义。本次不把它们声称为已迁入，部分内容可能仅存在于以前的聊天讲课记录中。
- **第 130–134 课**：在 `lessons/packaging/PAK_SERIES.md` 中属于课程计划，尚非正式已发布正文。
- **M01–M12**：材质专项课纲，不是已发布讲义。
- 已发布不等于学习者已完成：任何课程的个人学习完成状态均为未确认。

本归档不修改源仓库；原 Day001–Day050 课纲及进度保存在 UE_DAY 原目录。
