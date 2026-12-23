# bilalnaseer/wsp-wordpress-mcp

⭐ 82 · PHP · GPL-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/bilalnaseer/wsp-wordpress-mcp) · [官网](https://wspmcp.com) · 组织维护

**给 WordPress 站点接 MCP 协议的免费插件，让 AI agent 经聊天管理站点**

面向 WordPress 的 MCP 插件：安装后在 wp-admin 内开启能力并选择客户端即可接入。内置 300+ 工具，覆盖文章/页面、WooCommerce 商品与订单、SEO（Yoast/Rank Math）、媒体、插件/主题、用户、菜单、站点编辑器、诊断等；每个工具默认关闭并有独立开关，写入操作受 WordPress 用户权限约束，内置审计日志与用量分析。要求 WordPress 6.9+ 与 PHP 7.4+；Claude Desktop 与 OpenClaw 经 mcp-remote 桥接需 Node.js 18+，其余客户端原生连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 300+ 工具覆盖文章、WooCommerce、SEO、媒体、插件/主题、用户与站点诊断
- 每个工具独立开关、默认关闭，操作受 WordPress 用户权限限制
- 内置审计日志与用量分析，数据存于站点自身数据库
- OAuth 连接支持 claude.ai/Desktop/移动端与 ChatGPT，其余客户端用配置生成器

## 适用场景

- 用对话让 AI 写博客草稿、补全页面 meta 描述
- 通过 AI 查询并处理本周 WooCommerce 订单
- 让 AI 管理站点菜单、插件、主题与用户
- 在 AI 操作后到审计日志复查其改动

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: WSP MCP is a **free MCP plugin for WordPress**. Install it, connect your AI app, and just ask:
> L27: > **What is MCP?** The Model Context Protocol is the standard way AI assistants connect to other apps. Once your si
> L35: **Prerequisites:** WordPress 6.9+ (tested up to 7.2; on older branches 7.0.3 or 6.9.6+ recommended), PHP 7.4+ — **t

## 星数曲线

```mermaid
xychart-beta
    title "bilalnaseer/wsp-wordpress-mcp 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 72 --> 83
    line [73, 74, 75, 77, 78, 79, 80, 81, 82, 82]
```

2026-11-24 73 → 2026-12-23 82（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6ccfe7c180e4` · [字段定义](../../DATASET.md)*
