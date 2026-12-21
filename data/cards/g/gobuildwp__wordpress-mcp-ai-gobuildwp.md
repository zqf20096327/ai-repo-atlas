# gobuildwp/wordpress-mcp-ai-gobuildwp

⭐ 68 · PHP · GPL-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/gobuildwp/wordpress-mcp-ai-gobuildwp) · [官网](https://gobuildwp.com) · 组织维护

**把 WordPress 站点变成 MCP 服务器，供 AI 客户端构建和编辑站点**

GoBuildWP（前身为 WPPilot）是一个自托管的 WordPress 插件，将站点转换为 MCP 服务器，基于 WordPress Abilities API 注册了 283 个类型化 abilities。连接 Claude、ChatGPT、Cursor 等 MCP 客户端后，AI agent 可构建编辑页面、Elementor 布局、Gutenberg 块、菜单、媒体与 SEO 元数据，检查 PageSpeed 与安全状况，读取 WooCommerce。所有写入受用户权限、安全配置和可撤销变更账本约束，需人工审批。插件本身不捆绑 AI 模型；Pro 版增加 WooCommerce 写入、备份、安全更新等，另有可选的 Cloud 多站点托管。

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

- 自托管 WordPress MCP 服务器，注册 283 个类型化 abilities，通过三工具接口暴露
- 不捆绑 AI 模型，策略由用户服务器强制执行，每次写入可撤销并有变更账本
- wp-admin 内置 Chat 抽屉，支持 Ollama、LM Studio、DeepSeek 等多种模型接入
- 免费版含完整 WordPress MCP 与 Elementor MCP 服务器功能

## 适用场景

- 用 Claude Code 或 Cursor 等客户端通过对话构建和编辑 WordPress 页面
- 对站点执行 SEO、无障碍审计、PageSpeed 与安全检查
- 批量管理多个 WordPress 站点的维护、重定向与备份流程

## 场景标签

`编码 Agent` `网络安全` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L79: GoBuildWP is a self-hosted **WordPress MCP server** built on the WordPress Abilities API and the official WordPress
> L81: It is a control layer, not an AI wrapper. **No AI model is bundled**: your MCP client brings its own model access, 
> L14: **GoBuildWP turns your WordPress site into an MCP server.** Connect Claude, ChatGPT, Claude Code, Codex, Cursor or 

## 星数曲线

```mermaid
xychart-beta
    title "gobuildwp/wordpress-mcp-ai-gobuildwp 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-16", "2026-12-21"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 68]
```

2026-11-22 66 → 2026-12-21 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7de27d682704` · [字段定义](../../DATASET.md)*
