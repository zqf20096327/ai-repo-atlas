# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**统一前后端、数据库与 AI 的全栈编程语言与编译器**

Corvid 是一门全栈编程语言及其编译器：应用类型、数据表、action、prompt 在同一文件声明一次，编译器据此生成网页、JSON API、数据库迁移、TypeScript/Python/Swift/Kotlin 类型化客户端与测试。AI 调用是语言内的类型化 prompt 函数，支持错误形状重试（with repair）、调用记录与逐步回放（corvid replay）、编译期 AI 成本上限校验。默认用录制答案离线运行无需 API key；安装脚本下载预编译二进制并自动装 VS Code 系编辑器扩展；原生编译链接需系统 C 编译器。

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

- table/action/prompt 一次声明，编译器生成 API、迁移、类型化客户端与测试
- AI prompt 为类型化函数，支持 with repair 重试与 corvid replay 精确回放
- 编译期从模型价格与 token 上限计算最坏 AI 开销并强制预算
- 默认录制答案离线运行，无需 API key

## 适用场景

- 用一门语言开发含 AI 调用的全栈 Web 服务
- 复现生产环境 AI 调用相关的 bug
- 为 AI 功能设置成本预算并在编译期拦截超支代码

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L106: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `P
> L40: **Starts with no API key.** A new project's AI step is answered from recorded answers, so it runs the same for ever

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e00e60a7c690` · [字段定义](../../DATASET.md)*
