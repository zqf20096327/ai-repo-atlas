# rlaope/oh-my-hermes

⭐ 6,898 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护 · 中文 README

**为 Hermes Agent 提供多模型并行协作层的 agentic 编码框架**

oh-my-hermes 是构建在 Hermes Agent 之上的操作层，不修改 Hermes 核心：按工作类别（ultrabrain、deep、quick 等）为每条任务通道分配模型链与推理强度，支持 Agents 并行分工、DAG 依赖编排、Persistent 持续推进目标，并提供 TUI（omh）与桌面应用（omher/omh-desktop）。内置 100+ 专家技能由路由器按需加载，带 LSP 集成与验证门槛（测试/评审/CI 通过才算完成）。提供 curl/brew/npm/bun 等安装方式及本地模型运行时检测。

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

- 多通道并行：每个 lane 按类别选模型链，provider 拒绝时自动切换下一模型
- Agents/DAG/Persistent 三种工作流，DAG 按依赖顺序并行执行并验证结果
- 100+ omh-* 专家技能由路由器按需加载为工具调用
- 本地模型适配：omh local-setup 检测 Ollama/llama.cpp/LM Studio/vLLM/MLX 并生成预设

## 适用场景

- 在终端里把一个开发任务拆给多个 agent 并行执行
- 用 DAG 工作流按依赖顺序构建功能并自动验证
- 在本地模型环境下运行多 agent 编码工作流
- 用桌面应用统一管理 Hermes bot 与线程

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agentic coding framework built for Hermes-Agent**
> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L102: > Hermes Agent by Nous Research The self-improving agent OMH runs on — independent plugin and skill layer with zer

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/oh-my-hermes 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 6088 --> 6971
    line [6161, 6202, 6238, 6251, 6298, 6380, 6394, 6420, 6487, 6565, 6596, 6634, 6654, 6665, 6701, 6713, 6765, 6773, 6787, 6818, 6838, 6841, 6853, 6856, 6861, 6866, 6898]
```

2026-11-29 6,161 → 2026-12-28 6,898（+737）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bfec81804b89` · [字段定义](../../DATASET.md)*
