# mystoredigital/wasuite-community

⭐ 3 · JavaScript · AGPL-3.0 · 推送 2026-10-24 · [GitHub](https://github.com/mystoredigital/wasuite-community) · 组织维护

**自托管 WhatsApp 销售 CRM，含可训练 AI 机器人与人工接管**

部署在自有服务器（VPS/Docker）上的 WhatsApp 销售 CRM 套件，由 My Store Digital 以 AGPL-3.0 发布。包含 Next.js + Postgres 的 CRM（leads 看板、联系人、实时收件箱）、Node + Baileys 的机器人代理（OpenRouter 驱动、可编辑知识库、音频 Whisper 转写、多号码、防封禁策略）、统一登录，以及带 AI 评分（0–100）的机器人测试实验室。要求 OpenRouter API key；生产部署经 Dokploy/Traefik。README 注明 WhatsApp 连接非官方 API，号码可能被封禁；单装仅支持一家企业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器人聊天与人工接管（handoff），消息实时进入收件箱
- Laboratorio 用六个模拟客户测试机器人，AI 评分 0–100
- 防封禁机制：人工延迟、冷却、静默时段、按号码代理
- 数据全部留在自托管服务器，fail-closed 安全设计

## 适用场景

- 在自己的服务器上管理 WhatsApp 销售线索与客户对话
- 为小型企业配置 AI 机器人并先行测试再上线
- 需要人工随时接管 AI 会话的销售团队

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **CRM de ventas por WhatsApp con IA incluida, instalado en tu propio servidor.**
> L45: - **Agente** (`apps/agent`) — Node + Baileys. Bot con IA (OpenRouter), base de


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `31ec22f113e8` · [字段定义](../../DATASET.md)*
