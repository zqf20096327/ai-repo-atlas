# Speicherstadt/abgeholt

⭐ 28 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Speicherstadt/abgeholt) · [官网](https://speicherstadt.org/abgeholt/) · 组织维护

**自托管发票自动抓取器：从各在线门户取发票并转发**

自托管的开源工具，从 Amazon、eBay、GitHub、Google、Cloudflare 等在线门户自动抓取发票，经文件 webhook 转发到 Belegt、Haben、Lexware Office 或任何支持上传的应用。抓取由「recipe」驱动：API recipe 走门户接口，浏览器 recipe 用 Playwright 无头回放固定路径，运行时不调用 AI。AI 仅用于编写和修复 recipe：通过 MCP server（/api/mcp）接入 Claude Code/Claude Desktop 等 agent，由 agent 探索门户并生成、测试、修复 recipe。提供 Linux/Windows/macOS 单文件应用与 REST/OpenAPI，凭证加密存储于本地数据文件夹，仅监听 127.0.0.1。状态为 Beta，门户改版会导致 recipe 失效。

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

- API 与 Playwright 浏览器两类 recipe，运行时无 AI、无 token 消耗
- MCP server 供 Claude Code/Claude Desktop 查询抓取或协作开发 recipe
- 文件 webhook 转发，内置 Belegt/Haben/Lexware Office 模板，带重试机制
- 单文件应用覆盖 Linux/Windows/macOS，凭证 AES-256-GCM 加密本地存储

## 适用场景

- 月底不用逐个登录二十个门户手动下载发票
- 把发票自动归档到 Paperless-ngx 等文档管理系统
- 门户缺失时让本地 agent 协作编写并测试新 recipe
- 在无屏幕服务器上无头定时抓取发票

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Abgeholt fetches your invoices from online portals, from Amazon to your mobile provider, and hands them on,
> L46: - **No AI at runtime**: a recipe plays back a fixed path, step by step. That is fast,
> L63: |🤖 **AI assistants**|MCP server at `/api/mcp`: “Fetch all new invoices” from Claude Code or Claude Desktop, with AP

## 星数曲线

```mermaid
xychart-beta
    title "Speicherstadt/abgeholt 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 3 --> 30
    line [5, 9, 11, 12, 13, 17, 18, 20, 23, 27, 28, 28]
```

2026-12-03 5 → 2026-12-22 28（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1b7908109ef8` · [字段定义](../../DATASET.md)*
