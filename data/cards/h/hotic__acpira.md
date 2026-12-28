# hotic/acpira

⭐ 33 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hotic/acpira) · [官网](acpira.com) · 个人维护

**编码 agent 的原生工作台：运行多个 agent CLI 与内置 agent**

以 Rust 编写、基于 ACP 协议的编码 agent 工作台：可运行 Claude Code、Codex 等官方 agent CLI（保留其各自 harness），并提供自带 agent 接任意 OpenAI 或 Anthropic 兼容端点。同一引擎驱动桌面应用、VS Code/Cursor/IntelliJ IDEA 插件及 iPhone/Android 配对手机端。支持跨 agent @ 调用、热插拔插件（agent 可自拟插件并需逐版本确认）、SSH 远程文件夹与扫码配对。桌面应用提供 macOS/Windows/Linux 安装包。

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

- 通过 ACP 运行 13+ 种编码 agent CLI，保留各家 harness 与上下文管理
- 内置 agent 可接任意 OpenAI/Anthropic 兼容模型端点
- 热插拔自扩展插件：agent 起草、用户逐版本确认、可回滚、有安全模式
- 扫码配对手机驱动桌面会话，无需账号，端到端加密

## 适用场景

- 在统一界面管理多个编码 agent 的会话与审批
- 用手机远程批准 agent 的计划与命令执行
- 在 SSH 主机上打开文件夹并调用该主机上安装的 agent
- 用插件为 agent 添加工具、MCP 服务器或专用 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  A native workbench for coding agents.
> L9: Acpira is built on ACP with a Rust core. It runs Claude Code and Codex on your own login and their own harness, or i
> L87: Acpira connects to agent CLIs through ACP and keeps model calls and execution in the selected agent. Claude Code, C

## 星数曲线

```mermaid
xychart-beta
    title "hotic/acpira 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 21 --> 34
    line [22, 23, 25, 26, 27, 28, 27, 29, 28, 29, 31, 32, 33]
```

2026-11-29 22 → 2026-12-28 33（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9e8371b128fa` · [字段定义](../../DATASET.md)*
