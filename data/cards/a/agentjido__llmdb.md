# agentjido/llmdb

⭐ 68 · Elixir · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/agentjido/llmdb) · [官网](https://llmcatalog.dev) · 组织维护

**LLM 模型元数据目录库：按能力检索与校验模型信息**

面向 Elixir/Node.js 开发者的 LLM 模型元数据库：以 "provider:model" 或 "model@provider" 字符串规格查询，返回经校验的 Provider/Model 结构体，并可按能力（工具调用、rerank、evaluate 等）筛选模型。Hex 包内置离线编译的 CDB 目录（MessagePack 记录），版本遵循 CalVer 随上游模型元数据定期刷新；npm 包提供同源类型化访问。支持本地安装新发布模型条目与快照历史重建。不执行推理，仅为下游运行时（如 ReqLLM）提供元数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双格式 model_spec（provider:model / model@provider）解析与校验
- 离线索引读取：Hex 包内含编译好的 catalog.cdb
- 按能力 select/candidates 匹配模型，区分描述性与执行性元数据
- 同时提供 Elixir（Hex）与 Node.js/TypeScript（npm）包

## 适用场景

- 应用中按能力（如支持工具调用）动态选择模型
- 离线查询模型定价、模态与别名等元数据
- 为 LLM 客户端库提供稳定的模型目录数据源

## 场景标签

 · 领域:LLM 基础设施/模型目录

## 证据(README 行号)

> L12: LLM model metadata catalog with fast, capability-aware lookups. Use simple `"provider:model"` or `"model@provider"`
> L284: ## Using with ReqLLM
> L286: Designed to power ReqLLM, but fully standalone. Use `model_spec` + `model/1` to retrieve metadata for API calls.

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/llmdb 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-02", "2026-12-10", "2026-12-18"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-19 65 → 2026-12-18 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cced5603add4` · [字段定义](../../DATASET.md)*
