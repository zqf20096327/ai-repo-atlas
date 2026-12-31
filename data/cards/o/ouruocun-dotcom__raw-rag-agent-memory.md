# ouruocun-dotcom/raw-rag-agent-memory

⭐ 13 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ouruocun-dotcom/raw-rag-agent-memory) · 个人维护

**本地离线的 Agent 长期记忆技能与 MCP 服务器**

面向桌面 AI 编码代理（主要面向 Antigravity，可适配 Claude Code 与 Codex）的 Agent Skill + 本地 MCP 记忆系统：以 SQLite FTS5 + ONNX 嵌入做混合检索，配合 Cross-Encoder 重排与残差互补选择，保存逐字原始历史并按时间顺序展开；后台增量同步本地代理对话，全程不消耗 LLM token，且可导入 Claude web 导出存档并支持从 .har 恢复缺失会话。磁盘占用约 810 MB 本地模型，MIT 许可。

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

- 100% 本地离线、零 API 成本的长期记忆（ONNX + OS 调度器）
- 13 个 MCP 工具：Raw-RAG 检索、会话续接、导出/工件读取、记忆笔记与同步诊断
- Cross-Encoder 重排 + Gram–Schmidt 残差多样性（<1 ms）
- Claude web 导出（含 .har 会话恢复）自动导入存档

## 适用场景

- 给我的编码代理在所有项目间加一套本地长期记忆
- 把 Claude web 聊天导出导入为可检索的本地知识
- 在零 LLM token 消耗下自动增量同步代理对话

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: A drop-in **Agent Skill + Local MCP Memory System** for desktop AI coding agents — built primarily for **Antigravity
> L51: ## Exposed MCP Tools (13)

## 星数曲线

```mermaid
xychart-beta
    title "ouruocun-dotcom/raw-rag-agent-memory 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 14
    line [3, 11, 12, 13, 12, 13, 13]
```

2026-12-07 3 → 2026-12-31 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0fdfc3eb2c2c` · [字段定义](../../DATASET.md)*
