# m4yk3ldev/notebooklm-mcp

⭐ 25 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/m4yk3ldev/notebooklm-mcp) · [官网](https://github.com/m4yk3ldev/notebooklm-mcp#readme) · 个人维护

**把 Google NotebookLM 接入 AI 客户端的 MCP 服务器（27 个工具）**

以 TypeScript 编写的 MCP 服务器，通过 stdio 与 JSON-RPC 将 Google NotebookLM 的笔记本管理、来源摄取、Deep Research 任务和 Studio 内容生成（音频播客、简报、信息图、幻灯片、测验）暴露为 27 个可调用工具。采用 CDP 自动化流程完成 Google 账号 cookie 登录，支持会话失效后自动恢复与手动/文件导入的认证回退。通过 npx 或全局 npm 安装，README 给出 16 种 AI 客户端（Claude Desktop、Cursor、VS Code 等）的具体配置路径与示例。依赖 Node.js ≥ 20 与 Chrome/Chromium。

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

- 27 个 MCP 工具覆盖笔记本、来源、研究与 Studio 内容生成
- CDP 自动化 cookie 登录与会话自动恢复，支持手动/文件导入回退
- 覆盖 16 种 AI 客户端的逐平台配置文件路径与示例
- 支持 NOTEBOOKLM_COOKIES 等环境变量，适配 headless/CI 环境

## 适用场景

- 在 Claude Desktop、Cursor 等 AI 客户端中直接操作我的 NotebookLM 笔记本
- 让 AI 助手把网页、YouTube 字幕、Google Drive 文件摄取进笔记本
- 用 AI 工作流程序化生成播客音频、简报文档和幻灯片

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L12: > **New to MCP?** The Model Context Protocol is a standard for connecting LLMs to external data sources and tools. 
> L10: Manage notebooks, ingest diverse sources, trigger deep research, and generate studio-quality content—all via a sing
> L8: Stop jumping between browser tabs. **NotebookLM MCP** brings the full analytical power of Google NotebookLM directly

## 星数曲线

```mermaid
xychart-beta
    title "m4yk3ldev/notebooklm-mcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2027-01-02"]
    y-axis "stars" 24 --> 27
    line [26, 25, 25]
```

2026-12-04 26 → 2027-01-02 25（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d6db3e03cd0b` · [字段定义](../../DATASET.md)*
