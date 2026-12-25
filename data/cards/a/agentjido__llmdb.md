# agentjido/llmdb

⭐ 69 · Elixir · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/agentjido/llmdb) · [官网](https://llmcatalog.dev) · 组织维护

**面向 Elixir/Node 开发者的 LLM 模型元数据离线目录库**

提供 LLM 模型与 provider 的元数据目录，以 Hex/npm 包内置已编译的离线 CDB 目录（MessagePack 记录）。用户用 "provider:model" 或 "model@provider" 字符串查询，获得校验后的 Provider/Model 结构体，按 capabilities（tools、rerank、evaluate 等）选择模型。区分描述性 catalog 元数据与 typed execution 元数据；提供 mix 任务拉取上游数据、重建快照并维护版本化历史。定位为 ReqLLM 的数据支撑，但可独立使用。版本遵循 CalVer，随上游元数据变化定期刷新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线索引读取：内置压缩 CDB 目录，运行时本地查询
- 双格式 model_spec（"provider:model" 与 "model@provider"）自动识别互换
- 按 capabilities 检索模型的 select/candidates 接口
- 快照发布与不可变历史工作流（pull/build/publish/history 系列 mix 任务）

## 适用场景

- 应用运行时离线查询模型的定价、能力与执行元数据
- 按能力条件筛选可用模型列表
- 跟踪上游模型元数据变更并以快照形式分发

## 场景标签

 · 领域:LLM 基础设施/模型元数据

## 证据(README 行号)

> L12: LLM model metadata catalog with fast, capability-aware lookups. Use simple `"provider:model"` or `"model@provider"`
> L14: The Hex package contains one checked catalog at `priv/llm_db/catalog.cdb`. It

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3d9a27b929f1` · [字段定义](../../DATASET.md)*
