# agenticfabriq/mnemiq

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/agenticfabriq/mnemiq) · [官网](https://www.agenticfabriq.com/mnemiq) · 组织维护

**可调优、可评测的开源 text-to-SQL 引擎**

在用户自己的数据库上回答自然语言问题的开源引擎（Apache-2.0），将问题到 SQL 之间的各阶段（模型选择、schema 检索、语义增强、拒绝阈值、行列策略）暴露为可读改的配置项。模型仅在中间阶段生成 SQL，前后由确定性层把关：只读、权限过滤、方言编译、EXPLAIN 校验，不合规即拒绝并说明原因。内置评测 harness 按返回数据而非字符串比对打分，区分正确/拒绝/错误三类结果；评分器 beacon 为独立仓库。通过 uv 运行，不依赖 Docker。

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

- 管道各阶段以命名 profile 配置，请求可不重启切换
- 确定性 decider 层：只读、权限先行、EXPLAIN 校验，失败给出拒绝原因
- 语义增强分 Tier 0-2，含代码值溯源（TTL/SKOS/OWL 或字典）
- 评测 harness 支持自建问题集及 BIRD/Spider 基准，逐题结果可溯源

## 适用场景

- 在自有数仓上评测 text-to-SQL 方案的真实准确率并调参
- 为数据库提供带权限控制的自然语言问答接口
- 通过 MCP/HTTP API 向 agent 或 Open WebUI 暴露数据库问答能力
- 按行/列策略限制模型可见与可查的数据范围

## 场景标签

`数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7: An open-source engine that answers natural-language questions over your database, built so that
> L39: mnemiq is built to make both halves answerable. It is Apache-2.0, runs inside your own environment
> L108: The evaluation harness is part of the engine, not a separate research project. It runs a question

## 星数曲线

```mermaid
xychart-beta
    title "agenticfabriq/mnemiq 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 81 --> 89
    line [82, 83, 82, 83, 84, 85, 86, 87, 88, 88]
```

2026-12-02 82 → 2026-12-31 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `c204dfe0f758` · [字段定义](../../DATASET.md)*
