# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**一门语言写全栈应用：前端、后端、数据库与 AI 一体**

Corvid 是一门带编译器的编程语言，用一个源文件声明数据表、校验规则、action、页面按钮与 prompt，生成数据库迁移、JSON API（含 OpenAPI spec）、类型化前端与 TypeScript/Python/Swift/Kotlin 客户端。AI 调用是语言内的类型化函数，支持 with repair 重试、运行记录与 corvid replay 精确复现、编译期 AI 成本预算检查。新项目默认用录制答案离线运行，无需 API key。pre-1.0，原生编译、组件 UI 层与包注册表仍在开发中。安装器提供预编译二进制，macOS/Linux/Windows 均有安装脚本。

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

- table/action/prompt 单一声明，编译器跨数据库、API、界面、AI 各层保持同步
- prompt 是类型化函数，with repair 可对形状错误的模型输出自动重问
- corvid replay 记录模型/工具调用与随机性，离线精确复现 AI bug
- 编译期计算 AI 最坏花费，超预算代码不编译

## 适用场景

- 在一个语言里搭建含 AI 调用的全栈服务，省去多套代码库的胶水
- 为 AI 调用设置成本预算并在编译期拦截超支代码
- 离线复现生产环境的 AI 调用 bug
- 一键生成给前端/移动端的类型化 API 客户端

## 场景标签

 · 领域:编程语言/全栈开发框架

## 证据(README 行号)

> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L106: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `P

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 257 --> 259
    line [258, 258]
```

2026-12-01 258 → 2026-12-30 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6487b532d6c6` · [字段定义](../../DATASET.md)*
