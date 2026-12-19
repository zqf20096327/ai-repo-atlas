# JiangNanGenius/floe-agent

⭐ 621 · Swift · MPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/JiangNanGenius/floe-agent) · [官网](https://www.floe-agent.com/) · 个人维护 · 中文 README

**以 iPad 为核心的设备端开源 AI 工作台：代码、文档与设计**

面向 iOS/iPadOS、Android 与 Mac 的开源 AI Agent 工作台，支持 BYOK 接入自有云端模型，兼容机型可用 Apple 系统模型或 Beta 本地模型做设备端推理。内置设备端 Linux 运行时可执行 shell、Python、Node.js 与本地 web 服务器，提供 2D 图纸与原生 3D 编辑、PDF 批注与 DOCX/XLSX/PPTX 编辑、画布媒体、语音会议转录及 Skill Hub/MCP 技能管理。iOS 需 iOS 26+，Android 需 9+ ARM64，Mac 需 Apple silicon 与 macOS 15+；维护方不提供模型 API 或托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端 Linux 运行 shell/Python/Node.js 与本地 web 服务器
- BYOK 云端模型 + Apple 系统模型 + Beta 本地模型推理
- iOS/iPadOS 上的 2D 图纸与原生 3D 模型编辑
- Skill Hub 技能发现与 MCP、自动化服务连接

## 适用场景

- 在 iPad 上对话生成并预览网页、直接改 HTML 刷新查看
- 用 Apple Pencil 批注 PDF 并让文档助手解释选区
- 在设备端跑 Python 分析数据并排版导出 PDF 报告
- 连接自有模型 API 在手机/平板上做语音会议记录与整理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  An open-source AI workspace for code, documents and design. Bring your own model.
> L80: Inspect tool calls, open generated files and review Git changes in the same task. Run shell commands, Python, Node.
> L120: For AI, connect your own cloud provider using an API key (**BYOK: bring your own key**). Supported iOS/iPadOS devi

## 星数曲线

```mermaid
xychart-beta
    title "JiangNanGenius/floe-agent 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 439 --> 663
    line [457, 458, 461, 477, 489, 495, 502, 509, 528, 539, 552, 563, 570, 582, 594, 611, 628, 631, 634, 640, 645, 609, 619, 620, 621]
```

2026-11-20 457 → 2026-12-19 621（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7b32137cb98c` · [字段定义](../../DATASET.md)*
