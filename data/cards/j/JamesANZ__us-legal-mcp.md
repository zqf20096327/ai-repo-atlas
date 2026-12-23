# JamesANZ/us-legal-mcp

⭐ 40 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/JamesANZ/us-legal-mcp) · [官网](https://glama.ai/mcp/servers/@JamesANZ/us-legal-mcp) · 个人维护

**为 AI 编程环境提供美国法律法规检索的 MCP 服务器**

基于 Node.js/TypeScript 的 MCP 服务器，向 Cursor、Claude Desktop 等 AI 环境暴露检索工具：搜索国会法案、Federal Register 法规、CourtListener 判决，读取现行 US Code 与 eCFR（经 Pandex，需其 API key），并聚合 OCC/SEC/CFTC 等监管机构新闻与数字资产法案参考。多数数据源无需 API key 即可运行；可选 Jev/TypeSafe key 对搜索命中做相关性过滤。法律文本覆盖仅限当前版本，不含历史版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 20 个 MCP 工具：法案/法规/判决检索与条文读取
- 多源同时搜索（search-all-legal）与数字资产监管专项搜索
- 可选 Jev 相关性过滤，不可用时回退关键词排序
- 多数数据源无需 API key，USC/eCFR 五个工具需 Pandex key

## 适用场景

- 在 Cursor 或 Claude Desktop 中检索与项目相关的美国法案
- 法律研究者快速查阅判决与法规文本
- 开发者应用内接入权威法律数据源

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: An MCP (Model Context Protocol) server that brings authoritative US legal information into AI coding environments li
> L243: **Built with:** Node.js, TypeScript, MCP SDK

## 星数曲线

```mermaid
xychart-beta
    title "JamesANZ/us-legal-mcp 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-18", "2026-12-23"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-24 39 → 2026-12-23 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9fb6995ecd2a` · [字段定义](../../DATASET.md)*
