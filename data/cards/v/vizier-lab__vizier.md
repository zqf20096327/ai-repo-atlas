# vizier-lab/vizier

⭐ 29 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/vizier-lab/vizier) · [官网](https://www.vizier.rs/) · 组织维护

**自托管的多 agent 运行时：多渠道接入、记忆与身份管理**

以单个 Rust 二进制/桌面应用运行多个 AI agent，每个 agent 可配置独立的 provider、工具、记忆与身份，通过 Discord、Telegram、REST/WebSocket API 与内置 WebUI 访问。存储采用嵌入式 SQLite，无需外部服务；提供 Markdown 记忆库（语义检索、版本历史）、SKILL.md 技能包、cron/webhook 触发任务、多用户 JWT/API key 权限管理，以及 Helm chart 用于 Kubernetes 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制运行，嵌入式 SQLite 无需外部服务
- 每个 agent 拥有独立 provider、工具、记忆与身份
- 通过 Discord/Telegram/REST/WebSocket/WebUI 多渠道接入
- Markdown 记忆库带链接图、语义检索与版本历史

## 适用场景

- 在一台自己的服务器上托管多个带记忆的 AI agent
- 让 agent 通过 Discord/Telegram 与多人交互
- 用 cron/webhook 触发定时或事件驱动的 agent 任务

## 场景标签

`多智能体` `AI 助手` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: Vizier runs many AI agents at once, each with its own provider, tools, memory and identity, and lets you reach them 
> L15: - **Providers**: every provider in the models.dev catalogue, plus Ollama, llama.cpp, ChatGPT and GitHub Copilot sig

## 星数曲线

```mermaid
xychart-beta
    title "vizier-lab/vizier 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-23"]
    y-axis "stars" 18 --> 32
    line [19, 30, 31, 29, 29]
```

2026-11-24 19 → 2026-12-23 29（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `da25d48b1460` · [字段定义](../../DATASET.md)*
