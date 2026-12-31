# KeyArgo/hermes-omniscience

⭐ 13 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/KeyArgo/hermes-omniscience) · [官网](https://keyargo.github.io/hermes-suite/omniscience.html) · 个人维护

**Hermes Agent 插件：实时可视化 agent 执行图并支持确定性回放**

Omniscience 是 Hermes Agent 的插件，以只读方式记录 agent 会话的步骤（会话、轮次、模型调用、工具调用、辅助 agent），存入本地 SQLite 并通过 WebSocket 在浏览器中绘制实时执行图；回放按行数重放纯函数归约，结果确定。仅存元数据（名称、时长、状态、token 数），不存提示词与输出，默认绑定 127.0.0.1。通过 hermes plugins install 安装，需要 Hermes v0.23.0+；另有 git clone 源码运行 viewer 的方式与 --demo 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时执行图：会话/轮次/模型调用/工具调用/辅助 agent 一画布呈现
- 确定性回放：拖动进度条按前 k 行重建图，不重新运行
- 仅存元数据：不记录提示词、参数值与输出，viewer 只读、绑定 127.0.0.1
- 13+ 视图（List/Map/Time/Tokens/Usage 等）与 /omni 命令、CSV 导出

## 适用场景

- 在长时 agent 运行中实时观察每一步模型与工具调用
- 运行出错后回放到出错步骤定位问题
- 审计 agent 的 token 用量、缓存占比与成本估算
- 以只读、本地方式检查 agent 的浏览器与网络行为记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L30: Omniscience is a Hermes Agent plugin that records what the agent does, as it happens, and draws it as a graph you c
> L34: The graph is live and the replay is deterministic. Other tools import a finished trace or report on cost after the 
> L114: The plugin runs inside Hermes and does no network work on the hook path. Each callback copies a small allowlisted 

## 星数曲线

```mermaid
xychart-beta
    title "KeyArgo/hermes-omniscience 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-31"]
    y-axis "stars" 6 --> 14
    line [7, 8, 9, 11, 12, 13, 13]
```

2026-12-02 7 → 2026-12-31 13（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1e841a75114c` · [字段定义](../../DATASET.md)*
