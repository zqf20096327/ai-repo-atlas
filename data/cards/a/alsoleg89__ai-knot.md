# alsoleg89/ai-knot

⭐ 10 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/alsoleg89/ai-knot) · [官网](https://alsoleg89.github.io/ai-knot/) · 个人维护

**AI agent 的自托管确定性长期记忆层，存事实替代存对话**

面向 AI agent 的自托管记忆层：以结构化事实而非完整对话转录的形式持久化知识，读写路径均不调用 LLM，召回为纯检索，声称每调用零 token 成本、毫秒级、可离线运行且结果确定。提供 Python、TypeScript、CLI、MCP、HTTP sidecar 与浏览器 inspector 六种接口，后端支持 SQLite/PostgreSQL/YAML，内置 lineage、supersession、provenance、valid_until 等审计与修正机制，并带 LoCoMo 基准（78%，依赖可选 embedding）。定位 2026 年新一代记忆方案，当前处于 pre-1.0 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读写路径均无 LLM，召回为确定性纯检索，可离线/气隙运行
- 六种接口：Python / TypeScript / CLI / MCP / HTTP / 浏览器 inspector
- 多 agent 共享记忆，带信任、来源（provenance）与可见性机制
- 事实谱系（lineage）、覆盖更新与 valid_until 修正/审计能力

## 适用场景

- 为多 agent 团队提供可治理的共享长期记忆
- 让 agent 重启或崩溃后恢复此前积累的任务事实
- 在 CI 中以确定性方式测试 agent 记忆行为
- 内网/离线环境下部署 agent 记忆（air-gap）

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The deterministic memory layer for AI agents.
> L15: **No LLM on read or write · shared memory for teams of agents · one-line integration · Python · TypeScript · MCP · 
> L41: |one memory product across stacks|Python, TypeScript, CLI, MCP, HTTP sidecar, Browser inspector, and framework adap

## 星数曲线

```mermaid
xychart-beta
    title "alsoleg89/ai-knot 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c59def45607e` · [字段定义](../../DATASET.md)*
