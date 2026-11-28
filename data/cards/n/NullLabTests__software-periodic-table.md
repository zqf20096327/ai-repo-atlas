# NullLabTests/software-periodic-table

⭐ 86 · TypeScript · MIT · 推送 2026-11-08 · [GitHub](https://github.com/NullLabTests/software-periodic-table) · 个人维护

**115 个软件元素本体与组合框架，供 LLM 编码代理选用**

该仓库提供机器可读的 115 元素软件本体（分 Objects/Properties/Actions/Interfaces/Intelligence/Rules 六族），配 JSON Schema 与校验器，附严格 TypeScript 类型化参考实现与行为测试。面向编码代理与 LLM 提供两种使用方式：将本体载入上下文/向量库做检索增强生成，或将组合系统提示注入代理。另含基线对比评估框架；README 声明尚未发布实测结果，早前的 39% token 节省数据已撤回。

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

- 115 个软件元素的机器可读本体，六族划分，JSON Schema 校验器强制不变量
- 115/115 元素均提供 TypeScript 类型化参考实现并带行为测试
- 提供组合系统提示与检索模式两种编码代理接入方式
- 自带基线对比的评估框架（未发布实跑结果）

## 适用场景

- 让编码代理从本体中检索并组装业务应用功能
- 避免每次生成重复产出常见的软件构件
- 对组合式生成方法做可复现的评估实验

## 场景标签

`代码生成` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L9: **A finite ontology of recurring software elements — and a composition framework for building applications with LLMs
> L15: 1. A machine-readable **ontology** of 115 software elements (the Periodic Table), organized into six families, with
> L145: Coding agents and LLMs are the primary consumers of this library. Two usage patterns are supported:

## 星数曲线

```mermaid
xychart-beta
    title "NullLabTests/software-periodic-table 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-28"]
    y-axis "stars" 84 --> 87
    line [85, 86, 85, 86, 86]
```

2026-10-26 85 → 2026-11-28 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5bd136f91961` · [字段定义](../../DATASET.md)*
