# Speicherstadt/abgeholt

⭐ 41 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Speicherstadt/abgeholt) · [官网](https://speicherstadt.org/abgeholt/) · 组织维护

**自托管发票自动抓取器：从各在线门户取发票并转发到记账/归档应用**

本地运行的开源工具（AGPL-3.0，Beta），通过 API recipe（门户接口+token）或浏览器 recipe（Playwright 无头浏览器复用会话）从 Amazon、eBay、GitHub、Google、Cloudflare 等门户抓取发票，下载 PDF/XML 后经文件 webhook 或邮件转发到 Belegt、Haben、Lexware Office、sevDesk 或 Paperless-ngx 等应用。运行时无 AI：recipe 固定逐步执行；AI 仅用于编写与修复 recipe（经 MCP 连接 Claude Code 等代理）。凭据 AES-256-GCM 加密存储、仅监听 127.0.0.1。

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

- API recipe 与 Playwright 无头浏览器 recipe 两种抓取方式
- 会话/凭据加密存储，运行时不调用 AI，不消耗 token
- 内置 MCP 服务器，可从 Claude Code/Desktop 触发抓取
- 文件 webhook 转发，带模板、重试与多目标配置

## 适用场景

- 月底不用逐个登录几十个门户下载发票
- 把发票自动归档到 Paperless-ngx 等文档系统
- 门户改版后让 AI 代理按错误报告修复 recipe

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L46: - **No AI at runtime**: a recipe plays back a fixed path, step by step. That is fast,
> L147: **What makes Abgeholt special: an AI agent writes the recipes, but a program runs them.** The agent

## 星数曲线

```mermaid
xychart-beta
    title "Speicherstadt/abgeholt 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 43
    line [9, 11, 12, 13, 17, 18, 20, 23, 27, 28, 29, 30, 33, 36, 37, 40, 40]
```

2026-12-04 9 → 2027-01-02 40（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ba4406734dc0` · [字段定义](../../DATASET.md)*
