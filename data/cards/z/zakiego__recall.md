# zakiego/recall

⭐ 5 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zakiego/recall) · [官网](https://recall.zakiego.com) · 个人维护

**自托管 AI agent 记忆引擎：事实提取、版本管理与检索**

以 Go + SQLite 实现的自托管记忆引擎：接收聊天、笔记、URL 或文件，通过 LLM 抽取短事实，新内容与旧事实冲突时写入新版本并关闭旧版本、保留历史，无法判定时标记供人工复核。检索用 SQLite FTS5 与 sqlite-vec 混合（倒数排名融合），搜索路径不调用 LLM；嵌入用本地 ONNX Runtime 运行 multilingual-e5-small。对外提供 REST API、MCP 服务器（支持 OAuth 2.1）与 Web dashboard。需 Docker 与 OpenAI 兼容 LLM 端点；README 声明项目处于实验早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 事实版本化：冲突时写新版本并关闭旧版，历史保留，存疑标记复核
- 本地混合搜索（FTS5 + sqlite-vec，RRF 融合），搜索路径无 LLM 调用
- MCP 服务器支持 API key 或 OAuth 2.1，可作 claude.ai 自定义连接器
- 多用户工作区（owner/admin/member 角色），密码或 passkey 登录

## 适用场景

- 让 Claude Code、claude.ai 和自己的应用共享同一份个人记忆
- 为 agent 提供带引用的事实问答（POST /v1/ask）
- 在自有硬件上运行记忆服务而非依赖第三方托管
- 从 Gmail 等来源导入内容并自动抽取事实

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: A self-hosted memory engine for AI agents. You send it chats, notes, URLs or files. It pulls out short facts, keeps 
> L28: How Recall fits together: agents, apps and the dashboard call one Go binary over REST, MCP and /app; its HTTP API a
> L19: - MCP server. Streamable HTTP at `/mcp` with an API key, or OAuth 2.1 (PKCE, dynamic client registration) so it wor

## 星数曲线

```mermaid
xychart-beta
    title "zakiego/recall 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-14 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `3953f51682c6` · [字段定义](../../DATASET.md)*
