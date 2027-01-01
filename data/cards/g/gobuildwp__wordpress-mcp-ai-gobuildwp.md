# gobuildwp/wordpress-mcp-ai-gobuildwp

⭐ 68 · PHP · GPL-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/gobuildwp/wordpress-mcp-ai-gobuildwp) · [官网](https://gobuildwp.com) · 组织维护

**把 WordPress 站点变成 MCP 服务器，供 AI 客户端构建与维护站点**

一个自托管的 WordPress 插件，基于 WordPress Abilities API 与官方 MCP Adapter，将站点能力暴露为类型化的 MCP 工具，供 Claude、ChatGPT、Cursor 等 MCP 客户端调用，用于构建和编辑页面、Elementor 布局、Gutenberg 区块、菜单、媒体与 SEO 元数据，并执行 PageSpeed 检查、安全扫描、备份与更新。安全机制包括用户权限、安全配置档、审批卡片、内容丢失防护与可撤销的变更台账。插件本身不含 AI 模型，模型由客户端提供；Pro 版增加 WooCommerce 写入、更多页面构建器与备份等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免费插件即提供完整 WordPress MCP 服务器与免费的 Elementor MCP 服务器
- 每次写入均记录，可按单次变更、批次或整个 agent 会话撤销
- 内建安全机制：权限守卫、审批卡片、内容丢失防护、哈希链变更台账
- 一次批量调用可运行至多 20 个能力，各自带权限检查与变更日志

## 适用场景

- 用 Claude 或 Cursor 对话式地搭建和修改 Elementor/Gutenberg 页面
- 对 WordPress 站点执行 SEO 审计、无障碍审计与 PageSpeed 检查
- 在多站点场景通过 GoBuildWP Cloud 统一管理并运行安全更新与备份

## 场景标签

 · 领域:建站/CMS 工具链

## 证据(README 行号)

> L14: **GoBuildWP turns your WordPress site into an MCP server.** Connect Claude, ChatGPT, Claude Code, Codex, Cursor or 
> L94: GoBuildWP is a self-hosted **WordPress MCP server** built on the WordPress Abilities API and the official WordPress
> L96: It is a control layer, not an AI wrapper. **No AI model is bundled**: your MCP client brings its own model access, 

## 星数曲线

```mermaid
xychart-beta
    title "gobuildwp/wordpress-mcp-ai-gobuildwp 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-16", "2027-01-01"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 68]
```

2026-12-02 66 → 2027-01-01 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `93c159a6fee7` · [字段定义](../../DATASET.md)*
