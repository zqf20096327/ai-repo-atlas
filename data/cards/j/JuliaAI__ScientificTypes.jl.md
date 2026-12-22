# JuliaAI/ScientificTypes.jl

⭐ 99 · Julia · MIT · 推送 2026-12-17 · [GitHub](https://github.com/JuliaAI/ScientificTypes.jl) · 组织维护

**为 Julia 机器学习生态提供科学类型分派 API 的数据工具库**

区分 Julia 对象的机器类型（如 Float64）与科学类型（如 Continuous、Multiclass），提供 scitype 默认约定、coerce 类型转换函数与 autotype 类型推断函数，使统计与科学软件能以面向用途的通用方式声明数据类型要求。该约定最初为 MLJ 生态开发，也可在一般场景使用。通过 Julia Pkg 安装，重导出 ScientificTypesBase.jl 中定义的类型与方法。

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

- scitype 默认约定：将机器类型映射为科学类型
- coerce 函数按指定科学解释转换机器类型
- autotype 函数推断数据的预期科学类型
- 源自 MLJ 生态的通用数据类型约定

## 适用场景

- 为 Julia 统计/科学软件包声明通用的数据类型要求
- 在 MLJ 工作流中把列转换为 Multiclass/Count 等科学类型
- 自动推断表格数据的预期科学解释

## 场景标签

 · 领域:机器学习/数据基础设施

## 证据(README 行号)

> L29: - developers of statistical and scientific software who want to
> L33:  what purpose (a convention first developed for the MLJ ecosystem,
> L42: - a collection of `scitype` definitions that

## 星数曲线

```mermaid
xychart-beta
    title "JuliaAI/ScientificTypes.jl 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 98 --> 100
    line [99, 99]
```

2026-11-23 99 → 2026-12-22 99（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6ad5c8ccc611` · [字段定义](../../DATASET.md)*
