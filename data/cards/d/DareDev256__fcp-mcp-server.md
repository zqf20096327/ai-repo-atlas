# DareDev256/fcp-mcp-server

⭐ 173 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护

**让 Claude 读写与编辑 Final Cut Pro 时间线（FCPXML）的 MCP server**

以 MCP server 形式运行的工具，读取 Final Cut Pro 导出的 FCPXML 并生成可回导的 XML：提供 15 组共 102 个操作，覆盖剪切、拆分、静音删除、标记、粗剪、关键帧与变速曲线、转录编辑及跨 NLE 导出。写操作带 sha256 日志且可撤销，生成类操作采用报价后确认机制并设单次上限。通过 uvx 或 pip 安装，支持 Live Mode 经 Apple 事件推送至运行中的 Final Cut Pro；macOS 专用，需 FCP 10.4–12.4。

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

- 15 组工具 / 102 个时间线操作（修剪、标记、粗剪、关键帧、变速）
- 全部写操作带 sha256 日志、可撤销，生成采用 quote-then-confirm 与单次上限
- Live Mode 经 Open Document Apple 事件推送 FCPXML 至运行中的 Final Cut Pro
- 时间值全程以有理分数表示，避免帧率舍入误差

## 适用场景

- 让 Claude 批量删除静音段、按转录或节拍加标记
- 生成粗剪后直接推送到运行中的 Final Cut Pro
- 对婚礼等项目时间线做健康检查与批量 QC
- 把 Frame.io 评论转成标记

## 场景标签

 · 领域:视频剪辑工具/AI 工作流

## 证据(README 行号)

> L14: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L217: - **Not a plugin** — it doesn't run inside Final Cut Pro

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 127 --> 178
    line [131, 139, 145, 147, 149, 150, 151, 154, 155, 156, 158, 159, 160, 161, 163, 166, 169, 174, 173]
```

2026-11-02 131 → 2026-12-05 173（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `203126fe36a1` · [字段定义](../../DATASET.md)*
