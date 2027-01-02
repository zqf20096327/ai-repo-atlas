# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · [官网](https://demo.corvid-lang.org/) · 组织维护

**全栈编程语言：用一种语言写前端、后端、数据库与 AI 调用**

Corvid 是一门带编译器的编程语言，目标是用单一程序替代前端、后端、数据库层与 AI 库四个代码库：table 声明数据库表并在页面表单、API 与模型返回三处校验，action 声明一次即同时成为页面按钮、JSON 端点与 AI 助手的调用入口，prompt 是返回类型化值的函数并支持 with repair 修复。提供编译期 AI 成本上限计算、AI 调用录制与 corvid replay 复现、TypeScript/Python/Swift/Kotlin 客户端生成。新项目默认用录制答案离线运行，无需 API key；pre-1.0，原生编译、组件化 UI 层与包注册表仍在开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- table/action/prompt 一次声明，数据库、API、界面与 AI 共用同一类型
- 编译期计算最坏情况 AI 花费，可设预算超限不编译
- 记录模型与工具调用，corvid replay 逐步复现生产 bug
- 生成 TypeScript 类型化客户端及 Python/Swift/Kotlin 类型化模型

## 适用场景

- 一个文件搭建带数据库、校验和 AI 调用的完整服务
- 为 AI 助手暴露受限的应用操作而无需另写 agent API
- 需要离线、无 key 复现 AI 行为的演示与测试

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L11: Corvid replaces all of it with one program and one compiler. You write the app once. Corvid gives you the web pages
> L106: **AI is part of the language, not a library.** A prompt is a typed function. Ask for a `Priority` and you get a `P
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `b933abd67524` · [字段定义](../../DATASET.md)*
