# LearningNodes/Elen

⭐ 10 · TypeScript · AGPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/LearningNodes/Elen) · [官网](https://elen.learningnodes.com) · 组织维护

**为 AI 编码 agent 记录决策、检索先例的 MCP 服务器**

Elen 是一个开源 MCP 服务器，记录编码 agent 做出的决策及其约束条件，并将过期决策标记为被取代，形成可检索的决策图。采用指针优先检索协议（SUGGEST 取 Top-K 指针 ID、EXPAND 按需取全文、COMMIT 写入哈希约束集、SUPERSEDE 弃用旧决策），以节省上下文窗口 token。数据默认存于本地 SQLite，支持本地/连接/托管三种运行模式，通过一行 npx 安装，可接入 Cursor、Claude Code 等任意 MCP 客户端，另提供本地仪表盘与 CLI 管理命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SUGGEST/EXPAND/COMMIT/SUPERSEDE 四动词的指针优先检索协议
- 决策存于本地 SQLite（~/.elen/decisions.db），支持 WAL 多客户端访问
- 约束集 SHA-256 哈希去重与显式 DAG（refs/supersedes）
- 通过 AGENTS.md 行为引导让 agent 养成记录习惯

## 适用场景

- 让编码 agent 复用架构决策，减少重复论证消耗的上下文
- 团队积累可检索的决策先例库
- 用 Workstation 仪表盘可视化浏览项目决策网络

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Elen is an open-source MCP server that records the decisions your coding agent makes, with the limits that bound th
> L22: Elen gives agents a **Token-Efficient Decision Memory Protocol**. It allows agents to build a permanent, immutable 
> L113: |MCP server with standard protocol tools|✅ Shipped|

## 星数曲线

```mermaid
xychart-beta
    title "LearningNodes/Elen 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f70682970b34` · [字段定义](../../DATASET.md)*
