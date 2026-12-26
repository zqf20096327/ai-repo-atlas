# Rahulk644/Appflowy-MCP-Server

⭐ 10 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/Rahulk644/Appflowy-MCP-Server) · 个人维护

**给 AI agent 提供 AppFlowy 工作区读写工具的 MCP 服务器**

连接 Claude、Cursor、Codex 等 MCP 客户端到 AppFlowy 工作区的开源 MCP 服务器：通过 AppFlowy 的 REST 与协作 API 让 agent 搜索页面、编辑 Markdown 文档、批量写入类型化数据库行、管理 Board 卡片、导入导出文档树。默认 compact 模式暴露 11 个异步工作流工具，另有 legacy（36 工具）与只读模式；支持 stdio 本地进程或带共享密钥/Google OAuth 的 Streamable HTTP 部署，提供 doctor 自检命令。社区项目，非 AppFlowy 官方；PyPI 发布暂缓，经 uvx/Docker/GitHub Releases 分发。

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

- compact 模式 11 个异步工具，类型化输入与有界响应
- 三种工具档位：compact / legacy(36 工具) / 只读
- 支持 stdio 与 Streamable HTTP，共享密钥或 Google OAuth 认证
- workspace 允许列表与 APPFLOWY_READ_ONLY 写保护

## 适用场景

- 让 Claude Desktop 直接搜索并更新 AppFlowy 数据库行
- 用 agent 把会议清单追加到项目文档或回复卡片评论
- 批量导出项目子树为 Markdown 文件
- 自托管 AppFlowy 时通过本地 bot 账户做自动化编辑

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: An open-source **AppFlowy MCP server** (Model Context Protocol) for connecting
> L15: compact profile exposes **11 async workflow tools** with typed inputs, bounded
> L203: operations. This community server uses AppFlowy's REST and collaboration APIs to

## 星数曲线

```mermaid
xychart-beta
    title "Rahulk644/Appflowy-MCP-Server 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `4d317b7dac40` · [字段定义](../../DATASET.md)*
