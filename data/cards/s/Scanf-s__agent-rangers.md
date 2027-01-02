# Scanf-s/agent-rangers

⭐ 5 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Scanf-s/agent-rangers) · 个人维护

**给单人开发者的配额感知多 agent 团队编排工具**

以 Claude Code 技能形式安装的 agent 团队编排工作流：主会话作编排者制定计划，Codex 负责计划与代码评审，Antigravity Gemini 按任务难度实现（Claude 作为候选回退），并编辑注释与文档。核心机制是通过 Orca 与 agy 的用量接口读取各池 5 小时/每周配额，按 70%/90% 阈值在角色候选间切换模型；每个 worker 载入角色规则文件，修复最多两轮，运行记录写入 jsonl 且不含任务文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 70%/90% 用量阈值在 Claude、Gemini、Codex 池间切换 worker 模型
- 每个 worker 载入角色规则文件与 common.md 通用规则
- fix 最多两轮，未提交改动用 git stash 保存且不删除
- 每次运行生成目录记录 state.json、计划与决策，末尾汇总用量

## 适用场景

- 个人订阅配额内让多 agent 分工完成计划、实现、评审与文档编辑
- 配额吃紧时自动把实现任务切到备用模型池
- 工作中断后在新会话继续未完成的 run

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: An agent team for one developer on personal plans. You choose the main session that orchestrates (recommended: Claud
> L44: Personal plans have 5-hour and weekly limits. `scripts/team.py init` runs once at the start of a run, `scripts/team

## 星数曲线

```mermaid
xychart-beta
    title "Scanf-s/agent-rangers 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-21 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `292fd12133e1` · [字段定义](../../DATASET.md)*
