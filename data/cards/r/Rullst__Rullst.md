# Rullst/Rullst

⭐ 23 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Rullst/Rullst) · [官网](https://rullst.win) · 个人维护

**为人类与 AI 编码设计的 Rust 全栈 Web 框架**

基于 Axum、Tokio、SQLx 的 Rust Web 框架：CLI 生成带安全层、测试与 CI 的项目，内置服务端渲染（html! 宏）、ORM/迁移、Argon2id 登录、后台任务、邮件、Stripe 计费与管理面板。默认开启安全头、CSRF，生产环境启用 WAF。支持 SQLite/PostgreSQL/MySQL。为 AI 辅助编码提供 llms.txt、AGENTS.md、context-map.json 等项目上下文文件，内置 OpenAI/Claude/Gemini/DeepSeek/Ollama 集成并带提示注入过滤与 PII 掩码。首次编译需数分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- cargo rullst CLI 生成项目，内置安全层、烟雾测试与 CI 工作流
- html! 编译期宏做服务端渲染，无需 Node.js/npm 构建
- 内置 OpenAI/Claude/Gemini/DeepSeek/Ollama 集成，带提示注入过滤与 PII 掩码
- 生成 AI 上下文文件（llms.txt、AGENTS.md、context-map.json），命令支持 --json

## 适用场景

- 快速生成带认证、计费与管理后台的 SaaS 应用
- 在严格 CSP 下用 htmx 构建服务端渲染页面
- 让 AI 编码助手获得完整项目上下文来写 Rust 代码
- 构建 JSON REST API 供 React/Vue/Svelte 前端使用

## 场景标签

 · 领域:软件开发/Web 框架

## 证据(README 行号)

> L8:  A batteries-included web framework for Rust: server-rendered pages, an ORM, sign-in, jobs, mail, billing and an adm
> L144:  One framework, the whole product. Security built in: secure headers, CSRF and a WAF on every server; Argon2id ses
> L164: - 🤖 **For AI assistants:** the site publishes `llms.txt`

## 星数曲线

```mermaid
xychart-beta
    title "Rullst/Rullst 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-23", "2026-12-31"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-12-02 21 → 2026-12-31 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f12b440bff76` · [字段定义](../../DATASET.md)*
