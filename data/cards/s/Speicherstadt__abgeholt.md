# Speicherstadt/abgeholt

⭐ 28 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Speicherstadt/abgeholt) · [官网](https://speicherstadt.org/abgeholt/) · 组织维护

**自动从各在线门户抓取发票并转发到记账/归档工具的自托管应用**

Abgeholt 通过 API 配方或 Playwright 无头浏览器配方，从 Amazon、eBay、GitHub、Google、Tesla 等门户抓取用户自己的发票 PDF/XML，存入本地数据文件夹，并通过文件 webhook（multipart/form-data）转发到 Belegt、Haben、Lexware Office 或任何支持上传的应用。登录使用门户真实页面，仅存储加密会话；运行时不用 AI，AI 仅用于编写和修复配方（经 MCP 由 Claude Code 等 agent 完成）。提供 REST API、OpenAPI 规范与 MCP server，状态为 Beta，许可证 AGPL-3.0。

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

- API 与 Playwright 浏览器两类配方，内置 Amazon/eBay/GitHub/Tesla/Booking.com/Airbnb 等门户配方
- 文件 webhook 转发带模板（Belegt/Haben/Lexware Office）、重试与占位符
- MCP server 与 REST API/OpenAPI；agent 编写并测试新配方，运行时无 AI 调用
- 凭据 AES-256-GCM 加密存本地，仅监听 127.0.0.1

## 适用场景

- 月底不再逐个登录几十个门户手动下载发票
- 把新发票自动推送到 Paperless-ngx 等文档归档
- 让 Claude Code 等 agent 为缺失的门户编写并修复抓取配方

## 场景标签

`浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L46: - **No AI at runtime**: a recipe plays back a fixed path, step by step. That is fast,
> L147: **What makes Abgeholt special: an AI agent writes the recipes, but a program runs them.** The agent
> L148: explores the portal once, writes the path down as code and tests it in the app. After that the recipe runs

## 星数曲线

```mermaid
xychart-beta
    title "Speicherstadt/abgeholt 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3 --> 30
    line [5, 9, 11, 12, 13, 17, 18, 20, 23, 27, 28, 28]
```

2026-12-03 5 → 2026-12-20 28（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8c848ae48137` · [字段定义](../../DATASET.md)*
