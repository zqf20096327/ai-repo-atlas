# cyanide-burnout/TurboJedi

⭐ 50 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/cyanide-burnout/TurboJedi) · 个人维护

**给 Linux 运维/开发者的 journald TUI 日志查看器，内置 LLM 分析**

基于 Turbo Vision 的 systemd journal TUI 查看器：每个窗口是独立 journal 客户端，支持按 unit/级别/字段/时间/PCRE2 正则过滤、尾部跟随、时间线视图、多机日志（SSH/NFS 挂载）、书签与 INI 布局。AI 部分：内置 LLM 客户端 Arrakis 解释选中条目、窗口错误或书签，可提问对话，模型可自行读取更多日志；自带 0.5–5GB 的小型专用模型本地 CPU 运行；另提供 MCP server 把窗口开放给 Claude Code 等 agent。Lua 5.4/5.5 插件可扩展 Actions 菜单与 Watches。需要 systemd（Alpine 不支持）。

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

- 多窗口独立过滤的 journald TUI，支持 PCRE2 正则与多机日志
- Arrakis LLM 客户端解释条目/错误，支持本地 llama.cpp/Ollama/vLLM 与 OpenAI/Anthropic/Gemini API
- 自研 0.5–5GB 日志解释小模型本地 CPU 运行，一条命令自动选型部署
- MCP server（turbojedi-mcp.py）把打开的窗口开放给 AI agent 操作
- Lua 插件扩展条目动作与 Watches 监听

## 适用场景

- 在终端多窗口筛选并跟踪 systemd 日志与错误
- 让本地小模型解释报错日志的根因与排查建议
- 用 Claude Code 等 agent 通过 MCP 定位屏幕上的日志条目
- 用 Lua 插件定制日志条目的动作与实时监听

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Turbo Journald Interface (J[e]DI) — a TUI log viewer of the systemd journal (journald) in Turbo Vision, with AI-powe
> L13: - **TurboJedi asks a model itself.** Arrakis, a client of LLMs built in, explains the entries you mark, the errors 
> L85: - AI agents: every instance offers its workspace on the system bus, and `turbojedi-mcp.py` gives it to an agent suc

## 星数曲线

```mermaid
xychart-beta
    title "cyanide-burnout/TurboJedi 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-17", "2027-01-01"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-12-03 48 → 2027-01-01 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4fe06589d8b5` · [字段定义](../../DATASET.md)*
