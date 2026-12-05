# ccygod/evolving-profile

⭐ 54 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/ccygod/evolving-profile) · [官网](https://ccygod.github.io/evolving-profile/) · 个人维护 · 中文 README

**本地优先的 AI Agent 记忆系统，为多个 AI 宿主提供共享本地记忆**

以 MCP 服务器形式运行的本地记忆系统，为 Claude Code、Claude Desktop、OpenAI Codex、Antigravity、Trae 等多个 AI 宿主提供共享记忆库。机制包括：主路由分层检索、5 维条件偏好提取、三层场景摘要按需展开、双时态实体图谱、分层 Recall/Research 检索、Agent 过程记忆与全路径追踪图。数据全部本地存储（PostgreSQL + pgvector），提供 Web 控制台做可视化与溯源查看。需自备 Chat/Embedding API 凭据，支持 Python/Node 双端启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 stdio MCP 适配器接入多个 AI 宿主，共享同一本地记忆库
- 双时态实体状态（valid_from/superseded_by）与三记忆平面隔离
- 分层检索：164ms 级单点 Recall 与全量覆盖 Research 两种模式
- 内置 Web 控制台与 Prompt Journey 全路径追踪图

## 适用场景

- 为多个 AI 编码助手配置统一的长期记忆
- 让 Agent 跨会话保留带条件与例外的用户偏好
- 查看每次提示词的完整注入路径与 token 开销
- 在本地保存记忆数据、不上传云端

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L19: Evolving Profile — Local-First Memory, 5D Preferences & Agent Experience Control Plane
> L71: ### 3. One Local Brain Across 6+ AI Hosts
> L103: - **Live-Reloading MCP Server**: Stdio MCP adapter fingerprints its own source and reloads in place via `exec` wit

## 星数曲线

```mermaid
xychart-beta
    title "ccygod/evolving-profile 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 48 --> 55
    line [49, 54, 54]
```

2026-11-30 49 → 2026-12-05 54（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5e6c31c9f60e` · [字段定义](../../DATASET.md)*
