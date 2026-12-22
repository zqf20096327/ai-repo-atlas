# GodModeAI2025/skill-forge

⭐ 20 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/GodModeAI2025/skill-forge) · [官网](https://godmodeai2025.github.io/skill-forge/) · 个人维护

**以实验驱动迭代优化 agent 技能与代码的自动评测工具**

Skill Forge 运行一个实验循环：AI agent 修改 SKILL.md 或任意目标文件，用 eval 断言或 shell 指标命令对每次改动评分，保留改进、回退退步，支持全自动与逐步引导两种模式。v3 版本将决策收敛到单一 decide() 函数、引入分辨率下限与实测噪声底线、快照/回退机制、防 reward-hacking 不变量校验、FORGE_KEEP 保护区域与 token 预算统计，并由三个多智能体（Hypothesis/Mutator/Scorer/Meta/Librarian 等）协作执行。附 410 项 pytest 测试。定位为私有研究与训练项目。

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

- Skill/Generic 双模式：优化 SKILL.md 或任意文件加 shell 指标
- 防作弊机制：不变量校验、保护区域、token 预算、NO_OP 检测
- train/val/test 三路划分与纵向对比，防止聚合分数掩盖退步
- composite_score.py 提供 26 个子命令与 410 项 pytest 测试

## 适用场景

- 夜间自动迭代优化一个 Claude Cowork Skill 直到收敛
- 对代码库按自定义指标命令做实验式改进
- 需要保留完整实验日志与回退能力的 agent 技能调优

## 场景标签

`多智能体` `模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Autonomous improvement of AI skills and generic codebases through iterative experimentation. An AI agent modifies in
> L9: **Skill Mode**: optimizes a Claude Cowork Skill's SKILL.md against eval assertions:
> L143: `scripts/composite_score.py` has 26 subcommands. Everything the loop decides

## 星数曲线

```mermaid
xychart-beta
    title "GodModeAI2025/skill-forge 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `880acedcec86` · [字段定义](../../DATASET.md)*
