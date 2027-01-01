# NHTanvir/model-cascade-router

⭐ 3 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/NHTanvir/model-cascade-router) · 个人维护

**Python LLM 级联路由库：便宜模型先行，校验不过再升级**

以 Python 库加 CLI 形式提供的模型级联路由工具：先调用用户配置的廉价模型层，只有当硬性校验（非空、JSON Schema、工具存在、参数、无拒答、正则）全部通过时才接受结果，否则逐层升级到更贵的模型；软评分仅在硬校验全部通过时生效。库内不内置模型与采样参数，提供 openai/anthropic/http 适配器；记录每层尝试的校验结果、token、成本与耗时，可追加写入 trace.jsonl，并可用 eval 子命令在自有提示词上对比 baseline 计算节省。支持 async；无流式级联与框架集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 硬性校验不可被软评分推翻，无效 schema 或编造工具名不会被放行
- 零运行时依赖，内置 JSON Schema 检查器，遇未知关键字即报错
- result.attempts 记录每层校验结果、token、成本与耗时，可写入 trace.jsonl
- eval 子命令回放 JSONL 提示词，输出各层接受率与成本节省

## 适用场景

- 为多模型应用配置先廉价后昂贵的调用级联以控制成本
- 要求结构化输出必须通过 schema 校验的调用链
- 在自有提示词数据上度量级联策略的接受率与节省额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # model-cascade-router: LLM model cascading in Python, with checks that cannot be outvoted
> L11: - **No built-in models or sampling defaults.** Tiers are your own callables (or `adapters.openai/anthropic/http_ope
> L22: - No streaming cascade (an answer must be complete before gates run), no framework integrations, no self-learning r

## 星数曲线

```mermaid
xychart-beta
    title "NHTanvir/model-cascade-router 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c5f124a22226` · [字段定义](../../DATASET.md)*
