# agentjido/llmdb

⭐ 69 · Elixir · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/agentjido/llmdb) · [官网](https://llmcatalog.dev) · 组织维护

**为 Elixir 应用提供离线 LLM 模型元数据目录查询库**

面向 Elixir 应用的 LLM 模型元数据目录：合并 models.dev、OpenRouter、供应商来源与人工审校的 TOML 覆盖项，每个版本发布打包经验证的 catalog.cdb。应用可离线按 provider:model 规格读取模型能力、上下文限制与价格（含阶梯费率），按能力标志筛选模型，读取调用端点与认证元数据，并通过 allow/deny 过滤维护批准模型清单。11,612 条模型记录中 9,443 条标记为 catalog_only（无安全执行通道）。查找无需 API key 与网络请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线读取模型能力、限制与价格，无需 API key 与网络请求
- 按能力标志（chat/tools/rerank/evaluate 等）选择模型
- 合并 models.dev、OpenRouter 与审校覆盖项的已验证目录
- allow/deny 过滤实现批准模型清单

## 适用场景

- 在应用中按能力要求筛选可用的大语言模型
- 离线查询模型上下文限制与价格以估算请求成本
- 通过批准模型清单限制应用可调用的模型范围

## 场景标签

 · 领域:LLM 基础设施/元数据目录

## 证据(README 行号)

> L10: LLM DB is a model metadata catalog for Elixir applications that choose, check
> L13: validated catalog, and your code reads any model's capabilities, limits and

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/llmdb 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-24", "2026-12-30"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 69]
```

2026-12-01 66 → 2026-12-30 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1361475b9cd2` · [字段定义](../../DATASET.md)*
