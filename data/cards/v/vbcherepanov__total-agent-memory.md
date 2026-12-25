# vbcherepanov/total-agent-memory

⭐ 81 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vbcherepanov/total-agent-memory) · [官网](https://totalmemory.dev) · 个人维护

**为 AI 编程代理提供本地持久记忆的 MCP 记忆服务器**

面向 Claude Code、Codex CLI、Cursor 等 MCP 客户端的本地记忆服务器：将决策、方案、事实、错误与会话摘要存于本机 SQLite，每次会话可召回历史上下文。检索融合 BM25、本地嵌入、模糊匹配与知识图谱，经本地 cross-encoder 重排；默认档案在写入和搜索时不调用 LLM，结果可离线复现。事实支持有效期区间与新旧值替代。提供 74 个 MCP 工具，可作团队服务器运行，带角色与审计记录。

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

- SQLite 单目录存储，BM25+本地嵌入+知识图谱+RRF 融合召回
- 默认写入与检索不调用 LLM，检索结果可离线复现
- tam setup 向导自动检测并注册 8 类 MCP 客户端
- 支持团队服务器模式：多级区域、角色、作者与审计记录

## 适用场景

- 让编程代理跨会话记住项目决策与技术约定
- 研究者本地运行、检查与修改的记忆基线
- 团队共享部门级记忆并保留作者与审计轨迹

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: total-agent-memory (TAM) is an open-source memory server for AI coding agents.
> L21: through the Model Context Protocol (MCP), so
> L22: any MCP client can use it without code changes.

## 星数曲线

```mermaid
xychart-beta
    title "vbcherepanov/total-agent-memory 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-25"]
    y-axis "stars" 76 --> 82
    line [77, 78, 79, 78, 79, 80, 81, 81]
```

2026-11-26 77 → 2026-12-25 81（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `efd2d2ebf55b` · [字段定义](../../DATASET.md)*
