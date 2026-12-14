# WingedGuardian/GENesis-AGI

⭐ 106 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/WingedGuardian/GENesis-AGI) · [官网](https://discord.com/invite/Zkc3XMQpJX) · 个人维护

**自主运行的个人 AI 代理：主动思考、积累记忆与自治**

开源认知架构，克隆后在 Incus 容器中运行自己的实例。以 Claude Code 为推理引擎，配合路由的 LLM 提供方；核心机制包括自主认知循环（调度器每 5 分钟读取信号、双 ego 循环提议工作）、四层记忆融合 SQLite/Qdrant/FalkorDB 三存储、基于结果分类的闭环学习、按动作类别逐级授予且可撤销的“挣得自治”，以及 150+ MCP 工具。要求专用 Linux 主机、至少一个 LLM API key 与常驻网络，不支持训练模型权重或离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自主认知循环：调度器每 5 分钟读取信号，双 ego 循环自主提议工作
- 四层记忆跨 SQLite/Qdrant/FalkorDB 三存储，召回时融合
- 150+ MCP 工具：浏览器自动化、研究、内容创作、基础设施监控等
- 自治按动作类别授予，可一键撤销

## 适用场景

- 想要一个长期积累上下文、无需重复说明背景的个人代理
- 让系统在你不在时自主研究、监控并汇总重要事项
- 托管自己的代理实例并逐步授予执行权限

## 场景标签

`浏览器自动化` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L35: - A new kind of model. Reasoning runs on Claude Code and routed LLM providers. Genesis is the orchestration around 
> L85: It uses Claude Code as its reasoning engine. Genesis is what Claude Code was missing: the part that remembers, refl
> L91: 64 top-level packages in 15 subsystem families. Four MCP servers attached to every session. Three data stores. Ever

## 星数曲线

```mermaid
xychart-beta
    title "WingedGuardian/GENesis-AGI 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-20", "2026-11-30", "2026-12-12", "2026-12-14"]
    y-axis "stars" 101 --> 107
    line [103, 102, 103, 105, 106, 106]
```

2026-11-15 103 → 2026-12-14 106（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c18fc148f007` · [字段定义](../../DATASET.md)*
