# pc-style/x-md

⭐ 205 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/pc-style/x-md) · [官网](https://mdfromx.com) · 个人维护

**把公开 X 内容转为 Markdown/JSON 供 agent 读取的 API 服务**

一个将公开 X 的帖子、对话、主页、搜索结果与关注图谱转换为紧凑 Markdown 或结构化 JSON 的服务，托管于 mdfromx.com，默认路径无需 X API key。面向程序化读取场景提供内容协商、/llms.txt、OpenAPI 3.1、MCP server（Streamable HTTP）、browse-x agent skill 等机器接口；带会话上下文抽取、视频直链、批量历史导入与 RFC 9457 错误、RateLimit 标头。限制：仅公开数据，不支持私密账号与公开列表，自托管目标 Bun 1.4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 公开 X 帖子/主页/搜索转紧凑 Markdown，无需 X API key 的默认路径
- 面向 agent 的机器接口：内容协商、/llms.txt、OpenAPI 3.1、MCP server、ARD 目录
- 批量历史导入：任意时间点游标并行抓取，示例实测 1379 帖 7.8 秒
- 结构化限流标头（RateLimit-Policy/RateLimit）与 RFC 9457 问题文档错误

## 适用场景

- 让 agent 读取并总结某条 X 帖子的完整会话上下文
- 以 Markdown/NDJSON 批量导入某账号的发帖历史
- 通过 MCP 把 X 读取能力接入支持工具调用的 agent
- 在 Discord/Telegram/Slack 中预览 X 链接的嵌入内容

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: Turn public X posts, conversations, profiles, search results, and social graphs into compact Markdown for agents. Th
> L49: |`/mcp`|mdfromx.com/mcp|MCP server over Streamable HTTP, exposing the same reads as tools|
> L50: |Agent skill|`bunx skills add pc-style/x-md -g -y --skill browse-x`|The `browse-x` skill for coding agents|

## 星数曲线

```mermaid
xychart-beta
    title "pc-style/x-md 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-17"]
    y-axis "stars" 198 --> 207
    line [199, 202, 203, 204, 205, 206, 205, 205]
```

2026-11-18 199 → 2026-12-17 205（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a96e8b5e2fa9` · [字段定义](../../DATASET.md)*
