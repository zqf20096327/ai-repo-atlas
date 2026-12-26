# rlaope/oh-my-hermes

⭐ 6,861 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护

**给 Hermes Agent 用户的并行多模型编码工作层**

oh-my-hermes 是 Hermes Agent 的操作层：用户仍与 Hermes 对话，OMH 为每条工作通道配置独立技能与模型链，按任务类别（ultrabrain/deep/visual-engineering/quick 等）选择模型与推理强度，provider 拒绝模型时链路自动切换下一模型。提供 Agents 并行分工、DAG 依赖步骤执行与 Persistent 持续推进三种编排模式，附 LSP 工具、记忆审查机制与 omh 本地 TUI。不改 Hermes 核心；完成状态需经测试/评审/CI 门槛验证。安装覆盖 macOS/Linux/Windows，另有桌面应用。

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

- 按任务类别为每条通道分配模型链与推理强度，可编辑并自动 failover
- Agents/DAG/Persistent 三种编排：并行分工、依赖图执行、持续迭代目标
- 本地模型适配：omh local-setup 自动发现 Ollama/llama.cpp/LM Studio/vLLM/MLX
- 证据门槛：verified 仅在测试/评审/CI 实际通过时成立

## 适用场景

- 在 Hermes Agent 中并行运行多个子代理完成独立编码任务
- 把一个开发目标拆成依赖图分步执行并验证结果
- 用本地模型搭建 OMH 的 local-only 或 hybrid 模型链

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L297: Hermes Agent already runs the loop. OMH decides what goes into it: which
> L34:  Each lane is tagged with a work category: `ultrabrain`, `deep`, `visual-engineering`, `quick` and more.

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/oh-my-hermes 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5985 --> 6940
    line [6064, 6115, 6161, 6202, 6238, 6251, 6298, 6380, 6394, 6420, 6487, 6565, 6596, 6634, 6654, 6665, 6701, 6713, 6765, 6773, 6787, 6818, 6838, 6841, 6853, 6856, 6861]
```

2026-11-27 6,064 → 2026-12-26 6,861（+797）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2fff97dd6d2a` · [字段定义](../../DATASET.md)*
