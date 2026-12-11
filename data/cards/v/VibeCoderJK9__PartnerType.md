# VibeCoderJK9/PartnerType

⭐ 4 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/VibeCoderJK9/PartnerType) · [官网](https://partnertype.com) · 个人维护

**自托管的开源 PRM：渠道伙伴管理配本地 AI 助手**

面向通过伙伴销售的公司：厂商运营伙伴计划，伙伴登记线索、按销售阶段推进到成交、佣金与打款。本地 AI 助手（Ollama）起草线索与阶段变更，但每次写入需人工单独点击确认；提供带 OAuth 2.1 的只读 MCP 端点对接 Claude，以及带密钥与限流的 REST API。自托管于自有服务器，Docker Compose 部署，PostgreSQL 行级安全隔离各伙伴数据，界面支持英语与波兰语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Ollama AI 助手起草线索与阶段变更，写入需人工确认
- 只读 MCP 端点（/mcp）支持 OAuth 2.1 连接 claude.ai 与 Claude Desktop
- 线索登记、佣金规则、打款历史等 PRM 全流程
- 每个安装为独立 Docker Compose 项目，含加密备份与恢复演练

## 适用场景

- 在自有服务器上管理渠道伙伴与线索登记
- 让伙伴门户内用本地 AI 起草线索更新
- 通过 Claude 或 REST API 只读查询伙伴数据

## 场景标签

 · 领域:企业应用/渠道伙伴管理

## 证据(README 行号)

> L21: PartnerType is partner relationship management (PRM) software for companies that sell through
> L48: - Local AI assistant (Ollama) that drafts leads and stage changes. It proposes; a person confirms
> L110: **Local first.** The assistant runs on Ollama inside your installation, with a small open model

## 星数曲线

```mermaid
xychart-beta
    title "VibeCoderJK9/PartnerType 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `be1837994a49` · [字段定义](../../DATASET.md)*
