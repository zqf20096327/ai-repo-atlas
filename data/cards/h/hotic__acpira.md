# hotic/acpira

⭐ 33 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/hotic/acpira) · [官网](acpira.com) · 个人维护

**给 coding agent 的原生工作台：统一运行与管理多个 agent CLI**

以 Rust 编写、基于 ACP（Agent Client Protocol）的编码 agent 工作台。同一引擎提供原生桌面应用、VS Code/Cursor/IntelliJ IDEA 插件及 iPhone/Android 配对应用。可通过 ACP 驱动 Claude Code、Codex 等 vendor CLI（保留各自 harness），内置 agent 则可接任意 OpenAI/Anthropic 兼容端点运行读取、编辑、执行命令、联网搜索与规划。支持跨 agent @ 召回委派、热插拔自扩展插件（每版需确认、可回滚）、SSH 远程目录与设备配对，无账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 连接 Claude Code/Codex 等 13+ 个 agent CLI，保留其原 harness
- 内置 agent 支持任意 OpenAI/Anthropic 兼容端点
- 插件为文件夹形式，agent 可自写插件，逐版本确认并可回滚
- 桌面/IDE/手机多端共享会话与配置（~/.acpira）

## 适用场景

- 在统一界面管理并切换多个编码 agent CLI
- 在手机上配对驱动电脑上的 agent 会话与审批
- 通过 SSH 在远程主机目录上运行 agent
- 用插件扩展 agent 的工具、MCP 服务器与专用 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  A native workbench for coding agents.
> L10: Acpira is built on ACP with a Rust core. It runs Claude Code and Codex on your own login and their own harness, or 
> L88: Acpira connects to agent CLIs through ACP and keeps model calls and execution in the selected agent. Claude Code, C

## 星数曲线

```mermaid
xychart-beta
    title "hotic/acpira 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 24 --> 34
    line [25, 26, 27, 28, 27, 29, 28, 29, 31, 32, 33, 33]
```

2026-12-04 25 → 2027-01-02 33（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `2d3d0929fe04` · [字段定义](../../DATASET.md)*
