# gobuildwp/wordpress-mcp-ai-gobuildwp

⭐ 68 · PHP · GPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/gobuildwp/wordpress-mcp-ai-gobuildwp) · [官网](https://gobuildwp.com) · 组织维护

**把 WordPress 变成 MCP 服务器的插件，供 AI 客户端构建和编辑站点**

自托管的 WordPress MCP 服务器插件，基于 WordPress Abilities API 与官方 MCP Adapter，将 283 个类型化 abilities 通过三工具接口暴露给 Claude、ChatGPT、Cursor、Codex 等 MCP 客户端，用于构建编辑页面、Elementor 布局、Gutenberg 块、菜单、媒体、SEO 元数据，检查 PageSpeed 与安全，读取 WooCommerce。内置人工审批、可撤销变更账本、审计日志与安全配置文件。本体不捆绑 AI 模型，模型接入由客户端提供。免费版为完整 MCP 服务器，Pro 增加写入类能力，Cloud 为可选多站点托管链路。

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

- 283 个类型化 WordPress abilities，最多 20 个一批调用
- 每次写入可撤销（单条/批量/整个会话），带人工审批与哈希链变更账本
- 免费即含 Elementor MCP 服务器与无 Google key 的 PageSpeed 检查
- 内置 Chat 支持多提供商（Ollama/LM Studio/DeepSeek/Kimi/Z.ai 等）

## 适用场景

- 用 Claude Code 或 Cursor 直接对话式改 WordPress 页面
- 批量做 SEO 审计、无障碍检查与站点健康巡检
- 给 AI 代理设只读/SEO/设计等工具预设并留存审计日志
- 通过 GoBuildWP Cloud 集中管理多个站点

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **GoBuildWP turns your WordPress site into an MCP server.** Connect Claude, ChatGPT, Claude Code, Codex, Cursor or 
> L79: GoBuildWP is a self-hosted **WordPress MCP server** built on the WordPress Abilities API and the official WordPress
> L81: It is a control layer, not an AI wrapper. **No AI model is bundled**: your MCP client brings its own model access, 

## 星数曲线

```mermaid
xychart-beta
    title "gobuildwp/wordpress-mcp-ai-gobuildwp 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-18 65 → 2026-12-17 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a1fb941a7c60` · [字段定义](../../DATASET.md)*
