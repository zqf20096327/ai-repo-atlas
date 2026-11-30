# agenticfabriq/mnemiq

⭐ 82 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/agenticfabriq/mnemiq) · [官网](https://www.agenticfabriq.com/mnemiq) · 组织维护

**可调优的文本转 SQL 引擎：在自有数据库上问答与评测**

Apache-2.0 的 text-to-SQL 引擎，模型仅提出 SQL，确定性层强制只读、权限、方言编译与 EXPLAIN 校验后决定是否执行，拒绝时说明缺失列而非给出假答案。九阶段流水线（检索、语义增强、生成、decider、执行、验证）以配置项暴露，支持命名 profile 与 mnemiq sweep 自动寻优；内置评测 harness，按返回数据而非 SQL 字符串判分，区分对/拒/错三类结果；快速入门用 uv 管理依赖并生成演示 SQLite 库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型提议、确定性层裁决的执行前校验（只读/权限/EXPLAIN）
- 流水线各阶段可配置：模型、检索量、语义增强层级、拒绝阈值
- 内置评测 harness，支持 BIRD/Spider 基准与自建问题集判分
- 任意 OpenAI 兼容 /v1 端点（vLLM/Ollama/llama.cpp 等）均可接入

## 适用场景

- 让业务同事用自然语言查询数据库并保留 SQL 审计轨迹
- 在自己仓库上实测 text-to-SQL 准确率并调优配置
- 通过行/列策略控制模型可见与可查的数据范围

## 场景标签

`数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7: An open-source engine that answers natural-language questions over your database, built so that
> L42: mnemiq is the engine and the evaluation harness for doing that.
> L108: The evaluation harness is part of the engine, not a separate research project. It runs a question

## 星数曲线

```mermaid
xychart-beta
    title "agenticfabriq/mnemiq 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-10", "2026-11-11", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 76 --> 115
    line [108, 111, 112, 81, 80, 81, 79, 80, 81, 82, 82]
```

2026-10-28 108 → 2026-11-30 82（-26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `5dcf22362678` · [字段定义](../../DATASET.md)*
