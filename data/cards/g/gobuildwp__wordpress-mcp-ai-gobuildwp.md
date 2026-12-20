# gobuildwp/wordpress-mcp-ai-gobuildwp

⭐ 68 · PHP · GPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/gobuildwp/wordpress-mcp-ai-gobuildwp) · [官网](https://gobuildwp.com) · 组织维护

**把 WordPress 站点变成 MCP 服务器供 AI 客户端建站运维**

GoBuildWP 是自托管的 WordPress MCP 服务器插件，基于 WordPress Abilities API 与官方 MCP Adapter，注册 283 个类型化 abilities，AI 客户端通过三工具接口发现并执行：构建/编辑页面与 Elementor、Gutenberg 块、菜单、媒体、SEO 元数据、PageSpeed 与安全检查、WooCommerce 读取、批量调用（单次最多 20 项）与逐条可撤销的变更账本。插件本体不含 AI 模型，模型由 MCP 客户端提供；安全配置、审批流程与权限网关在用户服务器上执行。免费插件无需许可/密钥/账号；Pro 为付费扩展，Cloud 为可选托管多站点链接。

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

- 283 个类型化 WordPress abilities 经三工具 MCP 接口暴露
- 每次写入记录变更账本，支持逐条/批量/整会话撤销
- 安全层：用户权限、safety profile、审批卡片、内容丢失与过期读取守卫
- 内置 Chat 抽屉，支持 Ollama、LM Studio、DeepSeek、Kimi、Z.ai 等提供商

## 适用场景

- 用 Claude Code 等客户端对话式修改 Elementor/Gutenberg 页面
- 让 AI 代理执行 SEO、PageSpeed、安全加固与站点体检
- 批量管理多站点的备份、维护模式与重定向

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: **GoBuildWP turns your WordPress site into an MCP server.** Connect Claude, ChatGPT, Claude Code, Codex, Cursor or 
> L81: It is a control layer, not an AI wrapper. **No AI model is bundled**: your MCP client brings its own model access, 

## 星数曲线

```mermaid
xychart-beta
    title "gobuildwp/wordpress-mcp-ai-gobuildwp 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-10", "2026-12-16", "2026-12-20"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-21 65 → 2026-12-20 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b7f08459fc16` · [字段定义](../../DATASET.md)*
