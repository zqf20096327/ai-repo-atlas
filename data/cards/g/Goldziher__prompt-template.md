# Goldziher/prompt-template

⭐ 29 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Goldziher/prompt-template) · 个人维护

**零依赖 Python 库：管理 LLM 提示词模板**

零依赖的纯 Python 库，基于 string.Template 的设计原则，为 LLM 提示词工程提供模板管理：支持模板校验并给出详细错误信息、嵌套花括号与复杂 JSON 结构、常见 Python 类型（UUID/Decimal/datetime 等）的自动序列化、可变类型默认值的深拷贝、增量填充与值继承、命名模板与嵌套模板，并提供 MissingTemplateValuesError 等专用异常类。通过 pip 安装，适用于在 Python 应用中组织与填充提示词的开发者。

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

- 零依赖纯 Python 实现，100% 测试覆盖
- 模板校验、缺失值与非法键的专用异常类
- 复杂 JSON/嵌套模板与常见 Python 类型自动序列化
- 增量填充、值继承与默认值深拷贝

## 适用场景

- 在 Python 项目中集中管理可复用的 LLM 提示词模板
- 为含复杂 JSON 结构的提示词做填充与校验
- 团队共享带默认值的命名提示词模板

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A lightweight, zero-dependency Python library for managing LLM prompt templates. Built on the design principles of
> L4: `string.Template` but with enhanced features specifically designed for LLM prompt engineering.

## 星数曲线

```mermaid
xychart-beta
    title "Goldziher/prompt-template 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-20 29 → 2026-12-19 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b5d07aa139c0` · [字段定义](../../DATASET.md)*
