# kagura-ai/memory-cloud

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/kagura-ai/memory-cloud) · [官网](https://www.kagura-ai.com) · 组织维护

**为 AI 助手与团队提供共享持久记忆的自托管 MCP 服务器**

自托管的 MCP + REST API 记忆服务器，为个人、团队与 AI agent 提供共享持久记忆：混合检索（语义搜索 + BM25，可选重排）、可维护的记忆版本（更新/取代/查看历史）、相关记忆图谱探索、工作区与上下文角色权限，以及 Web 管理界面。核心 MCP 工具为 remember/recall/reference，另有 bootstrap 等会话工具。部署需 Docker Compose、Python 3.11+ 并配置 embedding provider（OpenAI API 或自托管嵌入服务）。基准结果为开发者自测、未经基准维护者审核，且部分场景准确率低于全历史输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：语义搜索 + BM25 关键词匹配，可选重排
- 记忆可维护：更新、取代旧记忆、查看修订历史
- 相关记忆图谱探索，部分搜索可强化关联
- 工作区、私有/共享上下文、角色与作用域凭证

## 适用场景

- 在新会话或切换 AI 工具后恢复项目决策与上下文
- 团队通过工作区与上下文共享项目知识
- 为 agent 提供相关上下文而无需发送完整对话日志

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Shared, persistent memory for people, teams, and AI agents.
> L11:  Open source · Self-hostable · MCP + REST API
> L36: It works with **ChatGPT, Claude, Codex, Cursor, Gemini, Muse, Grok, and Microsoft 365 Copilot**. Use the published 

## 星数曲线

```mermaid
xychart-beta
    title "kagura-ai/memory-cloud 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-21", "2026-12-26", "2026-12-30"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 15, 15]
```

2026-12-01 14 → 2026-12-30 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5067676914f0` · [字段定义](../../DATASET.md)*
