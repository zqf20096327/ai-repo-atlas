# ccygod/evolving-profile

⭐ 25 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ccygod/evolving-profile) · [官网](https://ccygod.github.io/evolving-profile/) · 个人维护 · 中文 README

**本地优先的 AI agent 记忆系统：为多个 agent 提供共享本地记忆库**

运行在本地的记忆系统，为 Claude Code、Codex 等多个 AI 宿主提供共享记忆库：包含 Master Router、5 维条件偏好、三层场景摘要、实体图、分层召回（Recall/Research）、agent 过程记忆与追踪图等 7 个组件组合。数据存储于本地 PostgreSQL + pgvector，README 声明不向云端上传数据。提供 MCP 服务器、本地模型路由网关、Web 控制台与基准测试脚本。要求 Python 3.11+、Node.js 20.9+、PostgreSQL 与自有 API 凭据。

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

- 7 个组件组合覆盖偏好、摘要、实体图与召回
- 支持多个 AI 宿主共享同一本地记忆库（MCP 协议）
- 内置可复现基准脚本（PersonaMem-32K、LongMemEval-S、存储基准）
- Web 控制台可视化召回路径与记忆星座图

## 适用场景

- 为多个 AI 编码助手提供统一的本地长期记忆
- 管理跨会话的条件化偏好与项目实体状态
- 审计 agent 每次召回命中的记忆来源与 token 开销

## 场景标签

`Agent 记忆` `知识图谱` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L19: Evolving Profile — Local-First Memory, 5D Preferences & Agent Experience Control Plane
> L71: ### 3. One Local Brain Across 6+ AI Hosts
> L103: - **Live-Reloading MCP Server**: Stdio MCP adapter fingerprints its own source and reloads in place via `exec` wit

## 星数曲线

```mermaid
xychart-beta
    title "ccygod/evolving-profile 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-16", "2026-12-19"]
    y-axis "stars" 22 --> 58
    line [49, 54, 55, 25, 25]
```

2026-11-30 49 → 2026-12-19 25（-24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `bd207eed21bd` · [字段定义](../../DATASET.md)*
