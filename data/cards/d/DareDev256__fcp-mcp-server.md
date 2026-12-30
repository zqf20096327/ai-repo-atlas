# DareDev256/fcp-mcp-server

⭐ 202 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护 · 中文 README

**连接 Claude 与 Final Cut Pro 的 MCP 服务器，读写真实时间线**

一个 MCP 服务器，把 Claude 接入 Final Cut Pro：读取与写入 FCPXML，无需插件或补丁。提供 15 组共 124 个操作，覆盖修剪、分割、静音移除、标记、转写编辑、粗剪、关键帧、多机位对齐、跨 NLE 导出，以及推送到运行中的 Final Cut Pro。每次写入带 sha256 日志并可撤销，生成采用先报价后确认、按次限额的机制；带 195 项对抗输入安全测试与沙盒写入。需 Python 3.10+ 与 macOS 上的 Final Cut Pro 10.4–12.4，面向使用 Claude 的剪辑师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 组工具、124 个操作读写 FCPXML，无插件无补丁
- 每次写入带 sha256 日志、可撤销；生成走 quote-then-confirm 流程
- MCP Apps 内联时间线视图，剪辑前后帧可预览检查
- 转写驱动的剪辑：章节标记、重拍移除、字幕与 SRT 导出

## 适用场景

- 用一句话让 Claude 完成粗剪、去除静音并批量加标记
- 从转写文本生成章节标记或字幕文件
- 把 Frame.io 评论转成时间线标记
- 对时间线做健康检查并修复闪帧等问题

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: # AI tools for Final Cut Pro: fcp-mcp-server
> L16: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L68: **Cut it.** 15 grouped tools, 124 operations: trims, splits, silence removal,

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 160 --> 205
    line [163, 166, 169, 174, 173, 175, 182, 184, 186, 185, 186, 187, 189, 190, 192, 194, 195, 198, 199, 202]
```

2026-12-01 163 → 2026-12-30 202（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0fbfdaac54d7` · [字段定义](../../DATASET.md)*
