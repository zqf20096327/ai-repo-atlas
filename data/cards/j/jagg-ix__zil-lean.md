# jagg-ix/zil-lean

⭐ 37 · Lean · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/jagg-ix/zil-lean) · 个人维护

**面向 AI agent 的 Lean 4 形式化验证 DSL**

基于 Lean 4 的 DSL，用强类型关系元组与规则描述系统概念间的关联，支持建模分布式系统、云基础设施拓扑、级联失效与架构契约。核心机制：从 TLA+ 规范（经 SANY）生成 ZIL 代码，编译为机器校验的 Lean 4 定义与 Datalog 程序，并支持导出回 TLA+ 供 TLC 检查。提供依赖图/环检测、变更影响与爆炸半径计算等 CLI 命令。项目仍在早期，companion 库 zil-lib 多项能力在征集贡献者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 关系元组 + 规则的强类型 DSL，源自 Google Zanzibar 的 ReBAC 表示
- 编译为 Lean 4 定义、AST 与 Datalog 程序，由 Lean 4 kernel 机器校验
- 支持 LTS_ATOM 状态机建模，可导出 TLA+ 供 TLC 时序模型检查
- CLI 提供依赖环检测与变更影响/爆炸半径分析

## 适用场景

- 在基础设施部署前评估组件变更的影响范围
- 检测服务架构中的循环依赖
- 用 Lean 4 覆盖 TLA+ 规范的状态空间以替代 TLC 扫描

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: This is a DSL that leverages formal verification in Lean 4
> L6: The simplest way to use it is to reference its repository URL in your AI agent and link it to a TLA+ specification v

## 星数曲线

```mermaid
xychart-beta
    title "jagg-ix/zil-lean 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-11", "2026-11-13", "2026-11-21", "2026-12-07"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-11-07 34 → 2026-12-07 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `d79091fe4e61` · [字段定义](../../DATASET.md)*
