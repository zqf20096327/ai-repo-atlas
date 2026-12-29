# NullLabTests/software-periodic-table

⭐ 89 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/NullLabTests/software-periodic-table) · 个人维护

**115 个软件元素的有限本体与面向编码 agent 的组合框架**

以机器可读 JSON（含 JSON Schema 与校验器）定义 115 个复用软件元素，按 Objects/Properties/Actions/Interfaces/Intelligence/Rules 六族划分并保留 id 区段；配套严格 TypeScript 的参考实现与行为测试、供 agent 选型接线的组合系统提示词与检索模式，以及对比基线的评测 harness。README 明确声明尚未发表实证测量，早期 39% token 节省数字已撤回；评测后端使用 OpenAI Responses API 并兼容 Chat Completions 网关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 115 个元素的机器可读本体，含 JSON Schema 与 CI 中运行的校验器
- 115/115 元素均有严格 TypeScript 参考实现并覆盖行为测试
- 提供检索增强与直接提示词注入两种 agent 使用模式
- 评测 harness 测量 ground-truth recall 与验收标准，多次采样报告方差

## 适用场景

- 让编码 agent 从本体中检索并组合软件元素生成功能代码
- 为 LLM 组合式代码生成研究提供可复现的评测方法
- 在业务应用开发中复用经校验的元素库而非逐次重新生成

## 场景标签

`Agent 框架` `代码生成` `提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L15: 1. A machine-readable **ontology** of 115 software elements (the Periodic Table), organized into six families, with
> L149: Coding agents and LLMs are the primary consumers of this library. Two usage patterns are supported:
> L162: 4. **Agent-first.** Retrieval, typing, and prompting are first-class concerns. The library is designed to be consu

## 星数曲线

```mermaid
xychart-beta
    title "NullLabTests/software-periodic-table 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 85 --> 90
    line [86, 87, 88, 89, 89]
```

2026-11-30 86 → 2026-12-29 89（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `96b500ddd9e3` · [字段定义](../../DATASET.md)*
