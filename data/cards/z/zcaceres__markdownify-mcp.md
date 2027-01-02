# zcaceres/markdownify-mcp

⭐ 3,018 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zcaceres/markdownify-mcp) · 个人维护

**MCP 服务器：把文件/网页/Git 仓库转换为 Markdown**

基于 MCP TypeScript SDK 构建的无状态 MCP 服务器，附带独立本地 CLI，将本地文件（PDF/DOCX/XLSX/PPTX/图片/音频）、公开网页（含 YouTube 字幕、Bing 搜索结果）以及公开 Git 仓库转换为 Markdown，并支持读取已有 Markdown 文件。默认提供 4 工具 compact 工具集，可切换 11 工具 classic 模式；支持 stdio 与 Streamable HTTP 两种传输方式，提供 SSRF 校验、路径白名单与 Docker 部署方案。面向使用 MCP 客户端（如 Claude Desktop、Cursor 等）的用户。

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

- 转换本地文档/图片/音频、网页、YouTube 字幕与 Git 仓库为 Markdown
- 支持 stdio 与 Streamable HTTP 两种传输及 Docker 部署
- compact/classic 两套工具集与跨 MCP 客户端对齐（Claude/Gemini/ChatGPT）
- 内置 SSRF 校验、IP 固定与 MD_ALLOWED_PATHS 路径边界

## 适用场景

- 让 MCP 客户端读取 PDF/Office 文档内容为 Markdown
- 为 LLM 上下文准备网页与代码仓库的 Markdown 版本
- 自托管 HTTP 服务批量转换文档

## 场景标签

`文档解析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: Markdownify is a stateless Model Context Protocol (MCP) server (`mcp-markdownify-server`, built on MCP TypeScript SD
> L26: - **Cross-provider MCP alignment** (Anthropic Claude, Google Gemini, OpenAI ChatGPT / Agents SDK):
> L83: Compatible with Claude Desktop, Claude Code, Gemini CLI, Codex CLI, Cursor, and MCP Inspector:

## 星数曲线

```mermaid
xychart-beta
    title "zcaceres/markdownify-mcp 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3006 --> 3019
    line [3007, 3008, 3009, 3010, 3012, 3013, 3012, 3011, 3014, 3015, 3014, 3015, 3016, 3017, 3018, 3018]
```

2026-12-04 3,007 → 2027-01-02 3,018（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c876bb5e0183` · [字段定义](../../DATASET.md)*
