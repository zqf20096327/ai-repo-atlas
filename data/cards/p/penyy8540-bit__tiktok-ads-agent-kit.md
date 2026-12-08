# penyy8540-bit/tiktok-ads-agent-kit

⭐ 3 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/penyy8540-bit/tiktok-ads-agent-kit) · 个人维护 · 中文 README

**给 AI 接入 TikTok 广告数据的工具包：报表、盯盘、导出**

通过 OAuth（DCR + PKCE）连接 TikTok 官方 Ads MCP，提供广告组/素材/SKU 报表查询、本地网页盯盘面板（模块化卡片、日期对比、小时曲线）与 Excel 导出。以三种方式接入：DeepSeek Harness 插件、CLI（输出 JSON 供模型解析）、stdio MCP Server（供 Claude Desktop/Cursor 等客户端调用）。零第三方运行时依赖，需 Node.js ≥ 22；导出功能需 Python + openpyxl。令牌仅存本地并设 0600 权限，面板只绑定 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OAuth(PKCE) 直连 TikTok 官方 Ads MCP，暴露约 40（layer）或 400（flat）个工具
- 三种接入方式：DSH 插件、CLI（JSON 输出）、stdio MCP Server
- 本地面板支持盯盘模块、日期/累计对比、广告组→SKU→素材下钻
- 按日期区间导出 xlsx（商品明细/素材明细/SKU 销量/说明四个 sheet）

## 适用场景

- 让 AI 助手直接查询我的 TikTok 广告投放报表
- 本地面板实时盯盘广告组和素材数据
- 按日期区间批量导出广告明细到 Excel 做分析
- 把卖家中心的商品表导入后看 SKU 级消耗和 ROI

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: > 一套给 **AI** 用的 TikTok 广告数据工具：OAuth 授权 → 官方 Ads MCP 直连 → 广告组/素材/SKU 报表 → 实时盯盘面板 → Excel 导出。
> L80: ### 方式 3：MCP Server（Claude Desktop / Cursor / 任意 MCP 客户端）
> L183:   core.js       与框架无关的核心（OAuth / MCP 会话 / callTool）——插件、CLI、MCP server、独立面板共用同一套

## 星数曲线

```mermaid
xychart-beta
    title "penyy8540-bit/tiktok-ads-agent-kit 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b7055a1c9bf4` · [字段定义](../../DATASET.md)*
