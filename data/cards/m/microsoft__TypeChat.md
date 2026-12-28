# microsoft/TypeChat

⭐ 8,772 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/microsoft/TypeChat) · [官网](https://microsoft.github.io/TypeChat/) · 组织维护 · 中文 README

**给开发者提供用类型定义构建自然语言界面的库**

TypeChat 是一个库，用类型（schema）替代提示工程来构建自然语言接口：开发者定义表示应用支持的意图的类型，库负责构造发给 LLM 的提示、校验模型回复是否符合 schema，校验失败时通过与语言模型的进一步交互修复不合规输出，并用非 LLM 方式生成摘要以确认与用户意图一致。提供 TypeScript/JavaScript npm 包，另有 Python、TypeScript、C#/.NET 的源码使用方式，并附带示例项目。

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

- 用 schema engineering 替代 prompt engineering 构建自然语言接口
- 校验 LLM 回复是否符合类型 schema，失败时通过模型交互修复
- 支持以 discriminated union 添加意图、meta-schema 构建层级 schema
- 提供 TypeScript/JavaScript、Python、C#/.NET 多语言使用方式

## 适用场景

- 为应用添加自然语言输入并映射到结构化意图
- 对购物车、音乐应用等复杂意图集合做类型化建模
- 需要约束并校验 LLM 输出结构的集成开发

## 场景标签

`代码生成` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: TypeChat is a library that makes it easy to build natural language interfaces using types.
> L15: 1. Constructing a prompt to the LLM using types.
> L16: 2. Validating the LLM response conforms to the schema. If the validation fails, repair the non-conforming output th

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TypeChat 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 8683 --> 8780
    line [8695, 8694, 8695, 8696, 8695, 8694, 8693, 8692, 8691, 8693, 8694, 8693, 8748, 8772]
```

2026-11-29 8,695 → 2026-12-28 8,772（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `999768bb602a` · [字段定义](../../DATASET.md)*
