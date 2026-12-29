# Jason-Vaughan/TangleClaw

⭐ 15 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Jason-Vaughan/TangleClaw) · [官网](https://tangle-claw.vercel.app) · 个人维护

**本机运行的多 AI 编码 agent 编排平台，供开发者管理 agent 舰队**

运行在用户自己 Mac 上的小型服务器，用于启动和监督多个 AI 编码 agent 会话：tmux 持久会话、结构化会话交接（wrap）、会话间消息交换板（Medusa）、端口注册中心（PortHub）、项目级规则注入与审批、Admin-PM 全局助手、浏览器/手机 PWA 仪表盘，并通过 Caddy 提供带 TLS 和登录的远程访问。支持 Claude Code、Codex、Antigravity、Aider、xAI Grok Build 五种本地引擎及远程 OpenClaw，为每个引擎生成其原生配置。仅支持 macOS（依赖 launchd），基于 Node.js 22 标准库，无 npm 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种本地编码引擎（Claude Code/Codex/Antigravity/Aider/Grok Build）加远程 OpenClaw 的跨引擎编排
- tmux 持久会话与结构化 wrap 实现跨设备、跨引擎的上下文延续
- Medusa 会话间消息交换板与 PortHub 端口冲突预防
- 零 npm 依赖，仅用 Node.js 22 标准库实现

## 适用场景

- 在个人 Mac 上同时管理多个 AI 编码 agent 会话
- 让多个 agent 会话按项目规则协作并避免文件与端口冲突
- 通过手机或浏览器远程查看和操控 agent 会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: TangleClaw is the layer above the agents that deals with that. It runs on your own Mac, starts and supervises each 
> L31: It works with **Claude Code, Codex, Antigravity, Aider and xAI Grok Build** locally, and with OpenClaw sessions on 
> L36: - Not a cloud service. It is a small server on your machine, written against Node.js 22's standard library: no `npm

## 星数曲线

```mermaid
xychart-beta
    title "Jason-Vaughan/TangleClaw 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6a3dfec58677` · [字段定义](../../DATASET.md)*
