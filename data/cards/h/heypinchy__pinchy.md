# heypinchy/pinchy

⭐ 194 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/heypinchy/pinchy) · [官网](https://heypinchy.com) · 个人维护

**企业自托管 AI Agent 平台：权限、审计与用户管理**

在开源 Agent 框架 OpenClaw 之上构建的企业层，补充个人运行时缺少的权限、审计、用户管理与治理能力。机制上采用插件架构按 Agent 授予工具白名单而非裸 shell 访问，动作日志以 HMAC 签名防篡改，支持 Web 与 Telegram 双通道，每个 Agent 一个机器人并沿用同一权限与审计。通过 Docker Compose 部署，可配合 Ollama 本地模型离线运行。当前处于早期开发，细粒度 RBAC 尚在路线图中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按 Agent 的工具白名单插件架构，替代裸 shell 访问
- HMAC 签名的防篡改审计日志，支持完整性验证与 CSV 导出
- Provider 管理：Anthropic、OpenAI、Google、Ollama 及 OpenAI 兼容端点
- Odoo ERP 集成（20+ 模板）与邮件、Telegram、网页搜索集成

## 适用场景

- 在受监管行业内部署不外发数据的自托管 Agent 平台
- 给团队按角色分配可用 Agent 与工具权限并留审计
- 让 Agent 以只读方式接入 Odoo ERP 处理业务流程
- 通过 Telegram 或 Web UI 让成员使用带审计的 Agent

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L23: Pinchy is an enterprise layer on top of OpenClaw — the open-source AI agent framework. OpenClaw is incredibly power
> L41: - **Role-Based Access Control** — Who can use which agent. What each agent can do. Per team, per role.
> L110: - **Docker Compose deployment** — Single command to run the full stack

## 星数曲线

```mermaid
xychart-beta
    title "heypinchy/pinchy 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-10", "2026-12-19"]
    y-axis "stars" 191 --> 195
    line [192, 193, 192, 193, 194, 194]
```

2026-11-20 192 → 2026-12-19 194（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0c381c826ce3` · [字段定义](../../DATASET.md)*
