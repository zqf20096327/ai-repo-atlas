# Blandskron/KronFlow

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Blandskron/KronFlow) · [官网](https://blandskron.github.io/KronFlow/) · 组织维护

**面向企业的开源 WhatsApp 智能 CRM 平台**

BLANDSKRON 生态下的模块化多租户 CRM 平台，用于集中管理 WhatsApp 会话、联系人、商机管线与销售跟进。核心机制：每租户独立 PostgreSQL 模式隔离并附带哈希链审计；RAG 提供可追溯来源的企业上下文，AI 动作经 Human-in-the-Loop 审批（at-most-once）；支持 Baileys WhatsApp 连接器扫码配对、Docker Compose 一键启动、Google Sign-In 与 RBAC/JWT 认证。AI 供应商需自配 API key，本地模式无外部凭据即可运行。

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

- schema-per-tenant 多租户隔离，哈希链审计与自动保留策略
- RAG 上下文带来源轨迹（trazas de fuentes）的模拟器
- Human-in-the-Loop 审批队列与同意台账（ACEPTO/BAJA）
- 声明式 DAG 工作流与多智能体平台、Tool Hub、MCP

## 适用场景

- 集中管理企业的 WhatsApp 客户会话与商机管线
- 为 AI 代理接入可验证的企业知识上下文
- 需要租户数据隔离与 GDPR 类合规流程的团队
- 搭建带人工审批环节的 AI 自动化工作流

## 场景标签

`多智能体` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L8: **KronFlow** (anteriormente *Flowkron*) es una plataforma CRM inteligente, modular y multi-tenant open source del ec
> L110: - **WhatsApp:** empareja una cuenta por empresa escaneando el QR desde el CRM. El conector Baileys registra consen
> L111: - **IA / RAG:** configura `GROQ_API_KEY` en tu `.env` privado y recrea `agent` para usar Groq con `CHAT_PROVIDER=a

## 星数曲线

```mermaid
xychart-beta
    title "Blandskron/KronFlow 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 23
    line [13, 14, 15, 16, 17, 22, 18, 20, 21, 21]
```

2026-12-03 13 → 2026-12-27 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a11e598602ac` · [字段定义](../../DATASET.md)*
