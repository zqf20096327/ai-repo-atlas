# Deathburgerz013/HOLO-Invariant

⭐ 28 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Deathburgerz013/HOLO-Invariant) · 个人维护

**跨 AI/软件交接保存修正与证据的确定性连续性校验框架**

HOLO-Invariant 是一个 Python 框架，用于在会话、模型、工具与执行环境之间保存、重建和校验状态。它将连续性外化为可检查的证据工件（SHA-256 链式追加历史、修正谱系、精确 schema 回执），不把模型上下文或输出视为权威。分三层：可执行不变量校验层、连续性协议层与研究实验层，单向权限边界。提供 19 个 CLI 命令、5 个公开 schema、MCP 工具与资源，以及 LangGraph/Temporal/Letta/in-toto 等无依赖协议适配边界。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- append-only SHA-256 链式历史，修正保留原始记录与谱系
- 拒绝未声明字段与重哈希伪造体，确定性重放与重建
- 19 个 CLI 命令与 1 个 MCP 工具（idx_check）、2 个 MCP 资源
- 面向 LangGraph/Temporal/Letta/in-toto 的无依赖适配边界

## 适用场景

- 为多会话/多模型的 agent 工作流保存修正与证据链
- 对连续性系统按公开 fixture 做可复现基准评分
- 在恢复上下文时校验外部保留证据而非信任传入状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L57: HOLO-Invariant is a Python framework for preserving, reconstructing, and
> L65: HOLO is not a model, agent, vector database, or autonomous authority. It is a
> L289: The adapters are dependency-free protocol boundaries. They accept ordinary

## 星数曲线

```mermaid
xychart-beta
    title "Deathburgerz013/HOLO-Invariant 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 29
    line [20, 21, 24, 27, 28, 28]
```

2026-12-04 20 → 2027-01-02 28（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `20775972b1af` · [字段定义](../../DATASET.md)*
