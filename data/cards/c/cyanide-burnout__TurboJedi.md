# cyanide-burnout/TurboJedi

⭐ 49 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/cyanide-burnout/TurboJedi) · 个人维护

**systemd journal 的 TUI 日志查看器，内置 LLM 客户端解释日志**

基于 Turbo Vision 的 journald TUI 查看器：每个窗口是独立的 journal 客户端，支持按 unit、级别、时间、正则等过滤，多窗口并排、时间线视图、Lua 5.4 插件与 Watches。AI 部分：内置 Arrakis LLM 客户端解释条目与错误、给出根因排查建议，支持 OpenAI/Anthropic 兼容 API 及本地 llama.cpp/Ollama/vLLM，自带 0.5-5GB 的日志解释专用小模型（CPU 本地运行）；另以 MCP server 向 Claude Code、Codex 等 agent 开放当前窗口。需 systemd，Alpine 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Arrakis LLM 客户端解释条目/错误并支持追问对话
- 可记录大模型输出作为自有小模型训练数据
- 自带日志专用小模型（0.5-5GB，CPU 本地运行，一键脚本配置 llama-server）
- MCP server 将打开的窗口开放给 Claude Code/Codex 等 agent

## 适用场景

- 在终端里多窗口跟踪系统日志并只读感兴趣的 unit
- 让模型解释报错条目并给出排查建议
- 通过 AI agent 远程定位屏幕上的日志条目
- 用 Lua 插件为日志条目添加自定义操作

## 场景标签

 · 领域:运维/日志工具

## 证据(README 行号)

> L3: Turbo Journald Interface (J[e]DI) — a TUI log viewer of the systemd journal (journald) in Turbo Vision, with AI-powe
> L13: - **TurboJedi asks a model itself.** Arrakis, a client of LLMs built in, explains the entries you mark, the errors 
> L26: - **An agent asks TurboJedi.** `turbojedi-mcp.py`, a server of the Model Context Protocol, gives Claude Code, Codex

## 星数曲线

```mermaid
xychart-beta
    title "cyanide-burnout/TurboJedi 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-07"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-11-26 48 → 2026-12-07 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `90d2dc6e4eae` · [字段定义](../../DATASET.md)*
