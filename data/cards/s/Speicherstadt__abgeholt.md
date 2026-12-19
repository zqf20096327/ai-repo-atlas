# Speicherstadt/abgeholt

⭐ 28 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Speicherstadt/abgeholt) · [官网](https://speicherstadt.org/abgeholt/) · 组织维护

**自托管的账单抓取工具：从在线门户取回发票并转发**

自托管的发票收集应用：通过 API 或 Playwright 无头浏览器（使用用户自己的会话）从 Amazon、eBay、Cloudflare、GitHub 等门户取回发票 PDF/XML，经文件 Webhook（multipart/form-data）转发到 Belegt、Haben 或任何带上传接口的应用（如 Paperless-ngx）。每个门户对应一个'配方'（recipe）；配方由 AI Agent 协助编写与修复，运行时不调用 AI。支持多账户、会话记住登录、2FA/Captcha 登录窗口、去重抓取、定时自动抓取、REST API 与 MCP 服务器。提供 Linux/Windows/macOS 单文件安装包，需 Bun 1.4 从源码构建。AGPL-3.0，开发中状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- API 配方与 Playwright 浏览器配方两类抓取方式，运行时无 AI 调用
- 文件 Webhook 转发（1 分钟至 24 小时重试），预置 Belegt 与 Haben 模板
- MCP 服务器 /api/mcp，可从 Claude Code 或 Claude Desktop 操作
- REST API 与 OpenAPI 描述，登录会话与凭据本地加密存储

## 适用场景

- 每月自动从多个客户门户收集发票，免去逐个登录下载
- 把发票自动归档到 Belegt 或 Paperless-ngx 等文档库
- 将发票直接推送到 Haben 记账系统
- 缺少门户配方时让 AI Agent 协助生成并测试

## 场景标签

`浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L51: - **Ohne KI zur Laufzeit**: Ein Rezept spielt einen festen Weg ab, Schritt für Schritt. Das ist schnell,
> L52:  nachvollziehbar und kostet keine Tokens. Die KI hilft nur beim Schreiben und Reparieren der Rezepte.
> L191: **Das Besondere an Abgeholt: Rezepte schreibt ein KI-Agent, aber ausführen tut sie ein Programm.** Der Agent
> L192: erkundet das Portal einmal, schreibt den Weg als Code auf und testet ihn in der App. Danach läuft das Rezept

## 星数曲线

```mermaid
xychart-beta
    title "Speicherstadt/abgeholt 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 30
    line [5, 9, 11, 12, 13, 17, 18, 20, 23, 27, 28]
```

2026-12-03 5 → 2026-12-19 28（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1c136c8d144b` · [字段定义](../../DATASET.md)*
