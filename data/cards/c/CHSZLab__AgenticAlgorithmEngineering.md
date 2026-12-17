# CHSZLab/AgenticAlgorithmEngineering

⭐ 186 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/CHSZLab/AgenticAlgorithmEngineering) · [官网](https://chszlab.github.io/AgenticAlgorithmEngineering/) · 组织维护

**把自主 agent 变成算法工程师的 Claude Code/Codex 技能**

以 Claude Code 插件/skill 或 Codex skill 形式提供的方法论（AAE），按 Algorithm Engineering 循环（设计-分析-实现-实验评估）驱动 agent 优化既有代码：每次实验前提出可证伪假设与预测，改动后核对正确性断言，每个被采纳的改动生成一个编号 Git patch，并产出含指标轨迹与逐假设页的 PDF 报告。报告依赖 Python 3 与 LaTeX，无 LaTeX 时跳过 PDF。README 记录了对 VieCut、KaHIP、pseudoflow 等开源代码的会话结果，并附社区知识库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个采纳改动对应一个编号 patch 与一页假设报告，可用 git am 选择性合并
- 实验前锁定 benchmark、指标、噪声条与正确性断言
- 支持 Claude Code 插件与 Codex skill 两种安装方式
- 含社区贡献的优化技巧知识库（knowledge-base/INDEX.md）

## 适用场景

- 让 agent 自主优化我现有求解器/代码库的性能
- 希望每次优化改动可审查、可单独合并
- 以可证伪假设驱动的高吞吐实验式性能调优

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: This repository contains the program definition for **Agentic Algorithm Engineering (AAE)**, a methodology that turn
> L53: The agent first agrees with you on the benchmark, the metric, the correctness checks and the budget, then runs the 
> L91: |How it runs|an agent prompted with `program.md`|a Python framework calling language models|a skill or plugin in Cl

## 星数曲线

```mermaid
xychart-beta
    title "CHSZLab/AgenticAlgorithmEngineering 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 22 --> 202
    line [37, 67, 143, 161, 170, 176, 178, 179, 183, 184, 186, 187, 186, 186]
```

2026-11-22 37 → 2026-12-17 186（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `0c761e994aef` · [字段定义](../../DATASET.md)*
