# hotic/acpira

⭐ 29 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hotic/acpira) · [官网](acpira.com) · 个人维护 · 中文 README

**编程 agent 的原生工作台：统一运行多种 coding agent 与内置 agent**

以 Rust 核心构建、基于 ACP（Agent Client Protocol）的工作台：可运行 Claude Code、Codex 等官方 agent CLI（保留其各自 harness），并自带一个内置 agent，可接任意 OpenAI 或 Anthropic 兼容端点。同一引擎支撑桌面应用、VS Code/Cursor/IntelliJ IDEA 插件及 iPhone/Android 配对应用；提供跨 agent 委派（@name）、热插拔可自扩展插件、SSH 远程文件夹与设备配对、会话内 diff/审批/排队等执行记录机制。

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

- 通过 ACP 接入 Claude Code、Codex、Kimi Code 等多种官方 agent CLI，各自保留其 harness
- 内置 agent 支持任意 OpenAI 或 Anthropic 兼容端点
- 热插拔插件系统：agent 可自行起草插件，每个版本需确认、可回滚，带安全模式
- SSH 远程文件夹与手机扫码配对，无需账号，LAN/Tailscale/中继均端到端加密

## 适用场景

- 在一个界面中集中管理多个编程 agent 的会话与执行记录
- 为只有 API 没有官方 CLI 的模型使用内置 agent 完成读写代码与运行命令
- 通过手机远程查看和驱动电脑上的 agent 会话、审批与终端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  A native workbench for coding agents.
> L11: Acpira is built on ACP with a Rust core. It runs Claude Code and Codex on your own login and their own harness, or 
> L89: Acpira connects to agent CLIs through ACP and keeps model calls and execution in the selected agent. Claude Code, C

## 星数曲线

```mermaid
xychart-beta
    title "hotic/acpira 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 20 --> 30
    line [21, 23, 22, 23, 25, 26, 27, 28, 27, 29, 28, 29, 29]
```

2026-11-26 21 → 2026-12-25 29（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e6a988098685` · [字段定义](../../DATASET.md)*
