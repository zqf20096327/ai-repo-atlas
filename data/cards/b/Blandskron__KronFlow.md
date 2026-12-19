# Blandskron/KronFlow

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Blandskron/KronFlow) · [官网](https://blandskron.github.io/KronFlow/) · 组织维护

**开源多租户智能 CRM：管理 WhatsApp 会话与 AI 代理的商业跟进**

BLANDSKRON 生态的开源多租户 CRM 平台，集中管理 WhatsApp 对话、联系人与商机管线，提供带可验证企业上下文的 RAG 建议、Human-in-the-Loop 治理与多代理平台。架构上按租户使用独立 PostgreSQL schema（含哈希链审计与自动保留策略），后端为 Django/FastAPI 微服务，前端 Angular 21，通过 Docker Compose 启动；本地模式下代理响应与 WhatsApp 连接器无需外部凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户 schema 隔离，含哈希链审计与 ARCOP-B 数据主体流程（export/rectify/erase 等）
- RAG 模拟器提供来源轨迹，AI 动作经 at-most-once 人工审批
- WhatsApp 通过 Baileys 连接器配对，登记 ACEPTO/BAJA 同意
- 声明式 DAG 工作流与 Tool Hub、Webchat、MCP 集成

## 适用场景

- 企业集中管理各租户的 WhatsApp 商务对话与商机
- 在人工审批治理下运行带企业上下文的 AI 代理回复
- 需要按租户隔离数据和审计追溯的 CRM 部署

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: **KronFlow** (anteriormente *Flowkron*) es una plataforma CRM inteligente, modular y multi-tenant open source del ec
> L108: - **WhatsApp:** empareja una cuenta por empresa escaneando el QR desde el CRM. El conector Baileys registra consen
> L109: - **IA / RAG:** configura `GROQ_API_KEY` en tu `.env` privado y recrea `agent-core` para usar Groq con `CHAT_PROVI

## 星数曲线

```mermaid
xychart-beta
    title "Blandskron/KronFlow 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 12 --> 23
    line [13, 14, 15, 16, 17, 22, 18, 18]
```

2026-12-03 13 → 2026-12-19 18（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b8f6e402cc3c` · [字段定义](../../DATASET.md)*
