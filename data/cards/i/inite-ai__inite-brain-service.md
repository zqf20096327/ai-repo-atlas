# inite-ai/inite-brain-service

⭐ 48 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/inite-ai/inite-brain-service) · [官网](https://brain.inite.ai) · 组织维护 · 中文 README

**给 AI agent 提供双时态知识图谱长期记忆的服务**

以服务形式部署的 agent 记忆系统：先原文存储对话与文档，再在后台抽取为带出处、带双时钟（有效时间/认知时间）的类型化图谱事实；检索采用 dense、BM25 与图混合搜索，按问题切分 facet 与时间窗，交叉编码器重排，回答需逐句引用且校验不通过时弃答。支持多租户隔离、userId 隐私围栏、GDPR 式 forget_entity 删除与 HMAC 墓碑。通过 MCP 与 REST 接入，harness 模式下无需模型 key，本地跑 bge-m3 嵌入与重排器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个事实记录有效时间与认知时间，冲突保留为 COMPETING 而非覆盖
- 混合检索（dense/BM25/图）+ facet 切分 + 交叉编码器重排
- synthesize 逐句引用并校验，strict 模式弃答而非猜测
- 多租户 SurrealDB 隔离、forget_entity 派生行全删与 HMAC 墓碑

## 适用场景

- 给 Claude Code/Cursor 等 agent 客户端接上跨会话长期记忆
- 需要可回答『当时我们知道什么』的时间点查询的对话系统
- 对记忆删除与合规（GDPR、PII、ABAC）有要求的多租户产品
- 为房地产、金融、医疗等领域按 Domain Pack 定制记忆抽取

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Memory for AI agents: a bitemporal knowledge graph with provenance, served over MCP and REST.
> L26: It is a service, not a library: one database per tenant, scoped keys and GDPR
> L102: **Claude Code** installs the MCP server, the skills and the session hooks in

## 星数曲线

```mermaid
xychart-beta
    title "inite-ai/inite-brain-service 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 42 --> 49
    line [43, 44, 45, 46, 48, 48]
```

2026-12-03 43 → 2027-01-01 48（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fe7beac4bea8` · [字段定义](../../DATASET.md)*
