# februality/cowboy-mcp

⭐ 27 · PHP · GPL-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/februality/cowboy-mcp) · [官网](https://cowboymcp.com) · 个人维护

**把 WordPress 站点变成 MCP 服务器的免费插件，供 AI 客户端管理站点**

一个 GPL 授权的 WordPress 插件，将任意 WordPress 站点转为基于 Streamable HTTP 的 Model Context Protocol 服务器，提供 216 个内置工具及经 WordPress Abilities API 注册的插件能力，覆盖内容、Gutenberg、WooCommerce、SEO、表单等领域。安全机制包括逐变更撤销日志、数据库检查点、审计日志、safe mode、dry run、只读/草稿权限范围。MCP 端点直接运行在站点内部，无托管中继；通过 WordPress.org 目录或后台插件页安装，要求 WordPress 6.2+ 与 PHP 8.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 216 个内置工具，覆盖内容、WooCommerce、Wordfence、ACF/Elementor、SEO、表单等区域
- 逐变更撤销日志、数据库检查点与审计日志
- 各 AI 客户端浏览器一键登录，支持 API key 备用路径
- 零依赖：仅用 WordPress 原生 API，无 Composer/npm 构建步骤

## 适用场景

- 让 Claude/ChatGPT 等 AI 客户端用自然语言管理我的 WordPress 站点
- 在 AI 执行站点变更后需要可撤销和可审计的操作记录
- 用 AI 管理 WooCommerce 订单、SEO 元数据和页面构建器内容

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Cowboy MCP is a free, open-source WordPress plugin that turns any WordPress site into a Model Context Protocol (MCP)
> L18: - **Nothing in the middle.** The MCP endpoint runs inside your WordPress install. No hosted relay, no account, no t
> L22: - **Context-efficient.** `tools/list` returns two gateway tools (`cowboy_discover`, `cowboy_run`); the agent discov

## 星数曲线

```mermaid
xychart-beta
    title "februality/cowboy-mcp 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 20 --> 28
    line [21, 22, 23, 24, 25, 26, 27, 27]
```

2026-12-02 21 → 2026-12-31 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e3f1c461543a` · [字段定义](../../DATASET.md)*
