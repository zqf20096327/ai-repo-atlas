# rlaope/oh-my-hermes

⭐ 6,952 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护 · 中文 README

**为 Hermes Agent 提供多 agent 并行协作与验证的插件层**

oh-my-hermes 是 Hermes Agent 的插件/技能层，不改补丁不替换 Hermes 本体：按工作类别（ultrabrain、deep、visual-engineering、quick 等）为每个任务泳道分配模型链与推理强度，提供 Agents 并行分工、DAG 依赖编排、Persistent 持续推进三种模式，以及百余个按需加载的 omh-* 专家技能。带状态验证机制，仅当测试/评审/CI 通过才计为 verified。含桌面端 OMH Desktop 与 omher 机器人管理应用；安装方式覆盖 curl 脚本、Homebrew、Bun、npm 与 Hermes skill tap。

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

- 按泳道类别选择模型链，provider 拒绝时自动切换下一模型
- Agents 并行分工 / DAG 依赖编排 / Persistent 持续推进三种工作流
- omh local-setup 自动发现 Ollama、llama.cpp、LM Studio、vLLM/MLX 本地运行时
- 状态需测试/评审/CI 门通过才计为 verified

## 适用场景

- 把一个大任务拆给多个 agent 并行执行并验证结果
- 编排有依赖关系的多步骤开发工作流
- 为不同任务类型指定不同模型与推理强度
- 用本地模型跑 agent 会话并做工具调用恢复

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L22:  omh — A Hermes Agent plugin that coordinates multiple agents and verifies their work.&thinsp;
> L95: OMH is a Hermes Agent plugin that coordinates multiple agents and checks their work.

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/oh-my-hermes 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 6127 --> 7027
    line [6202, 6238, 6251, 6298, 6380, 6394, 6420, 6487, 6565, 6596, 6634, 6654, 6665, 6701, 6713, 6765, 6773, 6787, 6818, 6838, 6841, 6853, 6856, 6861, 6866, 6898, 6952]
```

2026-12-01 6,202 → 2026-12-30 6,952（+750）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `58a935f9430b` · [字段定义](../../DATASET.md)*
