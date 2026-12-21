# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**一门统一前端、后端、数据库与 AI 调用的全栈编程语言**

Corvid 是一门编译型编程语言及配套 CLI，用单个源文件声明数据表、动作、页面与 prompt，由编译器生成 Web 页面、JSON API（含 OpenAPI 规范）、数据库迁移、类型化客户端与测试。prompt 被声明为类型化函数，输出类型不匹配时可触发修复重问；模型调用被记录，可用 corvid replay 精确重放；编译期按模型价格与 token 限额计算 AI 支出预算。新项目默认使用录制答案离线运行，无需 API key；也可通过 Ollama 本地模型或 Claude/OpenAI/Gemini 等获取真实回答。项目处于 pre-1.0 阶段，原生编译、组件化 UI 层与包注册表仍在开发中。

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

- 单文件声明生成数据库、API、页面、类型化客户端与测试
- prompt 为类型化函数，支持 wrong-shape 修复重问
- 录制模型调用支持 corvid replay 精确重放生产 bug
- 编译期计算 AI 最坏支出并强制预算

## 适用场景

- 用一个 Corvid 文件搭出带数据库、API 和 AI 调用的完整服务
- 不想在前端、后端、ORM、AI SDK 之间手工同步类型与校验
- 需要离线或无 API key 演示 AI 功能的应用原型
- 要求 AI 调用可复现、成本可控的生产服务

## 场景标签

 · 领域:编程语言/全栈开发

## 证据(README 行号)

> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L106: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `P

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-29", "2026-12-21"]
    y-axis "stars" 256 --> 259
    line [258, 257, 258, 258]
```

2026-11-22 258 → 2026-12-21 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `26c61e4b3d7a` · [字段定义](../../DATASET.md)*
