# rlaope/oh-my-hermes

⭐ 6,765 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护 · 中文 README

**为 Hermes Agent 加装多模型并行协作与工作流管理层**

oh-my-hermes 是 Hermes Agent 之上的操作层：按工作类别（深度推理、视觉工程、快速任务等）为每条并行 lane 分配模型链与推理强度，provider 拒绝模型时自动切换下一环。核心机制包括 /dag-ulw 将目标拆为并行节点图并单独验证、百余个按需加载的 omh-* 专家技能、LSP 辅助重构、长期记忆候选审核机制，以及状态仅在测试/审查/CI 实际通过时才算 verified 的证据规则。以 CLI 形式分发，另有 Tauri 桌面应用整合 bots 与终端；不修改 Hermes 本体。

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

- 按工作类别选择模型链与推理强度，失败自动切换下一模型
- /dag-ulw 将目标拆为并行节点图，节点间写作用域隔离
- 百余个 omh-* 专家技能由 router 按需加载为工具调用
- omh local-setup 探测本地运行时并给出 local-only/hybrid 预设

## 适用场景

- 把大型开发任务拆成并行 lane 交给不同模型协作完成
- 在本地 Ollama/llama.cpp/vLLM 环境下运行调优过的 agent 会话
- 通过 ulw- 系列工作流执行从访谈到验证的完整开发流程

## 场景标签

`多智能体` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L17: You keep talking to Hermes. OMH puts a coworker with its own skill and model on each lane, in parallel.
> L97: > Hermes Agent by Nous Research The agent OMH runs on. OMH is an independent, unofficial layer on top.

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/oh-my-hermes 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5662 --> 6865
    line [5762, 5786, 5819, 5850, 5938, 5987, 6047, 6064, 6115, 6161, 6202, 6238, 6251, 6298, 6380, 6394, 6420, 6487, 6565, 6596, 6634, 6654, 6665, 6701, 6713, 6765]
```

2026-11-19 5,762 → 2026-12-18 6,765（+1,003）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7025a1c799b3` · [字段定义](../../DATASET.md)*
