# Danipulok/pydantic-jsonschema

⭐ 14 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Danipulok/pydantic-jsonschema) · [官网](https://danipulok.github.io/pydantic-jsonschema/) · 个人维护

**把 JSON Schema 转成 Pydantic 模型并做运行时校验的库**

Pydantic 官方方向是从模型生成 JSON Schema，本库做反向转换：读取已有 JSON Schema 并生成带完整运行时校验的 Pydantic 模型，面向 schema 先行的场景（API 契约、配置文件、工具定义、LLM 输出校验）。内部由四个模块构成：Schema/Reference 解析模型、SchemaConverter 转换器（处理 $ref/$defs、anyOf/oneOf/allOf 及各类约束）、JSON Schema 全部内置 format 类型映射、按类型/JSON Pointer/谓词匹配的输入输出 Rule 规则。要求 Python 3.12+，MIT 许可，可选安装校验器库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SchemaConverter 解析 $ref/$defs，映射 anyOf/oneOf（含 discriminated unions）/allOf
- 内置 JSON Schema 规范所有 format 类型，零额外依赖，支持自定义格式映射
- Rule 规则支持按类型/路径/谓词做输入强制转换与输出序列化
- Schema 模型可对 JSON Schema 本身做类型安全的解析、检查与序列化

## 适用场景

- 已有 API 契约 schema，需要生成带校验的 Pydantic 模型
- 校验 LLM 输出是否符合固定结构
- 用 Pydantic 校验配置文件是否符合既有 schema

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L14: **Pydantic turns models into JSON Schema. This library does the reverse**: it turns a
> L18: Reach for it when the schema comes first: API contracts, config files, tool definitions,

## 星数曲线

```mermaid
xychart-beta
    title "Danipulok/pydantic-jsonschema 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `938867d08a2d` · [字段定义](../../DATASET.md)*
