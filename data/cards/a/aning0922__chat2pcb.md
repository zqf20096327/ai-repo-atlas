# aning0922/chat2pcb

⭐ 40 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/aning0922/chat2pcb) · 个人维护 · 中文 README

**让 AI agent 为嘉立创 EDA 生成可编辑原理图与 PCB 布线**

面向嘉立创 EDA 专业版的本地 CLI 与 MCP 服务器，用户以自然语言描述需求，由 Codex CLI、Claude Code 或 DeepSeek Harness 等 agent 客户端调用其 37 个工具，生成元件选型、引脚分配、布线计划，并输出可编辑的 .eprj2 工程、Gerber、NC 钻孔、BOM 与贴片数据。完整流程需 Apple silicon、macOS 上的嘉立创 EDA Pro 及官方 CLI；预览版不覆盖四/六层板、市电与电机功率级，也不代下单。Alpha 0.12.0-alpha.2，MIT 许可，社区独立项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 CLI 与 MCP 服务器，提供 37 个工具，支持 stdio 客户端接入
- 从 JSON brief 生成计划，输出可编辑工程、Gerber、钻孔、BOM 与贴片数据
- 支持 Codex CLI、Claude Code、DeepSeek Harness 一键配置 profile
- 提供离线 plan 模式示例，无需 agent、编辑器或账号

## 适用场景

- 用自然语言描述需求让 agent 生成小型两层板的原理图与布线
- 在嘉立创 EDA Pro 中继续编辑 AI 生成的板子并导出打样文件
- 离线先跑 design-board 计划模式查看选型与布线表

## 场景标签

 · 领域:电子设计自动化/硬件开发工具

## 证据(README 行号)

> L43: **Alpha · 0.12.0-alpha.2** · MIT · Local CLI and MCP · Codex CLI, Claude Code, dsh
> L82: Ask the agent to call `jlc_eda_doctor`. Check for `0.12.0-alpha.2`, **37 tools** and `editorConnected: true`. Other
> L96: A full run needs **Apple silicon**, a closed blank `.eprj2` template, library access, a pinned external solver and 

## 星数曲线

```mermaid
xychart-beta
    title "aning0922/chat2pcb 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 7 --> 43
    line [10, 25, 30, 33, 40]
```

2026-12-18 10 → 2026-12-22 40（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2985de131187` · [字段定义](../../DATASET.md)*
