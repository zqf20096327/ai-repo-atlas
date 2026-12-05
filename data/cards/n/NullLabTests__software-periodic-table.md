# NullLabTests/software-periodic-table

⭐ 87 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/NullLabTests/software-periodic-table) · 个人维护

**给 LLM 编码 agent 的 115 元素软件本体与组合框架**

将常见软件构件形式化为包含 115 个元素的本体（Objects/Properties/Actions/Interfaces/Intelligence/Rules 六族），以 periodic-table.json 为唯一数据源，附带 JSON Schema 与校验器、115 个元素的 TypeScript 参考实现及行为测试。面向编码 agent 提供组合系统提示词与检索式使用模式（载入上下文/向量库或直接注入提示词），并带评测 harness 度量组合保真度。README 明确撤回早期 39% token 节省声明，目前未发布实证测量结果。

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

- 115 个元素、六族结构的机器可读本体（JSON + Schema 校验器）
- 全部 115 元素有 TypeScript 参考实现与行为测试
- 面向编码 agent 的组合系统提示词与检索/直接注入两种用法
- 评测 harness 基于 OpenAI Responses API，支持兼容网关回退

## 适用场景

- 让编码 agent 从预定义元素库中选取并组装业务功能
- 为 agent 提供结构化的可用构件描述以减少重复生成
- 按既定方法学对比组合式与生成式方案的保真度

## 场景标签

`提示工程` `代码生成` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L15: 1. A machine-readable **ontology** of 115 software elements (the Periodic Table), organized into six families, with
> L168: The ontology (115 elements) is stable. **Every element has a reference

## 星数曲线

```mermaid
xychart-beta
    title "NullLabTests/software-periodic-table 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-02", "2026-12-05"]
    y-axis "stars" 84 --> 88
    line [86, 85, 86, 87, 87]
```

2026-11-02 86 → 2026-12-05 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `acc64180f074` · [字段定义](../../DATASET.md)*
