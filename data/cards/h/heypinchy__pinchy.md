# heypinchy/pinchy

⭐ 194 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/heypinchy/pinchy) · [官网](https://heypinchy.com) · 个人维护

**面向企业的自托管 AI agent 平台，基于 OpenClaw 添加权限与审计**

在开源 agent 框架 OpenClaw 之上提供企业层：补足多用户管理、角色访问控制、HMAC 签名的审计日志、按 agent 粒度的工具权限白名单。支持 Web 与 Telegram 两种对话入口，集成邮件（Gmail/Microsoft 365/IMAP）、Odoo ERP、Brave 网页搜索。通过 Docker Compose 部署，无构建步骤，可搭配 Ollama 本地模型完全离线运行。AGPL-3.0 许可，部分功能（分组、按用户成本报表）标注为 Enterprise。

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

- 基于 OpenClaw Gateway，按 agent 授予受限工具而非 shell 访问
- HMAC 签名的加密审计日志，支持完整性校验与 CSV 导出
- Docker Compose 单命令部署，预构建镜像，可配合 Ollama 离线运行
- 内置 Odoo ERP 集成与 20+ 模板，邮件与 Telegram 通道

## 适用场景

- 在欧盟合规要求下于公司内部自托管 AI agent
- 让团队成员通过 Web 或 Telegram 使用受权限约束的 agent
- 让 agent 读写 Odoo ERP 数据并保留操作审计记录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L23: Pinchy is an enterprise layer on top of OpenClaw — the open-source AI agent framework. OpenClaw is incredibly power
> L38: Pinchy wraps OpenClaw into something enterprises can trust:
> L43: - **Web & Telegram** — Reach agents in a web UI or from Telegram on your phone. One bot per agent, with the same pe

## 星数曲线

```mermaid
xychart-beta
    title "heypinchy/pinchy 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-10", "2026-12-17"]
    y-axis "stars" 191 --> 195
    line [192, 193, 192, 193, 194, 194]
```

2026-11-18 192 → 2026-12-17 194（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `357da2761452` · [字段定义](../../DATASET.md)*
