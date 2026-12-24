# gonni/bridge

⭐ 6 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gonni/bridge) · 个人维护 · 中文 README

**浏览器工作台：远程管理 Claude Code 会话与本地 GPU 模型**

运行在 Mac 上、通过浏览器（含手机）远程访问的编码工作台。每个会话是一个真实 Claude Code 进程，按会话选择驱动模型（Claude、自建 GPU 上经 Anthropic 兼容网关服务的模型、Codex CLI）。内置 GPU/LLM 监控（利用率、显存、任务队列、token 计量）、任务地图（由本地模型维护话题-步骤图）、今日进度与工作画像分析，另提供终端、文件、git diff、MCP 服务器管理等面板。界面提供英文与韩文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每会话可选模型：Claude、本地模型（如经 LiteLLM 前置 vLLM 的网关）或 Codex
- GPU/LLM 监控：利用率、功耗、按属主分列的 VRAM、任务队列与 token 计量（读取 vLLM /metrics）
- 任务地图：话题-步骤树形图，本地模型将自然语言指令转为可撤销的图操作
- GPU 可通过 SSH 读取，机器上无需安装任何组件

## 适用场景

- 在手机或异地浏览器上远程驱动 Claude Code 编码会话
- 一块 GPU 同时服务多个本地模型时监控显存与排队任务
- 多个并行会话时追踪各自进展与待决事项

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A browser workbench for Claude Code and your local LLM — built for fully remote development.**
> L48: |Composer with model, permission and effort selectors|The composer carries four selectors: **engine** (Claude, a lo
> L151: Claude Code's (user and local scope in `~/.claude.json`, a project's `.mcp.json`) and edits it through

## 星数曲线

```mermaid
xychart-beta
    title "gonni/bridge 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-23 6 → 2026-12-24 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ca8d21eaac60` · [字段定义](../../DATASET.md)*
