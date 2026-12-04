# NullLabTests/software-periodic-table

⭐ 87 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/NullLabTests/software-periodic-table) · 个人维护

**供 coding agent 选型拼装的 115 要素软件本体库**

将常见软件要素固化为 115 条、六族（Objects/Properties/Actions/Interfaces/Intelligence/Rules）的机器可读本体，含 JSON Schema 与校验器，配套 strict TypeScript 参考实现与行为测试、组合用 system prompt 与检索式用法说明、以及度量组合保真度的评测 harness。目标消费者是 LLM coding agent 与其开发者：将生成转化为从表中选取并接线。README 明确声明尚未发布任何实证测量，早先的 39% token 节省数字已撤回。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 115 要素、六族分区、JSON Schema 校验器在 CI 强制执行本体不变量
- 全部 115 要素有 TypeScript 参考实现，行为测试覆盖六族
- 支持 RAG 加载本体与直接注入 system prompt 两种 agent 用法
- 评测 harness 用 OpenAI Responses API 输出严格 JSON，可多次采样报告方差

## 适用场景

- 给 coding agent 提供可检索的软件构件库以组合生成应用
- 对本体数据做 schema 与一致性校验
- 按 ground-truth recall 与验收标准评测组合式 vs 生成的开发方式

## 场景标签

`Agent 框架` `代码生成` `模型评测` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L15: 1. A machine-readable **ontology** of 115 software elements (the Periodic Table), organized into six families, with
> L148: Coding agents and LLMs are the primary consumers of this library. Two usage patterns are supported:
> L161: 4. **Agent-first.** Retrieval, typing, and prompting are first-class concerns. The library is designed to be consu

## 星数曲线

```mermaid
xychart-beta
    title "NullLabTests/software-periodic-table 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-12-02", "2026-12-04"]
    y-axis "stars" 84 --> 88
    line [86, 85, 86, 87, 87]
```

2026-11-01 86 → 2026-12-04 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `7e3a21f45d4a` · [字段定义](../../DATASET.md)*
