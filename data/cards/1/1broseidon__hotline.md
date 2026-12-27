# 1broseidon/hotline

⭐ 36 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/1broseidon/hotline) · [官网](https://hotline.dev) · 个人维护

**自托管的 AI agent 团队房间：桌面与手机管理多个命名队友**

Hotline 是一个开源、自托管的 AI agent 运行平台：用户以文本和语音通话的方式与多个命名的 AI 队友协作，每个队友拥有独立工作区、权限和持续会话，可通过收件箱互相交接任务，支持定时/循环任务与浏览器操作。模型可接入 Anthropic、OpenAI、Google、xAI、OpenRouter、本地 Ollama 或任意 OpenAI 兼容服务器，也可挂载 Claude Code、Codex 等 ACP 协议 agent。密钥存于系统钥匙串，沙箱基于 bwrap/系统沙箱。提供 macOS/Linux 安装脚本、Windows/.deb/.rpm 发布包与 iPhone TestFlight 应用，Android 计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多队友协作：命名队友各带工作区、权限与持续会话，通过收件箱交接任务
- 支持任意模型后端与 ACP 协议 agent（Claude Code、Codex、opencode 等）
- 每 agent 可分配 rootless Linux 桌面容器（Docker/Podman/Apple container）
- 无云中间层：手机经 Wi-Fi、VPN 或自托管端到端加密中继连接

## 适用场景

- 在自己服务器上搭建可长期运转的 AI agent 团队
- 让队友定时执行查询、监控和浏览器差事并在手机上审批
- 把笔记本电脑与家用 Linux 服务器组队共享 agent 工作间

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: else's cloud. Hotline gives you a team of your own, on your own hardware: named
> L53: - **Any model, or the agent you already pay for.** Run Hotline's built-in agent

## 星数曲线

```mermaid
xychart-beta
    title "1broseidon/hotline 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 38
    line [16, 17, 18, 20, 23, 24, 25, 32, 33, 34, 35, 36, 36]
```

2026-11-28 16 → 2026-12-27 36（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5d6952cde02f` · [字段定义](../../DATASET.md)*
