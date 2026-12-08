# CHSZLab/AgenticAlgorithmEngineering

⭐ 186 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/CHSZLab/AgenticAlgorithmEngineering) · [官网](https://chszlab.github.io/AgenticAlgorithmEngineering/) · 组织维护

**把 AI Agent 变成算法工程优化者的 Claude Code/Codex 技能**

Agentic Algorithm Engineering（AAE）是一套方法论与其对应的 agent 技能/插件：让自主 agent 遵循算法工程循环（设计、分析、实现、实验评估），以可证伪假设驱动对既有代码库的性能优化。每次会话产出编号补丁（patches/）与含指标轨迹和每条假设记录的 PDF 报告，正确性断言在每次修改后校验。通过 Claude Code 插件市场安装，或作为 Codex 技能安装；也支持其他 agent 阅读 AAE.md 执行。PDF 报告需 Python 3 与 LaTeX，缺 LaTeX 时仅跳过 PDF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可证伪假设驱动的自主优化循环：假设、预测、修改、测量、判定
- 每条被接受的修改生成一个编号 Git 补丁与一页报告，可用 git am 按子集合并
- 每次修改后运行与用户约定的正确性断言（如逐实例验证输出）
- 附社区贡献的优化技术知识库（knowledge-base/INDEX.md）

## 适用场景

- 对既有图算法求解器做自动化性能优化并保留可审查补丁
- 无人值守的长时间实验循环，按预算运行并输出实验报告
- 在 Claude Code/Codex 之外，让其他 agent 按 AAE.md 执行同一方法

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: This repository contains the program definition for **Agentic Algorithm Engineering (AAE)**, a methodology that turn
> L49: /plugin install aae --marketplace CHSZLab/AgenticAlgorithmEngineering
> L74: Agentic Algorithm Engineering takes this methodology and hands the cycle to an autonomous AI agent. The agent formu

## 星数曲线

```mermaid
xychart-beta
    title "CHSZLab/AgenticAlgorithmEngineering 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 23 --> 200
    line [37, 67, 143, 161, 170, 176, 178, 179, 183, 184, 186, 186]
```

2026-11-22 37 → 2026-12-08 186（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `fc716339b59a` · [字段定义](../../DATASET.md)*
