# Ranork/remnus-app

⭐ 77 · TypeScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/Ranork/remnus-app) · [官网](https://remnus.com) · 个人维护

**MCP 原生的开源协作工作区：页面/数据库/看板供人与 AI 代理共编**

围绕 Model Context Protocol 构建的协作工作区，提供 Markdown 页面、可自定义数据库（表格/看板/日历视图）、仪表盘与多成员角色权限。内置 MCP 服务器（28 工具 + 7 资源 + 7 提示），通过 OAuth 2.1 (PKCE) 连接编辑器，或用作用域 bearer token 供无头/CI 代理接入；prepare_context 工具按 BM25 排序生成 token 预算内的 Context Pack v2。Next.js + SQLite 实现，支持 Docker Compose、Vercel/Railway 部署及 Tauri 桌面端。AGPL-3.0 许可，SaaS 分叉需开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器：28 工具 + 7 资源 + 7 提示，无状态 Streamable HTTP
- OAuth 2.1 + PKCE 一键连接编辑器，或 scoped token 供 headless/CI 代理使用
- prepare_context 生成 BM25 排序、token 预算的 Context Pack v2，支持 Smart/Strict 策略
- OKF v0.2 导入导出作为可移植知识元数据交换层

## 适用场景

- 让 Claude Code/Cursor 等代理读写项目页面、看板与数据库
- 为 CI/CD 与编码代理提供带审计日志的工作区接入
- 团队协作管理带新鲜度与评审信号的文档知识库

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: **Open-source MCP-native workspace for humans and AI agents.**
> L17: Remnus is the Human-Agent Collaborative Workspace, built around the Model Context Protocol (MCP). Every page, datab
> L31: - **Pages** — Markdown editor with slash commands, nested sub-pages, and icons

## 星数曲线

```mermaid
xychart-beta
    title "Ranork/remnus-app 星数(近 5 点)"
    x-axis ["2026-11-15", "2026-11-28", "2026-12-09", "2026-12-12", "2026-12-14"]
    y-axis "stars" 74 --> 79
    line [75, 76, 78, 77, 77]
```

2026-11-15 75 → 2026-12-14 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `139f8fc85dc8` · [字段定义](../../DATASET.md)*
