# NORTHTEKDevs/genome

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NORTHTEKDevs/genome) · [官网](https://northtek.io) · 组织维护

**给 AI agent 的本地可审计记忆层：零 LLM 调用写入**

GENOME 是面向 AI agent 的持久记忆库：写入路径仅做本地嵌入（约 10ms/条，无 LLM、无网络），读取时做精确余量检索并可选本地重排序器；可选双时态层记录事实的生效时间以回答时点问题。提供记忆防火墙（来源信任分级）、可解释检索、日志+重放（可校验、可回滚）、多 agent 信念归属等机制。内置本地 MCP server 供 Claude Desktop/Code、Cursor 等客户端接入，并附 LoCoMo/LongMemEval 基准复现脚本。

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

- 写入路径零 LLM 调用、零网络调用，可完全离线/气隙运行
- 双时态层支持"某时刻事实是什么"的时点查询
- 日志+重放机制可复现存储状态并检测篡改
- 提供本地 MCP server（remember/recall/forget/reset_memories 工具）

## 适用场景

- 给 Claude Desktop 或 Cursor 加跨会话本地记忆
- 受监管或离线环境下运行 agent 记忆
- 需要审计每条记忆来源与演化的多 agent 系统
- 复现 agent 记忆基准对比实验

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L119: ## Add persistent memory to your agent in one line (MCP)
> L121: GENOME ships a **fully-local MCP server** - cross-session memory for Claude Desktop, Claude
> L3: **Open memory for AI agents. Same answer accuracy as Mem0 - but ~1,000× cheaper to store, runs fully offline, and ke

## 星数曲线

```mermaid
xychart-beta
    title "NORTHTEKDevs/genome 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-26", "2027-01-01"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-03 12 → 2027-01-01 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `d79a27de4e8c` · [字段定义](../../DATASET.md)*
