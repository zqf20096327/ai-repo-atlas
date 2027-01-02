# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**一门覆盖前后端、数据库与 AI 调用的全栈编程语言**

Corvid 是一种以 Rust 编译器为核心的全栈编程语言：一个源文件同时声明数据库表、动作、页面与 prompt，编译器据此生成 Web 页面、JSON API、迁移脚本、类型化客户端（TypeScript/Python/Swift/Kotlin）与测试。AI 调用以类型化 prompt 函数内置于语言中，支持录制回放（corvid replay）与编译期成本预算校验。新项目默认用录制答案离线运行、无需 API key；真实模型可接 Ollama 或多家 API。提供 macOS/Linux/Windows 安装脚本与浏览器 playground。当前为 pre-1.0，原生编译与组件 UI 层仍在开发。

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

- 单一源文件生成页面、API、数据库迁移、类型客户端与测试
- prompt 是类型化函数，支持 with repair 重试与录制回放（corvid replay）
- 编译期最坏情况 AI 成本预算校验
- 默认录制答案模式，无需 API key 即可离线运行

## 适用场景

- 用一个语言写全栈应用而不拼接多套代码库
- 给内部工具加需要结构化 AI 输出的功能
- 离线演示 AI 应用原型（录制答案）
- 需要对 AI 调用做成本预算与可复现调试的项目

## 场景标签

 · 领域:编程语言/全栈开发

## 证据(README 行号)

> L3: ### Build the whole app in one language. Interface, backend, database and AI.
> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L129: Corvid is pre-1.0 and moving fast. This README shows only what runs today. Native compilation, the component-based

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 257 --> 259
    line [258, 258]
```

2026-12-04 258 → 2027-01-02 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3784bbda0531` · [字段定义](../../DATASET.md)*
