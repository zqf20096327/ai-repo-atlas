# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · 组织维护

**面向开发者的全栈编程语言：接口、后端、数据库与 AI 一体编译**

Corvid 是一种编译型编程语言，用一个程序和编译器替代前端、后端、数据库层与 AI 库四套代码：声明类型、表与 action 后，由编译器生成网页、JSON API（含 OpenAPI spec）、数据库迁移、各端 typed 客户端（TypeScript/Python/Swift/Kotlin）及测试。AI 调用以 typed prompt 函数内建于语言，支持错误修复重试、调用录制与 `corvid replay` 精确重放、编译期 AI 成本预算检查。当前为 pre-1.0，原生编译、组件 UI 层与包注册表仍在开发中，未装 C 编译器时 `corvid run` 回退到解释器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一份声明同时驱动数据库、API、界面与 AI 调用，重命名字段可跨层检查影响
- typed prompt 函数与 `with repair` 机制：模型输出形状错误时自动指出并重试
- 录制模型/工具调用、时间与随机性，`corvid replay` 无需调模型即可复现线上 bug
- 编译期根据模型价格与 token 上限计算最坏情况 AI 花费，超预算代码不通过编译

## 适用场景

- 用单一语言构建带 AI 调用的全栈应用，替代 TypeScript/Python/SQL 多栈拼接
- 需要精确复现和测试 AI 调用行为的开发流程
- 对 AI 调用成本设预算并在编译/运行期强制执行

## 场景标签

 · 领域:开发工具/编程语言

## 证据(README 行号)

> L3: ### Build the whole app in one language. Interface, backend, database and AI.
> L7: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages,
> L47: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `Pr

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 4 点)"
    x-axis ["2026-11-15", "2026-11-27", "2026-11-29", "2026-12-14"]
    y-axis "stars" 256 --> 259
    line [258, 257, 258, 258]
```

2026-11-15 258 → 2026-12-14 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2d41127dcfd0` · [字段定义](../../DATASET.md)*
