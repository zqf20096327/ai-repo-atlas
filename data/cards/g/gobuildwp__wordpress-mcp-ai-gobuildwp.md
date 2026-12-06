# gobuildwp/wordpress-mcp-ai-gobuildwp

⭐ 66 · PHP · GPL-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/gobuildwp/wordpress-mcp-ai-gobuildwp) · [官网](https://gobuildwp.com) · 组织维护

**把 WordPress 站点变成 MCP 服务器的插件，供 AI 客户端建站改站**

GoBuildWP（前身为 WPPilot）是一个自托管的 WordPress 插件，将站点转为 MCP 服务器，基于 WordPress Abilities API 与官方 MCP Adapter，通过三工具接口暴露 271 个类型化 abilities。AI 客户端可据此构建编辑页面、Elementor 布局、Gutenberg 块、菜单、媒体与 SEO 元数据，检查 PageSpeed 与安全，读取 WooCommerce；所有写入受权限、安全配置、确认门槛与可撤销变更台账约束，并有被拒调用日志。插件本体不捆绑 AI 模型，模型由 MCP 客户端提供；可选 GoBuildWP Cloud 托管连接支持多站点。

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

- 自托管 WordPress MCP 服务器，免费版含 Elementor MCP 服务能力
- 271 个注册 abilities，支持单次批量调用最多 20 项
- 每次写入记录变更台账，可逐条/批量/整会话撤销，含被拒调用日志
- 破坏性调用要求人工确认，policy 在用户自己的服务器执行

## 适用场景

- 让 Claude/ChatGPT/Cursor 等 MCP 客户端直接构建和编辑 WordPress 页面
- 对站点执行 SEO 审计、无障碍审计与 PageSpeed 检查并按批修复
- 多站点场景通过 GoBuildWP Cloud 集中连接管理

## 场景标签

 · 领域:网站开发/内容管理

## 证据(README 行号)

> L14: **GoBuildWP turns your WordPress site into an MCP server.** Connect Claude, ChatGPT, Claude Code, Codex, Cursor or 
> L58: GoBuildWP is a self-hosted **WordPress MCP server** built on the WordPress Abilities API and the official WordPress

## 星数曲线

```mermaid
xychart-beta
    title "gobuildwp/wordpress-mcp-ai-gobuildwp 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-22", "2026-12-06"]
    y-axis "stars" 61 --> 67
    line [62, 63, 64, 65, 66, 66]
```

2026-11-06 62 → 2026-12-06 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `1e6924c56e11` · [字段定义](../../DATASET.md)*
