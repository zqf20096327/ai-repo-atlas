# bilalnaseer/wsp-wordpress-mcp

⭐ 78 · PHP · GPL-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/bilalnaseer/wsp-wordpress-mcp) · [官网](https://wspmcp.com) · 组织维护

**让 AI 编码代理通过聊天管理 WordPress 站点的免费 MCP 插件**

一个免费的 WordPress MCP 插件，内置 200+ 工具，将 Claude、ChatGPT、Cursor 等 MCP 客户端连接到 WordPress 站点，支持文章/页面读写、WooCommerce 订单与商品管理、SEO（Yoast/Rank Math）、插件主题安装、菜单、用户与站点设置等操作。安全机制包括每个工具的独立开关（写操作默认关闭）、基于 WordPress 用户权限的访问控制、内置审计日志与用量分析面板。要求 WordPress 6.9+ 与 PHP 7.4+，Claude Desktop/OpenClaw 需 Node.js 18+ 的 mcp-remote 桥接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 200+ MCP 工具，覆盖内容、WooCommerce、SEO、插件/主题管理
- 每个工具独立开关，写操作默认关闭，权限跟随 WordPress 用户角色
- 内置审计日志与用量分析面板，数据存于用户自有数据库
- 支持 OAuth 连接与站点上下文（AGENTS.md）配置以减少 token 消耗

## 适用场景

- 用自然语言让 AI 起草并保存博客文章草稿
- 让 AI 检查缺少 meta description 的页面并补充 SEO 信息
- 通过对话查看和处理 WooCommerce 订单、管理商品与优惠券
- 让 AI 代为安装插件、切换主题、管理菜单与用户

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: WSP MCP is a **free MCP plugin for WordPress**. Install it, connect your AI app, and just ask:
> L23: - 🤖 **Works with your AI app** — Claude (web, desktop, mobile), ChatGPT, Cursor, Codex, Google Antigravity, OpenCla
> L27: > **What is MCP?** The Model Context Protocol is the standard way AI assistants connect to other apps. Once your si

## 星数曲线

```mermaid
xychart-beta
    title "bilalnaseer/wsp-wordpress-mcp 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 68 --> 79
    line [69, 70, 69, 71, 73, 74, 75, 77, 78, 78]
```

2026-10-29 69 → 2026-12-01 78（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f6eaf073e40b` · [字段定义](../../DATASET.md)*
