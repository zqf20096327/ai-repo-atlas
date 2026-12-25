# agentjido/llmdb

⭐ 69 · Elixir · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/agentjido/llmdb) · [官网](https://llmcatalog.dev) · 组织维护

**给开发者的 LLM 模型元数据目录库：按能力检索模型**

以 Elixir（Hex）与 Node.js（npm）双端发布的模型元数据数据库：用 "provider:model" 或 "model@provider" 规格字符串查找到经验证的 Provider/Model 结构体，按 capabilities（工具调用、rerank、evaluate 等）筛选模型；Hex 包内置离线编译的 MessagePack CDB 目录，并提供 mix 任务拉取上游元数据、安装新模型条目、维护快照历史。为下游运行时（如 ReqLLM）提供元数据查询，自身不执行推理。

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

- 离线索引目录：单文件 CDB，按条目压缩的 MessagePack 记录
- 两种规格字符串格式可互换，输出类型化 Provider/Model 结构体
- select/candidates 按能力筛选模型，allowed? 检查可用性
- 提供快照发布与历史重建的 mix 维护工作流

## 适用场景

- 在应用中按能力（工具调用/rerank）检索并校验模型规格
- 离线查询模型价格、别名、模态等元数据
- 为推理运行时提供模型与供应商的执行元数据
- 维护自有模型目录并跟踪上游模型变更历史

## 场景标签

 · 领域:LLM 基础设施/模型元数据目录

## 证据(README 行号)

> L12: LLM model metadata catalog with fast, capability-aware lookups. Use simple `"provider:model"` or `"model@provider"`
> L289: ## Using with ReqLLM
> L291: Designed to power ReqLLM, but fully standalone. Use `model_spec` + `model/1` to retrieve metadata for API calls.

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/llmdb 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-10", "2026-12-24", "2026-12-25"]
    y-axis "stars" 64 --> 70
    line [65, 66, 67, 68, 69, 69]
```

2026-11-26 65 → 2026-12-25 69（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6afa1d083042` · [字段定义](../../DATASET.md)*
