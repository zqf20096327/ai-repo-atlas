# martianacademy/olympus-coder

⭐ 19 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/martianacademy/olympus-coder) · [官网](https://olympuscoder.com) · 组织维护

**统一托管多种 ACP 编码 Agent 的桌面工作台**

基于 Electron 的桌面与 VPS 应用，通过 ACP 协议（2.6 + MCP）接入 20 个内置及注册表共 46+ 个编码 Agent CLI，提供跨 Agent 共享的 ~/.olympus 项目记忆、线程中途切换 Agent、并行子会话编排、内置 CodeMirror 6 代码工作台、Git worktree 与逐轮检查点，以及 AES-256-GCM 端到端加密的手机/浏览器远程访问。桌面提供多平台安装包，另有零 Electron 的 headless server 脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个内置 Agent CLI 与 ACP Registry 46+ Agent，线程内切换并保留共享记忆
- 两级持久记忆 ~/.olympus 替代各厂商隔离目录
- 内置 MCP 服务器支持并行子会话 spawn/steer 与定时任务
- E2EE Cloudflare Relay 手机访问与本地 whisper.cpp 语音听写

## 适用场景

- 在同一个界面里安装、登录并轮换使用多种 AI 编码 Agent
- 让多个 Agent 共享项目记忆并并行编排子任务
- 在手机或浏览器上远程查看和审批 Agent 编码会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  One native workspace for every ACP coding agent — shared <code>~/.olympus</code> memory, parallel orchestration, bu
> L66: ## Supported Coding Agents (20 Built-In & Registry CLIs · 2.5B+ Free Tokens / Month)
> L97: ### Multi-Agent ACP Hub & Shared `~/.olympus` Brain

## 星数曲线

```mermaid
xychart-beta
    title "martianacademy/olympus-coder 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-23"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 18, 19, 19]
```

2026-11-24 15 → 2026-12-23 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0256845725e7` · [字段定义](../../DATASET.md)*
