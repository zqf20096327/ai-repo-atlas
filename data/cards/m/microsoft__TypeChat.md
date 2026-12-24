# microsoft/TypeChat

⭐ 8,694 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/TypeChat) · [官网](https://microsoft.github.io/TypeChat/) · 组织维护 · 中文 README

**帮开发者用类型定义构建自然语言接口的库**

TypeChat 是微软提供的 TypeScript/JavaScript 库，用类型（schema）替代提示工程来构建自然语言界面：开发者定义表示应用意图的类型，库负责构造发给 LLM 的提示、校验模型输出是否符合 schema、校验失败时通过进一步语言模型交互修复，并以不调用 LLM 的方式汇总实例。支持在 discriminated union 中追加意图、用 meta-schema 实现层级 schema。另提供 Python、TypeScript、C#/.NET 源码方式使用。TypeScript 包需 Node.js 24.22.1 及以上。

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

- 以 schema engineering 替代 prompt engineering 构建自然语言接口
- 校验 LLM 输出符合 schema，失败时通过语言模型交互修复
- 不使用 LLM 的实例汇总以确认用户意图
- 提供 Python/TypeScript/C#/.NET 多语言源码使用途径

## 适用场景

- 为应用添加自然语言意图识别与分类接口
- 构建需要结构化 LLM 输出的对话式应用（如购物车、音乐应用）
- 约束模型回复结构以保证可进一步处理

## 场景标签

 · 领域:LLM 应用开发/自然语言接口

## 证据(README 行号)

> L5: TypeChat is a library that makes it easy to build natural language interfaces using types.
> L13: After defining your types, TypeChat takes care of the rest by:
> L15: 1. Constructing a prompt to the LLM using types.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TypeChat 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-24"]
    y-axis "stars" 8690 --> 8697
    line [8693, 8695, 8694, 8695, 8696, 8695, 8694, 8693, 8692, 8691, 8693, 8693]
```

2026-11-25 8,693 → 2026-12-24 8,693（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e76b5ca66ece` · [字段定义](../../DATASET.md)*
