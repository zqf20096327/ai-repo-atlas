# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**全栈编程语言：一份代码生成界面、后端、数据库与 AI 调用**

Corvid 是一种编程语言及其编译器，将前端、API、数据库、AI 调用、类型客户端与测试合并为单一程序：table 声明数据库表并在各层校验，action 声明一次即生成页面按钮、JSON 端点与助手调用，prompt 是返回类型化值的函数。提供录制回放（corvid replay）、编译期成本预算检查，可生成 TypeScript/Python/Swift/Kotlin 客户端。当前为 pre-1.0，原生编译与组件化 UI 层仍在开发中，无 C 编译器时以解释器运行。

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

- 一份源码同时生成数据库迁移、带 OpenAPI 规范的 JSON API 与页面
- prompt 为类型化函数，模型返回错误形状时可自动修复重试
- 录制并精确回放 AI 运行（corvid replay），编译期计算最坏 AI 花费并可设预算
- 一键生成 TypeScript/Python/Swift/Kotlin 类型化客户端

## 适用场景

- 用一种语言搭建含 AI 调用的小型全栈服务
- 对 AI 输出的可复现性与成本上限有要求的后端开发
- 原型阶段无需 API key 即可用录制答案运行 AI 功能

## 场景标签

`代码生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L104: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `P

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-27", "2026-11-29", "2026-12-17"]
    y-axis "stars" 256 --> 259
    line [258, 257, 258, 258]
```

2026-11-18 258 → 2026-12-17 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2de6a176d17a` · [字段定义](../../DATASET.md)*
