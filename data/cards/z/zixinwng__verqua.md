# zixinwng/verqua

⭐ 34 · TypeScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/zixinwng/verqua) · [官网](https://verqua.zixinwng.workers.dev/) · 个人维护 · 中文 README

**搜索质量与相关性运营平台：评测、badcase 治理、A/B 实验与网关**

架在 Elasticsearch/OpenSearch 或任意 REST JSON 引擎之上的引擎中立质量治理层，覆盖五步闭环：离线评测与回归门禁、Badcase 自动扫描与归簇治理、规则/QU/Open LTR 迭代、线上 A/B 实验（Welch t 检验、护栏）、Fail-Open 在线接管网关。含自然语言 AI 助手、多源 RAG 的搜索 AI 回答模块，写操作需人工审批。提供 Docker Compose 自托管与 pnpm 本地全栈两种启动方式，主代码 AGPL-3.0、SDK Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引擎中立：连接 Elasticsearch、OpenSearch 或任意 REST JSON 搜索引擎
- 五步闭环：离线评测→Badcase 治理→规则/LTR 迭代→A/B 实验→在线接管
- Fail-Open 网关支持 Node 22 与 Cloudflare Workers 双运行时
- AI 助手复用 MCP 工具源并继承调用者 RBAC，写操作需对话内人工确认

## 适用场景

- 电商/站内搜索上线前做 NDCG 回归门禁与 A/B 实验
- 扫描线上零结果、低 CTR 查询并归簇治理 Badcase
- 在不重写底层引擎的前提下接入规则、同义词与 LTR 排序迭代
- 为搜索结果附加多源 RAG 的 AI 回答并做质量评估

## 场景标签

`模型评测` `RAG` `语义搜索` · 领域:评测与运维

## 证据(README 行号)

> L3:  端到端搜索质量与相关性运营平台
> L46: - **引擎中立的质量治理层**：架在 **Elasticsearch**、**OpenSearch** 或任意 **REST JSON** 搜索引擎之上，无需重写底层引擎或锁定厂商。
> L47: - **完整五步搜索质量闭环**：打通「离线评估 → Badcase 诊断治理 → 规则/管线/LTR/AI 回答迭代 → 线上 A/B 实验 → 在线接管」，全链路可追溯。

## 星数曲线

```mermaid
xychart-beta
    title "zixinwng/verqua 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-28 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `ca0ef9ea059e` · [字段定义](../../DATASET.md)*
