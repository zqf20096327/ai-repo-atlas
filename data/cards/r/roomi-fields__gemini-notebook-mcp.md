# roomi-fields/gemini-notebook-mcp

⭐ 254 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/roomi-fields/gemini-notebook-mcp) · [官网](https://notebooklm.roomi-fields.com/) · 个人维护

**非官方 NotebookLM/Gemini Notebook 的 MCP 服务器与 REST API**

非官方项目，通过 NotebookLM/Gemini Notebook 的内部 batchexecute RPC 接口（Playwright 浏览器作为回退）对外提供 62 个端点的本地 HTTP REST API、MCP 服务器与 UTCP 接口，另发布 Rust 与 Ruby 客户端。能力包括带引用出处的问答（返回来源名称与引用原文摘录）、Studio 全套内容生成（音频、视频、信息图、报告、演示、数据表、闪卡、测验、思维导图）、来源与笔记本管理、聊天历史读写、多账号轮换与自动重新认证。HTTP API 默认绑定 loopback，远程访问与 Docker 需设置 NOTEBOOKLM_API_KEY。面向需要批量调用 NotebookLM 的开发者与自动化用户。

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

- 62 端点 REST API + MCP 服务器 + UTCP 接口三套接入方式
- 带引用原文摘录的问答，支持 5 种引用格式
- Studio 全套生成：音频/视频/信息图/报告/演示/数据表等 9 类
- 多账号轮换与自动重认证，支持个人与 Workspace 账号

## 适用场景

- 在 n8n/Zapier/Make 工作流中把 NotebookLM 当作一个步骤调用
- 让 Claude Code/Cursor/Codex 等 agent 通过 MCP 调用 NotebookLM
- 跨多个笔记本批量跑上千个研究问题并落盘答案与引用
- 从同一组来源批量生成播客、视频、幻灯片等并下载

## 场景标签

`RAG` `文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L1: # NotebookLM REST API + MCP server
> L3: **Automate Google Gemini Notebook — formerly, and still widely known as, NotebookLM — at scale. 62-endpoint HTTP RES
> L17: > This is not affiliated with Google. It talks to the same `batchexecute`

## 星数曲线

```mermaid
xychart-beta
    title "roomi-fields/gemini-notebook-mcp 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 240 --> 255
    line [241, 242, 243, 244, 249, 251, 252, 254, 254]
```

2026-11-21 241 → 2026-12-04 254（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a7b999f65620` · [字段定义](../../DATASET.md)*
