# DareDev256/fcp-mcp-server

⭐ 173 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护

**把 Claude 接入 Final Cut Pro 读写与生成 FCPXML 时间线的 MCP 服务器**

一个 Python 实现的 MCP 服务器，通过 FCPXML 读写让 Claude 读取、编辑并生成 Final Cut Pro 时间线，无需插件或补丁。提供 15 组工具、107 种操作：剪切检测、批量标记、粗剪、关键帧与变速、基于转录的编辑、跨 NLE 导出，以及经 Apple 官方 Open Document 事件把 FCPXML 推入正在运行的 Final Cut Pro（Live Mode）。每次写入有 sha256 日志且可撤销，生成采用报价-确认模式并设单次调用上限。面向使用 Final Cut Pro 的剪辑师与开发者，要求 Python 3.10+ 与 Final Cut Pro 10.4–12.4。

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

- 15 组工具、107 种时间线操作（修剪、拆分、去静音、标记、关键帧、变速等）
- Live Mode 通过 Apple 官方 Open Document 事件零点击推送 FCPXML 进运行中的 Final Cut Pro
- 所有写入带 sha256 日志并可撤销，生成采用 quote-then-confirm 与单次调用上限
- 有理数时间表示避免任意帧率下的舍入误差

## 适用场景

- 批量去除素材静音、逐个镜头自动打标记
- 从访谈片段生成粗剪并推入 Final Cut Pro
- 基于本地 Whisper 转录做逐句剪辑编辑
- 把 Frame.io 评论转为时间线标记

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L1: # AI tools for Final Cut Pro: fcp-mcp-server
> L16: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L60: **Cut it.** 15 grouped tools, 107 operations: trims, splits, silence removal,

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 127 --> 178
    line [131, 139, 145, 147, 149, 150, 151, 154, 155, 156, 158, 159, 160, 161, 163, 166, 169, 174, 173, 173]
```

2026-11-07 131 → 2026-12-07 173（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `8a2ae81d1c2d` · [字段定义](../../DATASET.md)*
