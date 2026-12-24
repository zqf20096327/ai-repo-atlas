# Rullst/Rullst

⭐ 23 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Rullst/Rullst) · [官网](https://rullst.win) · 个人维护

**为 Rust 开发者提供安全默认的全栈 Web 框架**

基于 Axum、Tokio 和 SQLx 的 batteries-included Rust Web 框架，内置服务端渲染（html! 宏）、ORM（SQLite/PostgreSQL/MySQL）、登录（Argon2id/passkeys/OAuth2）、后台任务、邮件、Stripe 计费与管理面板；安全头、CSRF 与 WAF 默认开启（开发环境 WAF 仅记录日志）。通过 cargo-rullst CLI 生成项目，自带冒烟测试、安全测试与 CI 工作流；面向 AI 编码提供 llms.txt、AGENTS.md 与 --json 输出，并内置 OpenAI/Claude/Gemini/DeepSeek/Ollama 集成（含提示注入过滤与 PII 掩码）。当前 13.1 为 release candidate。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 CLI 生成含安全层、测试与 CI 的项目（Blank/API/SaaS 三种 starter）
- 默认开启 secure headers、CSRF 与 WAF，WAF 在生产/staging 拒绝可疑请求
- html! 宏编译期检查页面，HTMX-ready，无 Node.js/npm 构建
- 内置 OpenAI、Claude、Gemini、DeepSeek、Ollama 集成与提示注入过滤、PII 掩码

## 适用场景

- 生成带登录、计费、管理面板的 SaaS 项目骨架
- 构建服务端渲染网页或 JSON REST API
- 在 Rust 项目中接入多家 LLM 提供商

## 场景标签

 · 领域:软件开发/Web 框架

## 证据(README 行号)

> L8:  A batteries-included web framework for Rust: server-rendered pages, an ORM, sign-in, jobs, mail, billing and an adm
> L36: One CLI generates a project whose security layers, tests and CI are already in
> L145:  One framework, the whole product. Security built in: secure headers, CSRF and a WAF on every server; Argon2id ses

## 星数曲线

```mermaid
xychart-beta
    title "Rullst/Rullst 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-25 21 → 2026-12-24 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c663f4cb7a5d` · [字段定义](../../DATASET.md)*
