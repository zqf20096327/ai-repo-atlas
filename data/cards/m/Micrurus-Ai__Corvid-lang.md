# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**一门全栈编程语言：一个文件写界面、后端、数据库与 AI 调用**

Corvid 是一门全栈编程语言及配套编译器：用单个源文件声明数据库表、动作、AI prompt 与界面，编译器据此生成网页、JSON API（含 OpenAPI 规范）、迁移脚本、类型化客户端（TypeScript/Python/Swift/Kotlin）、测试与 AI 评估。关键机制包括：类型化 prompt（模型输出为类型化值并可自动修复格式）、AI 调用录制与精确重放、编译期 AI 成本预算检查、默认使用录制答案实现无 API key 离线运行。当前为 pre-1.0，原生编译、组件化 UI 层与包注册表仍在开发中。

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

- AI 调用录制/重放（corvid replay）可逐步复现生产 bug
- 编译期计算 AI 花费上限，超预算代码不通过编译
- 默认录制答案模式：新项目无需 API key 即可离线运行
- 一个动作声明同时供页面表单、JSON 端点与 AI 助手调用

## 适用场景

- 用一门语言替代前端+后端+ORM+AI SDK 的多代码库组合
- 团队需要精确复现和调试 AI 调用相关的线上问题
- 在编译阶段控制 AI 调用的成本预算
- 快速生成带校验、迁移与类型化客户端的全栈服务

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L106: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `P

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-29", "2026-12-19"]
    y-axis "stars" 256 --> 259
    line [258, 257, 258, 258]
```

2026-11-20 258 → 2026-12-19 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d5ffc0e1fc08` · [字段定义](../../DATASET.md)*
