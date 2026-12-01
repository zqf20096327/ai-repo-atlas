# vbcherepanov/total-agent-memory

⭐ 78 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/vbcherepanov/total-agent-memory) · [官网](https://totalmemory.dev) · 个人维护 · 中文 README

**为 AI 编程 agent 提供本地持久记忆的 MCP 服务器**

TAM 是面向 AI 编程 agent 的开源记忆服务器：在本地 SQLite 上存储决策、方案、事实、错误与会话摘要，通过 MCP 提供给 Claude Code、Codex CLI、Cursor 等任意 MCP 客户端使用，无需改代码。检索融合 BM25、本地嵌入、模糊匹配与知识图谱，经本地交叉编码器重排；默认配置写入和检索均不调用 LLM，可离线复现。事实可带有效期并可被新值取代。面向日常使用编程 agent 的开发者和需要本地可检视记忆基线的研究者，也可作为带角色与审计的团队服务器运行。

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

- 74 个 MCP 工具，本地检索融合 BM25/嵌入/知识图谱并交叉编码器重排
- 默认路径不调用 LLM，检索可离线测量与复现
- 事实带有效期（kg_add_fact/kg_at），新值可取代旧值
- 多种安装渠道：PyPI、Docker、npx 连接器、Claude Code 插件

## 适用场景

- 让编程 agent 跨会话记住技术决策与项目约定
- 新会话直接查询此前的方案与错误修复记录
- 团队共享记忆：个人/部门/公司分区与审计
- 本地可复现的记忆基线用于研究评测

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L16: total-agent-memory (TAM) is an open-source memory server for AI coding agents.
> L20: through the Model Context Protocol (MCP), so
> L21: any MCP client can use it without code changes.

## 星数曲线

```mermaid
xychart-beta
    title "vbcherepanov/total-agent-memory 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-23", "2026-11-27", "2026-12-01"]
    y-axis "stars" 72 --> 79
    line [73, 74, 73, 75, 76, 77, 76, 77, 78, 78]
```

2026-10-29 73 → 2026-12-01 78（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5837d8792bf2` · [字段定义](../../DATASET.md)*
