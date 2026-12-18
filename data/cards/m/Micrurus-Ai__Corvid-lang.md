# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**一门把前后端、数据库与 AI 调用写在一个文件里的编程语言**

Corvid 是一门带编译器的编程语言与配套工具链：table 声明数据库表与校验规则，action 声明 API 端点、页面按钮与助手共用的一次操作，prompt 是返回类型化值的 AI 调用函数。编译器生成网页、JSON API、迁移脚本、TypeScript/Python/Swift/Kotlin 客户端，支持录制回放模型调用、编译期 AI 成本预算。默认用录制答案离线运行，接入 Ollama、Claude、OpenAI、Gemini 或 OpenAI 兼容服务需自行指定模型。预 1.0 阶段，原生编译与组件 UI 层仍在开发。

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

- table/action/prompt 一次声明，编译器生成 API、迁移、校验与多语言客户端
- prompt 为类型化函数，错误形状可自动 repair 重试
- 记录模型与工具调用，corvid replay 可逐步复现线上 bug
- 编译期按模型价格与 token 上限计算最坏情况 AI 开销并执行预算

## 适用场景

- 用一门语言搭建带数据库、API 与 AI 调用的全栈小服务
- 无 API key 环境下用录制答案运行和测试 AI 步骤
- 需要类型化 AI 输出与可复现 AI 调用的应用开发

## 场景标签

`代码生成` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L40: **Starts with no API key.** A new project's AI step is answered from recorded answers, so it runs the same for ever
> L104: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `P

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-11-29", "2026-12-18"]
    y-axis "stars" 256 --> 259
    line [258, 257, 258, 258]
```

2026-11-19 258 → 2026-12-18 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0dc692099d91` · [字段定义](../../DATASET.md)*
