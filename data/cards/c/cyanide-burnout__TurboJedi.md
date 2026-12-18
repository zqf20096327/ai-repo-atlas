# cyanide-burnout/TurboJedi

⭐ 50 · C++ · MIT · 推送 2026-12-12 · [GitHub](https://github.com/cyanide-burnout/TurboJedi) · 个人维护

**给 Linux 运维的 journald TUI 查看器，内置 LLM 解读日志**

基于 Turbo Vision 的 systemd journal TUI 查看器，每个窗口是独立的 journal 客户端，支持字段/级别/时间/正则过滤、跟踪与暂停、时间线视图、布局持久化与 Lua 5.4 插件。AI 部分双向：内置 Arrakis 客户端解释选中条目、窗口错误与书签，可接 llama.cpp/Ollama/vLLM 本地模型或 OpenAI/Anthropic API，也提供 0.5–5GB 的专用小模型经 llama-server 本地运行；同时经 turbojedi-mcp.py 的 MCP 服务器把打开的窗口暴露给 Claude Code 等 agent。需 systemd-journal 组权限读全量日志；Alpine 等无 systemd 平台不可用。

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

- 多窗口独立过滤的 journald TUI 查看器，支持 PCRE2 正则与时间线
- Arrakis LLM 客户端解释条目/错误/书签，支持多模型配置对比
- 自带 0.5–5GB 日志专用小模型，经 llama-server 全程本地运行
- turbojedi-mcp.py MCP 服务器把窗口开放给 AI agent，Lua 5.4 可写插件

## 适用场景

- 在终端里多窗口跟踪系统日志并按 unit/级别过滤
- 让本地模型解释窗口中的报错和可能的根因
- 用 Claude Code 等 agent 通过 MCP 定位屏幕上的日志条目
- 写 Lua 插件给日志条目添加自定义操作

## 场景标签

 · 领域:系统运维/日志工具

## 证据(README 行号)

> L3: Turbo Journald Interface (J[e]DI) — a TUI log viewer of the systemd journal (journald) in Turbo Vision, with AI-powe
> L13: - **TurboJedi asks a model itself.** Arrakis, a client of LLMs built in, explains the entries you mark, the errors 
> L26: - **An agent asks TurboJedi.** `turbojedi-mcp.py`, a server of the Model Context Protocol, gives Claude Code, Codex

## 星数曲线

```mermaid
xychart-beta
    title "cyanide-burnout/TurboJedi 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-17", "2026-12-18"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-26 48 → 2026-12-18 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4522d896ce93` · [字段定义](../../DATASET.md)*
