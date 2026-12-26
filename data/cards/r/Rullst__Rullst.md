# Rullst/Rullst

⭐ 23 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Rullst/Rullst) · [官网](https://rullst.win) · 个人维护

**为人类与 AI 协作编程设计的 Rust 全栈 Web 框架**

基于 Axum、Tokio、SQLx 的 batteries-included Web 框架：CLI 生成项目即可获得安全头、CSRF、生产环境 WAF、Argon2id 会话、ORM 与迁移、后台任务、邮件、Stripe 计费、Nexus 管理面板和含 Clippy/cargo audit 的 CI 工作流。页面用编译期 html! 宏服务端渲染（HTMX），无 Node.js 构建步骤。面向想用 Rust 快速构建安全 Web 应用、且使用 AI 辅助编程的开发者；版本 13.1.0-rc.2 仍为候选版本。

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

- cargo rullst new 一条命令生成含安全层、测试与 CI 的项目
- 编译期 html! 宏：模板错误在构建期报错，XSS 转义内置
- 内置 AI 集成：OpenAI、Claude、Gemini、DeepSeek、Ollama，附 prompt 注入过滤与 PII 掩码
- 为 AI 辅助编程发布 llms.txt，每个新项目生成 AGENTS.md 与上下文映射

## 适用场景

- 快速生成带认证、计费、管理面板的 SaaS 应用骨架
- 在 Rust 中开发无需 JavaScript 打包的服务端渲染页面
- 在 AI 编码助手中使用框架提供的项目上下文文件

## 场景标签

 · 领域:Web 开发框架

## 证据(README 行号)

> L8:  A batteries-included web framework for Rust: server-rendered pages, an ORM, sign-in, jobs, mail, billing and an adm
> L145:  One framework, the whole product. Security built in: secure headers, CSRF and a WAF on every server; Argon2id ses
> L165: - 🤖 **For AI assistants:** the site publishes `llms.txt`

## 星数曲线

```mermaid
xychart-beta
    title "Rullst/Rullst 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-27 21 → 2026-12-26 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `74ebe0113a80` · [字段定义](../../DATASET.md)*
