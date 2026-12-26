# gobuildwp/wordpress-mcp-ai-gobuildwp

⭐ 68 · PHP · GPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gobuildwp/wordpress-mcp-ai-gobuildwp) · [官网](https://gobuildwp.com) · 组织维护

**把 WordPress 站点变成 MCP 服务器的插件，供 AI 客户端建站运维**

GoBuildWP（前身 WPPilot）是一个自托管 WordPress 插件，将站点转换为 MCP 服务器，基于 WordPress Abilities API 与官方 MCP Adapter，通过三工具接口向 MCP 客户端暴露类型化能力。AI 客户端可据此建改页面、Elementor 布局、Gutenberg 区块、菜单、媒体与 SEO 元数据，检查 PageSpeed 与安全，读取 WooCommerce；写入受用户权限、安全配置与可撤销变更账本约束，需人工批准。插件本身不捆绑模型，模型由 MCP 客户端提供。免费版无许可密钥要求，Pro 与 Cloud 为可选付费扩展。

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

- 将 WordPress 站点转为 MCP 服务器，三工具接口暴露类型化 abilities
- 所有写入进入可撤销变更账本，支持单条/批量/整会话 undo 与人工批准
- 免费含 Elementor MCP 服务端：读取元素树并增改删移元素
- PageSpeed 检查无需 Google key；单次批量调用最多 20 个 abilities

## 适用场景

- 用 Claude Code 或 Cursor 对话式修改 Elementor/Gutenberg 页面
- 让 AI 客户端执行 SEO 审计、无障碍检查与站点健康巡检
- 多站点通过 GoBuildWP Cloud 统一接入 AI 管理
- AI 执行写操作前需人工批准并可整体撤销的团队协作场景

## 场景标签

 · 领域:网站建设/内容管理

## 证据(README 行号)

> L14: **GoBuildWP turns your WordPress site into an MCP server.** Connect Claude, ChatGPT, Claude Code, Codex, Cursor or 
> L67: GoBuildWP is a self-hosted **WordPress MCP server** built on the WordPress Abilities API and the official WordPress
> L69: It is a control layer, not an AI wrapper. **No AI model is bundled**: your MCP client brings its own model access, 

## 星数曲线

```mermaid
xychart-beta
    title "gobuildwp/wordpress-mcp-ai-gobuildwp 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-16", "2026-12-26"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 68]
```

2026-11-27 66 → 2026-12-26 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `23679839c7ad` · [字段定义](../../DATASET.md)*
