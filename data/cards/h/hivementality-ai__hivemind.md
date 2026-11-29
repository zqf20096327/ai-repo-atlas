# hivementality-ai/hivemind

⭐ 91 · Ruby · AGPL-3.0 · 推送 2026-11-12 · [GitHub](https://github.com/hivementality-ai/hivemind) · [官网](https://hivementality.ai) · 组织维护

**自托管多智能体团队平台：让 AI agent 协作、用工具、接入消息渠道**

自托管的开源多智能体平台，通过一条安装脚本或 docker compose 启动，提供本地 Web 界面与安装向导。内置 40+ 工具（shell、浏览器、Jira、邮件、MCP 客户端等）、150+ 智能体模板、13 个消息渠道集成，每个 agent 有独立 bot 身份。核心机制是容器沙箱隔离：agent 代码运行在无宿主机访问的容器中，凭据经 AES-256-GCM 加密存储，配有网络出站控制与只追加审计日志。支持 Anthropic/OpenAI/Gemini/Ollama 及 OpenAI 兼容提供商，可复用 Anthropic Pro/Max 订阅的 OAuth 认证。技术栈为 Rails + Docker Compose。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 内置工具与 150+ 智能体模板（18 个类别）
- 容器沙箱隔离：零宿主机访问、凭据加密、网络出站控制、审计日志
- 13 个消息渠道集成，每个 agent 有独立 bot 身份
- agent 运行时自建工具与技能，兼容 OpenClaw SKILL.md 格式

## 适用场景

- 自托管运行多个协作 AI agent 团队
- 让 agent 接入 Slack/Discord/WhatsApp 等团队消息渠道
- 在沙箱环境中运行需要 shell、浏览器、邮件等工具的 agent
- 从 OpenClaw 一键迁移现有 agent 工作区

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6:  40+ tools. 150+ templates. 13 channels. One command.
> L56: The tipping point was when Anthropic announced they were blocking OAuth keys except through the SDK. The tools we w
> L71: - **Security-first** — fully sandboxed (zero host access), vault-encrypted credentials (AES-256-GCM), workspace iso

## 星数曲线

```mermaid
xychart-beta
    title "hivementality-ai/hivemind 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-29"]
    y-axis "stars" 85 --> 92
    line [86, 87, 86, 89, 90, 91, 91]
```

2026-10-27 86 → 2026-11-29 91（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `7f4336d2b017` · [字段定义](../../DATASET.md)*
