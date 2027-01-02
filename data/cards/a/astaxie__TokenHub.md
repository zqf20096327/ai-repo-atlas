# astaxie/TokenHub

⭐ 1,506 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/astaxie/TokenHub) · [官网](https://thinkinai-labs.github.io/tokenhome/) · 个人维护 · 中文 README

**企业 AI 模型访问统一网关：路由、权限、成本归因与账单对账**

TokenHub 面向企业场景，在模型调用前插入治理层，覆盖模型路由、按人/团队/项目/应用分配 token 权限、配额与并发控制、用量归因分析、预算控制及供应商账单对账。采用用户/团队负责人/管理员三角色工作区设计，提供 OpenAI 兼容与 Anthropic Messages API 端点，内置原生 Provider 适配器与 150+ 模板，默认 SQLite 私有化部署，支持 PostgreSQL 多实例水平扩展，控制台支持中英日俄四语切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型路由：按场景、成本、性能、健康与故障转移策略选型
- 项目级 key 管理与配额/并发控制，避免复制原始供应商 key
- 内部用量与供应商账单对账，成本按用户/项目/团队/模型归因
- OpenAI 兼容 API 与 Anthropic Messages API，含 embeddings/rerank/图像生成端点

## 适用场景

- 企业内部统一各团队对多家模型供应商的接入与管控
- 财务与平台团队核对 AI 实际支出并与内部归属对账
- 管理员不改动客户端代码即可调整模型路由与权限策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  TokenHub is enterprise Token Governance infrastructure for AI: model routing, access control, token cost optimizati
> L26: TokenHub gives enterprises a governance layer for the AI model lifecycle, from provider access and project keys to 

## 星数曲线

```mermaid
xychart-beta
    title "astaxie/TokenHub 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1462 --> 1510
    line [1466, 1469, 1470, 1469, 1471, 1473, 1476, 1479, 1480, 1483, 1490, 1492, 1493, 1495, 1497, 1499, 1500, 1501, 1504, 1506, 1506]
```

2026-12-04 1,466 → 2027-01-02 1,506（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `05e66745f5af` · [字段定义](../../DATASET.md)*
