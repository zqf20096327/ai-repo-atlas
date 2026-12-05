# AxolDad/anti-nanny-state-skill

⭐ 3 · MIT · 推送 2026-11-29 · [GitHub](https://github.com/AxolDad/anti-nanny-state-skill) · 个人维护

**约束 AI agent 忠实执行用户指令的技能文件**

单个 SKILL.md 文件形式的 agent 技能：将用户原始指令作为规格记录，区分正常实现选择与对需求的实际偏离，要求 agent 公开报告每处偏离，未获确认不得标记完成。默认后台运行，另提供只读的 Rule Finder（列出项目实际执行的规则及来源）、Deviation Audit（对照指令审计历史工作）与 Repair（按批准计划修复）三种模式。支持 Claude Code、Claude.ai/Desktop 及其他可加载技能文件的 agent。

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

- 单文件技能，适用于编码、数据与多 agent 场景
- 记录用户原始指令并单独跟踪后续修改
- Rule Finder 与 Deviation Audit 模式仅读取、不修改
- 要求偏离内容出现在报告、commit message 或 PR 顶部

## 适用场景

- 防止编码 agent 自行发明规则或静默降级功能
- 审计已完成工作与原始指令的偏差
- 约束多 agent 协作中子 agent 的越权变更

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A skill file that makes AI agents do what you actually asked.
> L9: It's one file, `anti-nanny-state/SKILL.md`, and it works for coding, data, and multi-agent work.
> L50: **Claude Code:**

## 星数曲线

```mermaid
xychart-beta
    title "AxolDad/anti-nanny-state-skill 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2be1038f2809` · [字段定义](../../DATASET.md)*
