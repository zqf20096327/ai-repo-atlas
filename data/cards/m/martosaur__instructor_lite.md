# martosaur/instructor_lite

⭐ 145 · Elixir · 推送 2026-12-20 · [GitHub](https://github.com/martosaur/instructor_lite) · 个人维护

**Elixir 开发者的 LLM 结构化输出库：用 Ecto schema 约束输出**

面向 Elixir 应用开发者的库，提供将 LLM 嵌入应用的基础构件：从 Ecto schema 生成 JSON schema、生成提示词、调用 LLM、对响应做类型转换与校验，校验失败时可重试。通过适配器封装主要 LLM 提供商的 API 接口，各功能可独立使用。设计定位为精简、可组合、不做隐藏式封装；明确不支持流式响应与统一接口抽象。经 mix.exs 依赖方式安装，可选搭配 Req HTTP 客户端与 Jason。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Ecto schema 生成 JSON schema，约束 LLM 输出形状
- 内置各主要 LLM 提供商的 API 适配器
- 响应校验失败时支持提示词重试
- 声明不追求流式响应与统一接口，保持精简

## 适用场景

- 在 Elixir 应用中把非结构化文本填充进预定义 schema
- 为 Elixir 项目接入多家 LLM 提供商的 API
- 需要可校验、可重试的结构化 LLM 调用流程

## 场景标签

 · 领域:LLM 基础设施/开发库

## 证据(README 行号)

> L11: InstructorLite provides basic building blocks to embed LLMs into your
> L24: InstructorLite is tested to be compatible with the following providers:

## 星数曲线

```mermaid
xychart-beta
    title "martosaur/instructor_lite 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 144 --> 146
    line [145, 145]
```

2026-11-24 145 → 2026-12-23 145（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a7ea698e9dc4` · [字段定义](../../DATASET.md)*
