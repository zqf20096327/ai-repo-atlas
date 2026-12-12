# agentjido/llmdb

⭐ 68 · Elixir · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/agentjido/llmdb) · [官网](https://llmcatalog.dev) · 组织维护

**LLM 模型元数据目录库：按能力查询模型信息**

Elixir（另有 npm 包）形式的 LLM 模型元数据库：以 "provider:model" 或 "model@provider" 字符串规格查询，返回经过校验的 Provider/Model 结构体，支持按能力（工具调用、rerank、evaluate 等）选择模型。内置打包快照，默认离线工作，首次查询时惰性加载，可通过 `LLMDB.load/0` 在应用启动时预载；支持运行时过滤器、别名解析、自定义私有 provider，元数据按 CalVer 版本随库刷新。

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

- 两种模型规格格式（provider:model / model@provider）自动识别互换
- 通过 :persistent_term 提供 O(1) 读取，最小依赖
- 按能力（tools/rerank/evaluate）select 与 candidates 查询
- 内置离线快照，支持过滤、自定义 provider 与历史事件 API

## 适用场景

- 在应用启动时预载模型目录，按能力筛选可用模型
- 管理多 provider 模型别名与过时版本的元数据
- 为私有/本地模型在目录中登记自定义条目

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: LLM model metadata catalog with fast, capability-aware lookups. Use simple `"provider:model"` or `"model@provider"`
> L29: LLM DB gives that moving catalog a refreshable snapshot pattern: pull upstream
> L238: If you use LLMDB with ReqLLM, use a provider ID that ReqLLM supports (for local OpenAI-compatible servers, use `:v

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/llmdb 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-27", "2026-12-02", "2026-12-10", "2026-12-12"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-13 65 → 2026-12-12 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bec90b93b87c` · [字段定义](../../DATASET.md)*
