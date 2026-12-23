# cyanide-burnout/TurboJedi

⭐ 50 · C++ · MIT · 推送 2026-12-12 · [GitHub](https://github.com/cyanide-burnout/TurboJedi) · 个人维护

**给 Linux 运维的 journald TUI 日志查看器，内置 LLM 解释日志**

基于 Turbo Vision 的终端多窗口 journal 查看器：每个窗口有独立过滤器（unit/级别/正则等），支持跟随尾部、暂停、时间线、书签、Lua 5.4/5.5 插件与 watches。AI 部分有两条路径：内置 LLM 客户端 Arrakis 解释选中条目/错误并回答提问，可用本地 llama.cpp/Ollama/vLLM、OpenAI/Anthropic API 或 ChatGPT Plus/Pro 订阅登录；另提供 MCP 服务器 turbojedi-mcp.py，把打开的窗口开放给 Claude Code、Codex 等 agent。提供 deb/rpm/pacman 安装包与源码构建。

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

- 多窗口独立过滤的 journald TUI 查看器，支持跟随/暂停与时间线
- 内置 LLM 客户端 Arrakis：解释条目、找根因、可追问，支持本地与云端模型
- 自带 0.5–5GB 的日志专用小模型，一条脚本在本地 CPU 部署
- MCP 服务器将窗口开放给 Claude Code/Codex 等 agent 操作

## 适用场景

- 在终端里多窗口查看并过滤系统 journal 日志
- 让本地模型解释报错日志并给出排查建议
- 让 AI agent 通过 MCP 定位屏幕上的日志条目
- 用 Lua 插件扩展条目操作与日志监控

## 场景标签

 · 领域:系统工具/日志分析

## 证据(README 行号)

> L3: Turbo Journald Interface (J[e]DI) — a TUI log viewer of the systemd journal (journald) in Turbo Vision, with AI-powe
> L13: - **TurboJedi asks a model itself.** Arrakis, a client of LLMs built in, explains the entries you mark, the errors 
> L26: - **An agent asks TurboJedi.** `turbojedi-mcp.py`, a server of the Model Context Protocol, gives Claude Code, Codex

## 星数曲线

```mermaid
xychart-beta
    title "cyanide-burnout/TurboJedi 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-17", "2026-12-23"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-26 48 → 2026-12-23 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e051460d8124` · [字段定义](../../DATASET.md)*
