# CHSZLab/AgenticAlgorithmEngineering

⭐ 189 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/CHSZLab/AgenticAlgorithmEngineering) · [官网](https://chszlab.github.io/AgenticAlgorithmEngineering/) · 组织维护

**把自主 agent 变成算法工程师的优化方法与技能包**

提供一套称为 Agentic Algorithm Engineering 的方法定义及其在 Claude Code / Codex 中的技能/插件实现：agent 先与用户约定基准、指标、正确性检查与实验预算，然后自主运行"可证伪假设→实现改动→实验验证→保留或回退"的循环；每次被接受的改动生成一个编号补丁，整个会话产出 HTML/PDF 报告（每条假设一页），并维护社区知识库。安装方式为 Claude Code 插件命令或 git clone 到技能目录；PDF 报告需要 LaTeX，无 LaTeX 时仅输出 HTML。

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

- 每条被接受改动生成一个编号 Git 补丁，可按子集用 git am 合入
- 每条假设一页的报告（直觉、预测、改动、测量、结论），无需 LaTeX 时生成 HTML
- 改动后逐次运行正确性断言（如位一致输出）
- 附带社区优化经验知识库（knowledge-base/INDEX.md）

## 适用场景

- 让 agent 对现有求解器代码做自主性能优化实验
- 需要可审查、可部分合并的优化补丁而非整体大 diff
- 为图算法等代码建立假设驱动的实验流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: This repository contains the program definition for **Agentic Algorithm Engineering (AAE)**, a methodology that turn
> L95: |How it runs|an agent prompted with `program.md`|a Python framework calling language models|a skill or plugin in Cl
> L117: Without the plugin system, a plain clone works too (the skill is then called `/aae`):

## 星数曲线

```mermaid
xychart-beta
    title "CHSZLab/AgenticAlgorithmEngineering 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 22 --> 204
    line [37, 67, 143, 161, 170, 176, 178, 179, 183, 184, 186, 187, 186, 187, 189, 189]
```

2026-11-25 37 → 2026-12-24 189（+152）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `679a8e5c577c` · [字段定义](../../DATASET.md)*
