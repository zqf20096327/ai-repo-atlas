# ykarapazar/fontes

⭐ 43 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ykarapazar/fontes) · [官网](https://ykarapazar.github.io/fontes/) · 个人维护 · 中文 README

**MCP 服务器：让 AI 应用实时检索 130 个司法辖区的判例与法规**

Fontes 是一个开源 MCP 服务器（Python, Apache 2.0），供 AI 应用实时查询法院和政府官网上的判决与立法文本，覆盖 130 个司法辖区及国际法院，每条结果附原始来源链接，并支持查询过去日期生效的法律版本（部分通过 Lexifina 记录读取）。提供九个固定研究工具加 report_bug，辖区作为参数。供律师、研究者与开发者在 Claude Desktop、Cursor、VS Code 等本地 MCP 客户端中使用。README 明示处于 Beta（v0.1）阶段，部分来源网站不稳定可能导致搜索失败或结果稀薄；不存储数据库、不提供法律意见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实时抓取法院与政府官网，覆盖 130 个司法辖区及国际法院
- 九个固定研究工具，辖区为参数，新增国家不增工具
- 支持查询过去日期的法律文本及修订历史（经 Lexifina）
- 每条结果附来源 URL 与官方标识，并提供每日来源健康检查页

## 适用场景

- 用自然语言检索特定国家最高法院在某主题上的判决
- 查询某法条在指定历史日期的版本及修订沿革
- 在 Claude Desktop 或 Cursor 等 MCP 客户端中接入法律检索工具

## 场景标签

`科研工具` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Fontes is a free, open-source MCP server. It lets your AI app **look up court decisions and
> L9: publisher). It is a standard Model Context Protocol (MCP) server, so it works in any app that
> L22: - **For developers:** one MCP server with nine fixed research tools (plus `report_bug`); the

## 星数曲线

```mermaid
xychart-beta
    title "ykarapazar/fontes 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 23 --> 44
    line [24, 30, 33, 38, 39, 40, 42, 43, 43]
```

2026-11-28 24 → 2026-12-16 43（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `681233641ffa` · [字段定义](../../DATASET.md)*
