# microsoft/TypeChat

⭐ 8,779 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/microsoft/TypeChat) · [官网](https://microsoft.github.io/TypeChat/) · 组织维护

**让开发者用类型定义构建自然语言界面的库**

TypeChat 是微软开源的 TypeScript/JavaScript 库（并提供 Python、C#/.NET 源码形态），用于构建自然语言接口：开发者定义表示应用意图的类型（schema），库负责构造发送给 LLM 的 prompt、校验模型返回是否符合 schema 并在失败时通过进一步语言模型交互修复、最后以非 LLM 方式生成实例摘要以确认与用户意图一致。它以 schema 工程替代 prompt 工程来约束模型回复的结构与有效性。需要 Node.js 24.22.1 或更新版本，附带示例项目可在本地或 GitHub Codespace 运行。仓库另设半自动化维护实验与 GOALS.md 项目方向政策。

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

- 以类型定义（schema engineering）替代 prompt engineering 驱动自然语言接口
- 自动校验 LLM 响应是否符合 schema，失败时通过进一步模型交互修复
- 不依赖 LLM 生成实例摘要以确认用户意图
- 提供 TypeScript/JavaScript 包及 Python、C#/.NET 源码形态

## 适用场景

- 为应用添加自然语言意图识别接口（如情感分类、购物车操作）
- 让 LLM 输出严格符合类型定义的结构化结果
- 通过分层 meta-schema 根据用户输入选择子 schema

## 场景标签

 · 领域:LLM 基础设施/开发库

## 证据(README 行号)

> L5: TypeChat is a library that makes it easy to build natural language interfaces using types.
> L13: After defining your types, TypeChat takes care of the rest by:
> L15: 1. Constructing a prompt to the LLM using types.
> L23: The TypeScript/JavaScript package requires Node.js 24.22.1 or newer.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TypeChat 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 8683 --> 8787
    line [8694, 8695, 8696, 8695, 8694, 8693, 8692, 8691, 8693, 8694, 8693, 8748, 8772, 8779]
```

2026-12-01 8,694 → 2026-12-30 8,779（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3471f8ef4b2e` · [字段定义](../../DATASET.md)*
