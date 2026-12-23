# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**一门编译语言：用一份代码同时产出前端、后端、数据库与 AI 调用**

Corvid 是一种编程语言及其编译器/CLI，定位是让应用的前端页面、JSON API、数据库迁移、AI 调用、类型化客户端与测试在同一份代码中声明，由编译器保持各层同步。关键机制包括：table/action/prompt 一处声明多处使用、prompt 作为返回类型化值的函数并支持 with repair 重试、AI 调用录制与 corvid replay 精确重放、编译期按模型价格与 token 上限核算 AI 开销预算。安装脚本下载预构建二进制；默认无 API key 即可运行（使用录制答案），可配置 Ollama 或各家 API。状态为 pre-1.0，原生编译与组件化 UI 层仍在开发中。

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

- table/action/prompt 单处声明，编译器跨页面、API、数据库、AI 各层同步
- prompt 是类型化函数，模型输出错误形状时 with repair 自动重问
- AI 调用与工具调用可录制，corvid replay 无需调用模型即可逐步重放
- 编译期基于模型价格与 token 限制核算函数最坏 AI 开销，可设预算门槛

## 适用场景

- 用一个语言快速搭出带数据库、API 和 AI 分类的完整小服务
- 本地离线演示 AI 功能（录制答案，无需 API key）
- 需要精确重放生产环境 AI bug 的团队
- 想在编译期控制 AI 调用成本预算的项目

## 场景标签

 · 领域:编程语言/全栈开发工具

## 证据(README 行号)

> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L40: **Starts with no API key.** A new project's AI step is answered from recorded answers, so it runs the same for ever
> L106: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `P

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-23"]
    y-axis "stars" 256 --> 259
    line [258, 257, 258, 258]
```

2026-11-24 258 → 2026-12-23 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bc4c84ff3a92` · [字段定义](../../DATASET.md)*
