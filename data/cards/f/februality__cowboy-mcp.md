# februality/cowboy-mcp

⭐ 27 · PHP · GPL-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/februality/cowboy-mcp) · [官网](https://cowboymcp.com) · 个人维护

**把 WordPress 站点变成 MCP 服务器的插件，供 AI 客户端管理站点**

一个 GPL 许可的 WordPress 插件，在站点内部运行 MCP 端点（Streamable HTTP），使 Claude、ChatGPT、Gemini 等任意 MCP 客户端通过自然语言调用 234 个内置工具及插件通过 Abilities API 注册的能力，覆盖内容、Gutenberg、WooCommerce、SEO、缓存等区域。关键机制：逐变更 undo 日志、数据库检查点、审计日志、安全模式与 dry run、按 key 的只读/草稿权限范围与速率限制。需 WordPress 6.2+ 与 PHP 8.0+，零依赖，从 WordPress.org 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 234 个内置工具，覆盖内容、WooCommerce、SEO、Wordfence、缓存等区域
- 逐变更 undo 日志、数据库检查点与常开审计日志
- 每个写工具带 dry run，安全模式/只读/草稿范围权限控制
- 工具发现网关（两个网关工具按需调用）以节省上下文

## 适用场景

- 让 AI 客户端直接管理自己的 WordPress 站点内容与设置
- 对线上站点做有回滚保障的 AI 辅助维护
- 通过 AI 批量操作 WooCommerce 商品与订单
- 为插件通过 Abilities API 注册的自定义能力接入 AI 客户端

## 场景标签

 · 领域:WordPress/内容管理

## 证据(README 行号)

> L1: # Cowboy MCP 🤠 — Free WordPress MCP Server with Undo
> L3: Cowboy MCP is a free, open-source WordPress plugin that turns any WordPress site into a Model Context Protocol (MCP)
> L18: - **Direct connection.** The MCP endpoint runs inside your WordPress install, so your AI client connects straight t

## 星数曲线

```mermaid
xychart-beta
    title "februality/cowboy-mcp 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 20 --> 28
    line [21, 22, 23, 24, 25, 26, 27, 27]
```

2026-12-04 21 → 2027-01-02 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `cfb1451b28a6` · [字段定义](../../DATASET.md)*
