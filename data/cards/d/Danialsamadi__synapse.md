# Danialsamadi/synapse

⭐ 67 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Danialsamadi/synapse) · 个人维护

**为 AI agent 提供本地 SQLite 双时态长期记忆的 MCP 服务+CLI**

以 MCP stdio 服务器与 CLI 形式发布的本地记忆存储层：从 episodic 对话中抽取语义事实与程序性偏好，按实体键锚定单值事实并通过 validFrom/validUntil 双时态窗口支持 asOf 历史回溯；检索默认非 LLM，采用 FTS5 BM25 + 向量 + 重要性/新鲜度等混合打分与 2-hop 扩散激活，结果附带信任限定词并接受 agent 反馈；提供 memory_write/retrieve/digest/feedback 四个 MCP 工具、密钥拒存与导入导出控制。需 Node/pnpm 环境运行，Claude Code 等宿主接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态 validFrom/validUntil 窗口与 asOf 时间点回溯
- 混合打分检索：FTS5 BM25 + 向量 + 扩散激活，默认路径非 LLM
- MCP 四工具（写入/检索/摘要/反馈），兼容任何 stdio MCP 客户端
- 写入路径密钥检测，拒绝存储凭证

## 适用场景

- 给 Claude Code/Cursor 等 agent 加跨会话长期记忆
- 本地离线环境管理 agent 记忆而不依赖云端
- 需要查询"某历史时间点事实状态"的记忆审计

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Synapse is a **local-first personal memory operating system** that gives AI agents durable, typed long-term memory.
> L122: Synapse exposes `memory_write`, `memory_retrieve`, `memory_digest`, and `memory_feedback` over MCP. Any MCP-capabl

## 星数曲线

```mermaid
xychart-beta
    title "Danialsamadi/synapse 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 65 --> 68
    line [66, 67, 67]
```

2026-12-24 66 → 2027-01-02 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `73cceb50a442` · [字段定义](../../DATASET.md)*
