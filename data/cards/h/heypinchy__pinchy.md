# heypinchy/pinchy

⭐ 194 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/heypinchy/pinchy) · [官网](https://heypinchy.com) · 个人维护

**基于 OpenClaw 的企业级自托管 AI agent 平台**

Pinchy 在开源 agent 框架 OpenClaw 之上提供团队/企业层能力：基于 allow-list 的按 agent 工具权限、基于角色的访问控制、HMAC 签名且可验证的审计日志、多用户与组管理、知识库 agent、Web 与 Telegram 两种聊天通道。集成 Odoo ERP、Gmail/Microsoft 365/IMAP 邮件、Brave 网页搜索。通过 Docker Compose 一条命令部署，可配置 Anthropic、OpenAI、Google、Ollama 及任意 OpenAI 兼容端点，支持完全离线运行。README 自述处于早期开发阶段，细粒度 RBAC 与插件市场尚在路线图。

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

- 按 agent 的工具 allow-list 权限模型，替代裸 shell 访问
- HMAC 签名的防篡改审计日志，支持完整性校验与 CSV 导出
- 模型无关：Anthropic/OpenAI/Google/Ollama 及任意 OpenAI 兼容端点
- Docker Compose 一条命令部署，预构建镜像，无构建步骤

## 适用场景

- 在受监管行业内部署数据不出内网的 agent 平台
- 给团队提供带权限与审计的 agent 聊天入口（Web/Telegram）
- 让 agent 以受控权限读写 Odoo ERP 与公司邮箱

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  Self-hosted AI agent platform built on OpenClaw.
> L23: Pinchy is an enterprise layer on top of OpenClaw — the open-source AI agent framework. OpenClaw is incredibly power
> L40: - **Plugin Architecture** — Agents get scoped tools, not raw shell access. A "read Odoo sales orders" tool, not `ex

## 星数曲线

```mermaid
xychart-beta
    title "heypinchy/pinchy 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-10", "2026-12-20"]
    y-axis "stars" 191 --> 195
    line [192, 193, 192, 193, 194, 194]
```

2026-11-21 192 → 2026-12-20 194（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `38a87558bdf1` · [字段定义](../../DATASET.md)*
