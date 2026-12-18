# gobuildwp/wordpress-mcp-ai-gobuildwp

⭐ 68 · PHP · GPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/gobuildwp/wordpress-mcp-ai-gobuildwp) · [官网](https://gobuildwp.com) · 组织维护

**把 WordPress 站点变成 MCP 服务器，供 AI 客户端安全建站与运维**

自托管的 WordPress 插件，将站点转换为 MCP 服务器，基于 WordPress Abilities API 注册 283 个类型化能力（读写文章、Elementor、Gutenberg、菜单、媒体、SEO、PageSpeed 检查、WooCommerce 读取等），供 Claude、ChatGPT、Cursor 等 MCP 客户端发现与调用。内置人工审批、撤销账本、安全配置档、批量调用与速率限制；Pro 版增加 WooCommerce 写入、安全更新、备份等，Cloud 为可选多站托管链接。需 WordPress 与 PHP 运行环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 283 个类型化 WordPress 能力，通过三工具接口供 MCP 客户端调用
- 每次写入可撤销，带审批流程与变更账本
- 免费版含完整 WordPress MCP 服务器与 Elementor MCP 服务器
- 支持批量调用（单次最多 20 个能力）与 MCP 工具预设权限集

## 适用场景

- 用 Claude Code 或 Cursor 通过对话搭建和修改 WordPress 页面
- 对站点做可撤销的批量内容、SEO 与可访问性整改
- 集中管理多个站点并控制 agent 可执行的操作范围

## 场景标签

 · 领域:网站开发/CMS 工具

## 证据(README 行号)

> L14: **GoBuildWP turns your WordPress site into an MCP server.** Connect Claude, ChatGPT, Claude Code, Codex, Cursor or 
> L79: GoBuildWP is a self-hosted **WordPress MCP server** built on the WordPress Abilities API and the official WordPress
> L81: It is a control layer, not an AI wrapper. **No AI model is bundled**: your MCP client brings its own model access, 

## 星数曲线

```mermaid
xychart-beta
    title "gobuildwp/wordpress-mcp-ai-gobuildwp 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-19 65 → 2026-12-18 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7bbfb1d51fc4` · [字段定义](../../DATASET.md)*
