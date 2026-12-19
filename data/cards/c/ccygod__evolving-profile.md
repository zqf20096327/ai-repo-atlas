# ccygod/evolving-profile

⭐ 25 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ccygod/evolving-profile) · [官网](https://ccygod.github.io/evolving-profile/) · 个人维护 · 中文 README

**给 AI Agent 提供本地化长期记忆的 MCP 记忆系统**

本地优先的 Agent 记忆系统，通过 MCP 供 Claude Code、Codex、Trae 等多个 AI 宿主共用同一份本地记忆库。包含 7 个功能模块：路由、五维条件偏好、三层情景摘要、实体图谱（双时态事实）、分层检索、Agent 过程记忆与全路径追踪图。运行依赖 Python 3.11+、Node.js、PostgreSQL + pgvector，数据不上传云端，另提供 Web 控制台查看记忆与调用路径。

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

- 单一本地记忆库可被 Claude Code、Codex、Doubao 等多宿主同时读写
- 双时态实体状态（valid_from/superseded_by）处理可变事实
- 内置 storage_bench 基准脚本与 PersonaMem/LongMemEval 基准数据
- Web 控制台提供 Prompt Journey 调用路径可视化

## 适用场景

- 让多个 AI 编码助手共享同一份用户偏好与项目记忆
- 记录 Agent 调试经验避免重复踩坑
- 本地化保存 Agent 交互历史而不上传云端

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L13: *Put your agents into a real high-pressure workflow and flat summaries / vector RAG / endless `MEMORY.md` files hit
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d93bf132da8c` · [字段定义](../../DATASET.md)*
