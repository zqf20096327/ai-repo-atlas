# Speicherstadt/abgeholt

⭐ 40 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Speicherstadt/abgeholt) · [官网](https://speicherstadt.org/abgeholt/) · 组织维护

**自托管工具：自动抓取各在线门户发票并转发到记账/归档应用**

从 Amazon、eBay、GitHub、Google 等在线门户自动抓取发票，经文件 webhook 转发到 Belegt、Haben、Paperless-ngx 等归档或记账应用。抓取用 API recipe 或 Playwright 无头浏览器回放固定路径，运行时不调用 AI；AI agent（经 MCP 接入 Claude Code/Claude Desktop）只负责编写和修复 recipe。凭据加密存储于本地数据目录，仅监听 127.0.0.1，AGPL-3.0 开源、无订阅。提供 Linux/Windows/macOS 单文件安装包与 Bun 源码构建。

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

- API 与浏览器两类 recipe，浏览器回放用 Playwright 无头运行
- MCP 服务器支持从 Claude Code/Desktop 触发抓取与开发 recipe
- 文件 webhook 转发带模板、占位符与 1 分钟到 24 小时重试
- 单文件应用支持 Linux/Windows/macOS，凭据 AES-256-GCM 加密存储

## 适用场景

- 月底不再逐个登录各门户手动下载发票
- 把发票自动归档到 Paperless-ngx 等文档系统
- 为缺失的门户让 AI agent 协助编写抓取 recipe

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L46: - **No AI at runtime**: a recipe plays back a fixed path, step by step. That is fast,
> L147: **What makes Abgeholt special: an AI agent writes the recipes, but a program runs them.** The agent
> L148: explores the portal once, writes the path down as code and tests it in the app. After that the recipe runs

## 星数曲线

```mermaid
xychart-beta
    title "Speicherstadt/abgeholt 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 43
    line [5, 9, 11, 12, 13, 17, 18, 20, 23, 27, 28, 29, 30, 33, 36, 37, 40, 40]
```

2026-12-03 5 → 2027-01-01 40（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b7a5310aea64` · [字段定义](../../DATASET.md)*
