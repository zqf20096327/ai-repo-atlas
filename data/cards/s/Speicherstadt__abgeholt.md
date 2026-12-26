# Speicherstadt/abgeholt

⭐ 30 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Speicherstadt/abgeholt) · [官网](https://speicherstadt.org/abgeholt/) · 组织维护

**自托管工具：自动从各在线门户抓取发票并转发到记账或归档应用**

从 Amazon、eBay、GitHub、Google、Tesla 等在线门户自动抓取发票 PDF/XML，经文件 webhook 转发到 Belegt、Haben、Lexware Office 或任何支持上传的应用。抓取路径以 recipe 形式固定回放，运行时不用 AI；AI agent 仅用于编写和修复 recipe（经 MCP server 接入 Claude Code/Claude Desktop）。内置 REST API、OpenAPI 规范与 MCP server，数据加密存于本地数据文件夹，仅监听 127.0.0.1。状态为 Beta，门户改版会导致 recipe 失效。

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

- API recipe 与 Playwright headless 浏览器 recipe 两种抓取方式
- 运行时无 AI：recipe 固定回放，AI 仅辅助编写与修复
- MCP server 支持从 Claude Code/Claude Desktop 触发抓取
- 文件 webhook 转发，内置 Belegt/Haben/Lexware Office 模板与重试

## 适用场景

- 每月自动汇总分布在多个门户的发票
- 把发票直接投递到 Paperless-ngx 等文档归档
- 让 agent 为缺失的门户现场编写抓取 recipe
- 本地管理多个个人/企业门户账号的账单下载

## 场景标签

`浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L46: - **No AI at runtime**: a recipe plays back a fixed path, step by step. That is fast,
> L63: |🤖 **AI assistants**|MCP server at `/api/mcp`: “Fetch all new invoices” from Claude Code or Claude Desktop, with AP
> L147: **What makes Abgeholt special: an AI agent writes the recipes, but a program runs them.** The agent

## 星数曲线

```mermaid
xychart-beta
    title "Speicherstadt/abgeholt 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 32
    line [5, 9, 11, 12, 13, 17, 18, 20, 23, 27, 28, 29, 30, 30]
```

2026-12-03 5 → 2026-12-26 30（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4eda81948c5b` · [字段定义](../../DATASET.md)*
