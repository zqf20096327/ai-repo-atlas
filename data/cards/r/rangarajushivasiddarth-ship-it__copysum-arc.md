# rangarajushivasiddarth-ship-it/copysum-arc

⭐ 3 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rangarajushivasiddarth-ship-it/copysum-arc) · [官网](https://copysum-arc-docs.pages.dev/) · 个人维护

**校验 AI 抽取 JSON 中 ID 是否被静默篡改/串行的 Node.js 工具**

面向将 LLM JSON 抽取结果落入应用的场景，提供行所有权校验与校验和别名标签两类机制：verifyBatch 对原始 ID 做精确相等与行归属比对，runGuarded 用 [[ARC_x_x]] 别名标签封装易错 ID 并在损坏/串行时阻断输出（fail-closed）。零依赖 Node.js ESM（>=20），含 CLI、TypeScript 类型与本地 HTTP 服务（127.0.0.1，无内置鉴权）。README 附带 8 类失败判定、12 份基准回执，并如实记录别名顺序编号提升首轮错误率的现象。核心包未发布 npm，需从源码引入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- verifyBatch 对原始 ID 做精确相等与行所有权校验
- 别名标签（[[ARC_x_x]]）封装 ID，损坏时 fail-closed 阻断
- 本地 HTTP 服务提供 /seal /unseal /verify /guard/inspect 端点，可从 Python/curl 调用
- 8 类失败判定分类与 12 份基准 JSON 回执

## 适用场景

- AI 从订单表抽取行后校验确认码是否串到别人头上
- 在 JSON Schema/Zod 校验之外补充行归属检查
- 用本地 HTTP 服务从任意语言调用校验能力

## 场景标签

 · 领域:LLM 基础设施/输出校验

## 证据(README 行号)

> L3: Catch **silent row-swaps and mutated IDs** in AI-extracted JSON before bad data slips into your app.
> L7: It is a zero-dependency Node.js ESM (`>=20`) toolkit with a CLI, TypeScript types (`index.d.ts`), and a local HTTP s
> L70: - **Checksums alone do not stop neighbor swaps.** The model copied every alias check digit cleanly (`vaultErrors=0`

## 星数曲线

```mermaid
xychart-beta
    title "rangarajushivasiddarth-ship-it/copysum-arc 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `34030ec42292` · [字段定义](../../DATASET.md)*
