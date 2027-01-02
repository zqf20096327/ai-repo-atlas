# FantasyAILab/f4code

⭐ 6 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/FantasyAILab/f4code) · 组织维护 · 中文 README

**给已有编码 agent 订阅者的多端 GUI，优先接入本地模型**

F4Code 是 T3 Code 的非官方分支（MIT 许可），通过 Node WebSocket 服务器统一封装用户已安装的编码 agent（Codex、Claude Code、Cursor、Grok、OpenCode 等），并向 web、Electron 桌面与 React Native 移动客户端提供同一会话线程。关键机制：自动发现本机推理服务器（Ollama、LM Studio、llama.cpp、vLLM 等）并链接 agent；每个线程可在独立 Git worktree 中工作并提交/开 PR；支持局域网/Tailscale/SSH 远程连接与端到端加密；代码中移除了遥测与分析。限制：需用户自备已登录的 agent，未发布到包注册表，非 Apple silicon 平台需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 Node WebSocket 服务器封装多个已安装的编码 agent，多端共享同一线程
- 自动发现本机 Ollama/LM Studio/llama.cpp/vLLM/SGLang 服务器并设为默认模型
- 每线程独立 Git worktree，支持 diff 审阅、提交、push 与开 PR
- 代码层面移除遥测、分析、崩溃报告与安装 ID

## 适用场景

- 用已有 Claude Code/Codex 订阅在桌面、浏览器和手机上继续同一会话
- 把编码 agent 指向本机 Ollama/LM Studio 模型，让代码不离开本机
- 在远程机器上运行 agent，通过 Tailscale/SSH 加密连接操控
- 在独立 worktree 中审阅 agent 改动并一键开 pull request

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: F4Code runs coding agents behind one fast interface. A Node WebSocket server wraps the agents you
> L73: Run a model on your own machine and connect your coding agent to a local server such as Ollama or LM Studio.
> L146: You need at least one agent installed and signed in. Install F4Code covers

## 星数曲线

```mermaid
xychart-beta
    title "FantasyAILab/f4code 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-31 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `26513235dc9c` · [字段定义](../../DATASET.md)*
