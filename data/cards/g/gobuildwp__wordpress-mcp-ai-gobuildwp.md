# gobuildwp/wordpress-mcp-ai-gobuildwp

⭐ 66 · PHP · GPL-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/gobuildwp/wordpress-mcp-ai-gobuildwp) · [官网](https://gobuildwp.com) · 组织维护

**把 WordPress 站点变成 MCP 服务器，供 Claude/ChatGPT/Cursor 等 AI 客户端操作建站**

自托管的 WordPress MCP 服务器插件，基于 WordPress Abilities API 与官方 MCP Adapter，通过紧凑的三工具接口让 AI 客户端发现并调用类型化的 WordPress 能力：构建编辑页面、Elementor/Gutenberg 内容、菜单、媒体与 SEO 元数据，检查 PageSpeed 与安全，读取 WooCommerce。不内置任何模型，模型访问由 MCP 客户端自带；写入受用户权限、安全配置和可撤销变更账本约束，支持人工确认、逐条或整会话撤销。免费插件含完整 MCP 与 Elementor MCP 服务器，Pro 增加付费功能，GoBuildWP Cloud 为可选托管多站链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 三工具接口暴露类型化 WordPress 能力，带权限检查、安全配置与哈希链变更账本
- 免费提供完整 WordPress MCP 服务器与 Elementor MCP 服务器，无需许可、密钥或账号
- 每次写入可撤销（逐条、批量或整会话），破坏性调用可要求人工确认
- 批量调用最多 20 个能力，代理工作期间的邮件默认暂存由人工发送

## 适用场景

- 用 Claude Code 或 Cursor 对话式搭建和修改 WordPress/Elementor 页面
- 对站点做 WCAG 无障碍、断链、PageSpeed 与文件完整性审计并撤销式修复
- 一个界面管理多个站点的 SEO、维护模式、重定向与备份
- 为 AI 客户端提供 llms.txt 而不覆盖物理文件

## 场景标签

 · 领域:建站/CMS 工具

## 证据(README 行号)

> L14: **GoBuildWP turns your WordPress site into an MCP server.** Connect Claude, ChatGPT, Claude Code, Codex, Cursor or 
> L63: GoBuildWP is a self-hosted **WordPress MCP server** built on the WordPress Abilities API and the official WordPress
> L65: It is a control layer, not an AI wrapper. **No AI model is bundled**: your MCP client brings its own model access, 

## 星数曲线

```mermaid
xychart-beta
    title "gobuildwp/wordpress-mcp-ai-gobuildwp 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-22", "2026-12-02"]
    y-axis "stars" 61 --> 67
    line [62, 63, 64, 65, 66, 66]
```

2026-10-30 62 → 2026-12-02 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b9e2e23ea16b` · [字段定义](../../DATASET.md)*
