# vbcherepanov/total-agent-memory

⭐ 81 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/vbcherepanov/total-agent-memory) · [官网](https://totalmemory.dev) · 个人维护 · 中文 README

**为 AI 编码智能体提供本地持久记忆的 MCP 服务器**

total-agent-memory（TAM）是一个开源记忆服务器：在本地存储编码智能体的决策、解法、事实、错误与会话摘要，通过 MCP 供任意 MCP 客户端调用，无需改代码。检索融合 BM25 全文、本地嵌入、模糊匹配与知识图谱，经 RRF 融合后再由本地 cross-encoder 重排；默认档写入与检索均不调用 LLM，可离线复现。事实支持有效期与新旧替换。README 给出 LoCoMo/LongMemEval/BEAM 基准数据与复现脚本；同一包可作团队服务器运行，区分个人/部门/公司存储并带审计记录。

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

- 通过 MCP 提供 74 个工具，注册向导自动检测 Claude Code、Codex、Cursor 等 9 类客户端
- BM25+本地嵌入+模糊匹配+知识图谱的 RRF 融合，本地 cross-encoder 重排，默认路径零 LLM 调用
- 事实可带有效期区间，单值事实新值可替代旧值
- PyPI/Docker/npx/插件/源码多通道分发，数据存于本机（~/.tam/）

## 适用场景

- 让编码智能体在新会话中回忆此前的技术决策与项目约定
- 需要可本地运行、可检视的记忆基线做研究对比
- 团队共享一份记忆并区分个人/部门/公司存储范围

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: total-agent-memory (TAM) is an open-source memory server for AI coding agents.
> L20: through the Model Context Protocol (MCP), so
> L58: **Register it with your clients.** Run `tam setup` at a terminal. The wizard

## 星数曲线

```mermaid
xychart-beta
    title "vbcherepanov/total-agent-memory 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-27", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-18"]
    y-axis "stars" 75 --> 81
    line [77, 76, 77, 78, 79, 78, 79, 80, 80]
```

2026-11-19 77 → 2026-12-18 80（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `da39eb663787` · [字段定义](../../DATASET.md)*
