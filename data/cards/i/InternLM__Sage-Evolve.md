# InternLM/Sage-Evolve

⭐ 49 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/InternLM/Sage-Evolve) · [官网](https://sage-evolve.github.io/) · 组织维护 · 中文 README

**面向模型训练者的自动后训练自进化框架**

以后训练自动化循环的形式组织模型改进流程：agent 按“诊断→规划→数据构建→训练→评估”七个阶段运行，固定基准给出基线，Sage Atlas 动态能力矩阵暴露新的薄弱点，测试集与训练隔离，agent 只接触黑盒评估反馈。编排引擎（仅 Python 标准库）与 10 个 SKILL.md 技能、5 个训练框架适配器和 4 个 Agent CLI 适配器分离；实验状态持久化到 state.json 支持断点续跑，实验结果会被蒸馏为可复用技能。当前仓库为部分发布版本（L62）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双环共进化：固定基准 + 动态能力矩阵，测试集与训练隔离
- 统一适配 5 个开源训练框架（XTuner/verl/slime/miles/AReaL）与 4 个 Agent CLI
- 实验树、记忆与技能跨轮持久化并蒸馏为可复用技能
- state.json 持久化，支持 resume、--watch 与专家中断注入

## 适用场景

- 对开源模型跑多轮自动化后训练，定位并补齐能力短板
- 用同一套流程在不同训练框架和 Agent CLI 间切换实验
- 积累实验轨迹并蒸馏成技能供后续轮次复用

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L32: Sage Evolve 1.0 turns post-training into an automated research loop driven by black-box dynamic observation. Given 
> L47: |Backends|`oss-sft-runner`, `oss-eval-runner`|Wrappers for 5 training frameworks (`xtuner`, `verl`, `slime`, `miles
> L60: - **Multi-harness & multi-trainer**: Runs the same evolution loop across 4 Agent CLIs (Claude Code, Codex, OpenCode

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/Sage-Evolve 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31"]
    y-axis "stars" 7 --> 52
    line [10, 19, 24, 29, 31, 33, 35, 42, 44, 45, 46, 48, 49, 49]
```

2026-12-04 10 → 2026-12-31 49（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f9e583c6b6e9` · [字段定义](../../DATASET.md)*
