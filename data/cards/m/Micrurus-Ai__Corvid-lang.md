# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**统一前端、后端、数据库与 AI 调用的编程语言及编译器**

Corvid 是一种全栈编程语言：用单一源文件声明数据库表、action、prompt 与界面，编译器据此生成网页、JSON API（含 OpenAPI 规范）、数据库迁移、类型化 TypeScript/Python/Swift/Kotlin 客户端与测试。AI 调用是语言内的类型化函数，支持输出形状修复、调用记录与离线重放（corvid replay），并可在编译期按模型价格计算 AI 花费上限。默认用录制答案运行，无需 API key；接真实模型可配置 Ollama 或 Claude/OpenAI/Gemini 等兼容服务。项目为 pre-1.0，原生编译、组件化 UI 与包注册表仍在开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单一源文件生成数据库、API、界面、类型化客户端与测试
- prompt 为类型化函数，支持错误形状重问（with repair）
- 记录模型与工具调用，corvid replay 可离线逐步重放生产 bug
- 编译期按模型价格与 token 限额计算 AI 最坏花费并可设预算

## 适用场景

- 用一个语言栈搭建带 AI 调用的 Web 服务
- 在不申请 API key 的前提下离线运行和演示 AI 功能
- 对 AI 输出做精确重放以复现线上问题

## 场景标签

 · 领域:编程语言/开发框架

## 证据(README 行号)

> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L106: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `P
> L129: Corvid is pre-1.0 and moving fast. This README shows only what runs today. Native compilation, the component-based

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 257 --> 259
    line [258, 258]
```

2026-11-29 258 → 2026-12-28 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f2e708fbaccc` · [字段定义](../../DATASET.md)*
