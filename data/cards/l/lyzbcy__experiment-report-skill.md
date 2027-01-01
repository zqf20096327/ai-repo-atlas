# lyzbcy/experiment-report-skill

⭐ 17 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lyzbcy/experiment-report-skill) · 个人维护 · 中文 README

**让 AI 工具真实跑实验并生成规范实验报告的 Skill 工作流**

以 SKILL.md 形式分发的 Claude 类 AI 工具技能：用户描述实验后，AI 按固定流程真实运行实验、生成学术风格前端可视化页面、按截图清单入库，最终交付 md 与 docx 双格式报告。docx 用 Node 的 docx 库按规范重建（OMML 原生公式、宋体五号、Word 活编号），交付前强制≥3 轮自检并与原始数据交叉校验。核心约束是实验必须真实跑通、数据不许编造、失败如实记录；skill 支持静默自更新与手动回滚。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实验真实运行，产出可复查的原始数据，失败如实记录
- docx 按规范重建：OMML 原生公式、宋体五号三属性、Word 活编号
- ≥3 轮交付前自检，报告数字与原始数据逐一交叉校验
- 事务化静默自更新，支持手动回滚

## 适用场景

- 强化学习课程作业的实验报告（SARSA/Q-learning/DQN）
- 机器学习算法对比实验的图表与报告生成
- 需要'跑实验+可视化+规范报告'的数据分析作业

## 场景标签

`数据分析` `强化学习` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L3: 一个通用的 AI 实验报告生成工作流。你只需要描述实验内容，它帮你完成：
> L33: 1. 在你的 AI 工具中安装这个 Skill（ZCode / Claude Code / Codex / Cursor 等）
> L89: - 任何支持 Skill 的 AI 工具（ZCode / Claude Code / Codex / Cursor / Gemini CLI 等）

## 星数曲线

```mermaid
xychart-beta
    title "lyzbcy/experiment-report-skill 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-17", "2026-12-20", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 16, 17, 17]
```

2026-12-02 14 → 2027-01-01 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a9561de7d40f` · [字段定义](../../DATASET.md)*
