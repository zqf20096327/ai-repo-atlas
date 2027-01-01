# spiral/json-schema-generator

⭐ 115 · PHP · MIT · 推送 2026-12-31 · [GitHub](https://github.com/spiral/json-schema-generator) · 组织维护

**从 PHP DTO 类生成 JSON Schema，用于 LLM 结构化输出**

一个 PHP 库（composer 包），将数据传输对象（DTO）类转换为 JSON Schema，README 声明其主要用途是为 LLM 定义结构化输出与工具参数。机制上通过 PHP 属性（attributes）与 PHPDoc 注解提取类型信息，支持数组、anyOf 多态数组、PHP 8.0 联合类型、约束属性（Pattern/Length/Range 等）、格式校验与 additionalProperties；属性数据提取器可组合与自定义，并提供 GeneratorInterface 以接入依赖容器。另含与 Valinor 包配合做数据映射与校验的集成说明。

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

- 从 PHP DTO 类生成 JSON Schema，支持属性与 PHPDoc 双途径提取约束
- 支持多态数组 anyOf、联合类型 oneOf、枚举、格式与 additionalProperties
- 属性数据提取器系统可组合与自定义
- 提供与 Valinor 的数据映射与运行时校验集成方案

## 适用场景

- 为 LLM 的 function calling 定义工具参数 JSON Schema
- 为 LLM 结构化输出生成 schema
- 为 API 文档生成 JSON Schema 并配合 Valinor 做入参校验

## 场景标签

 · 领域:LLM 基础设施/开发工具

## 证据(README 行号)

> L12: This package generates JSON schemas from Data Transfer Object (DTO) classes. Its main use case is defining structur
> L21: composer require spiral/json-schema-generator

## 星数曲线

```mermaid
xychart-beta
    title "spiral/json-schema-generator 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 114 --> 116
    line [115, 115]
```

2026-12-03 115 → 2027-01-01 115（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d00a5ba28e20` · [字段定义](../../DATASET.md)*
