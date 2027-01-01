# microsoft/TypeChat

⭐ 8,777 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/TypeChat) · [官网](https://microsoft.github.io/TypeChat/) · 组织维护 · 中文 README

**用类型定义构建自然语言界面的库**

TypeChat 是一个以类型定义驱动自然语言界面的开发库：开发者定义表达应用意图的类型（schema），库负责构造发给 LLM 的提示、校验模型输出符合 schema，校验失败时通过再次语言模型交互修复，并以非 LLM 方式生成结果摘要确认符合用户意图。以 npm 包发布，另有 Python、TypeScript、C#/.NET 的源码形态，并提供示例项目与文档。面向需要在应用中接入自然语言意图识别的开发者。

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

- 以 schema engineering 替代 prompt engineering，用类型定义应用意图
- 自动校验 LLM 输出是否符合 schema，失败时通过模型交互修复
- 提供 Python/TypeScript/C#/.NET 多语言形态与示例项目
- 支持判别联合扩展意图、meta-schema 组织分层 schema

## 适用场景

- 为应用添加自然语言意图识别入口
- 需要约束 LLM 输出结构以便后续处理的场景
- 构建购物车、音乐应用等带多意图的对话界面
- 替代手写复杂决策树的意图分支逻辑

## 场景标签

 · 领域:LLM 基础设施/应用开发库

## 证据(README 行号)

> L5: TypeChat is a library that makes it easy to build natural language interfaces using types.
> L13: After defining your types, TypeChat takes care of the rest by:
> L16: 2. Validating the LLM response conforms to the schema. If the validation fails, repair the non-conforming output th

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TypeChat 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8683 --> 8787
    line [8696, 8695, 8694, 8693, 8692, 8691, 8693, 8694, 8693, 8748, 8772, 8779, 8777, 8777]
```

2026-12-03 8,696 → 2027-01-01 8,777（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `69d52f5ec767` · [字段定义](../../DATASET.md)*
