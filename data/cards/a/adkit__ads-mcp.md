# adkit/ads-mcp

⭐ 24 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/adkit/ads-mcp) · [官网](https://adkit.so) · 组织维护

**让 AI agent 通过 MCP 管理 Google/Meta 等 9 个平台广告投放**

一个 Model Context Protocol 服务器，托管于 mcp.adkit.so，让 MCP 兼容的 AI 客户端（Claude、Claude Code、ChatGPT、Cursor、Codex 等）直接创建、编辑、发布广告活动，分析带日期/版位/人群维度的投放数据，检索 Meta/Google/LinkedIn 广告库研究竞品，并从 brief 生成广告图片与文案。采用 draft-first 工作流：所有改动先以草稿存在，需用户明确批准才发布；支持多账户工作区。提供 Claude Code 插件安装方式与各客户端手动接入配置，另含本地 docs-server（npm start 或 Docker 运行）用于解答使用问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 MCP 工具：项目管理、投放管理、绩效分析、竞品广告库检索、素材生成等
- draft-first 工作流，发布需用户明确批准
- 覆盖 Google/Meta/TikTok/LinkedIn/Microsoft/Reddit/X 广告，Pinterest 处于 beta
- 多客户端接入：Claude Code 插件、自定义 connector、mcp.json/config.toml 配置

## 适用场景

- 在对话中直接创建并管理多个广告平台的投放活动
- 让 AI 分析投放数据并诊断转化问题
- 检索广告库研究竞品素材与落地页策略

## 场景标签

 · 领域:营销/广告投放工具

## 证据(README 行号)

> L11: **Ads MCP** is a Model Context Protocol (MCP) server for managing ad campaigns across **Google Ads, Meta Ads, TikTo
> L134: The plugin connects to the AdKit MCP server, which manages your ad accounts across platforms. It follows a **draft

## 星数曲线

```mermaid
xychart-beta
    title "adkit/ads-mcp 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-22"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 24]
```

2026-11-23 20 → 2026-12-22 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8491f78857e5` · [字段定义](../../DATASET.md)*
