# DeliciousBuding/metapi-go

⭐ 28 · Go · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/DeliciousBuding/metapi-go) · 个人维护 · 中文 README

**AI API 聚合站的元聚合网关：多站点统一为一个 API 入口**

面向使用多个 New API / One API 系列中转站的用户，将其聚合为单一入口与统一密钥：17 个上游适配器覆盖聚合面板、OpenAI/Claude/Gemini 兼容端点及 OAuth 连接；提供 OpenAI 与 Claude 双协议代理、模型自动发现、按成本/余额/权重的多通道路由、失败冷却与熔断、四级成本信号计费与逐请求日志。单二进制部署，SQLite 默认、PostgreSQL 可选，内嵌 React 管理 UI；由原 TypeScript 版迁移而来，同 Schema 可无缝接管。少量管理端点返回 501。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个上游适配器：聚合面板、兼容端点、OAuth 连接
- 按成本/余额/使用权重的多通道路由与失败冷却、熔断探测
- 四级成本信号计费与逐请求 Token/成本日志
- 单二进制即跑，SQLite 默认、PostgreSQL 可选

## 适用场景

- 把多个中转站的余额、模型与密钥收敛到一个网关
- 让 Cursor、Claude Code 等客户端无感接入全部模型
- 追踪跨站点用量与成本明细并接收余额告警

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: AI 生态里基于 New API / One API 系列的聚合中转站越来越多，多站点的余额、模型列表和 API 密钥往往分散在各处。**Metapi** 是这些中转站之上的**元聚合层（Meta-Aggregation Laye
> L41: |**统一代理**|OpenAI 与 Claude 双协议：Chat / Responses / Messages / Embeddings / Images / Models / Files，SSE 流式；Messages→Ch
> L46: |**轻量部署**|单二进制即跑；SQLite 默认、PostgreSQL 可选；启动自动执行幂等 schema 升级|

## 星数曲线

```mermaid
xychart-beta
    title "DeliciousBuding/metapi-go 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-02 28 → 2026-12-31 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `27d5e1b9a8a3` · [字段定义](../../DATASET.md)*
