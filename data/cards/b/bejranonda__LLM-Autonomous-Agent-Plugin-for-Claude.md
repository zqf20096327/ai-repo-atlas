# bejranonda/LLM-Autonomous-Agent-Plugin-for-Claude

⭐ 29 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/bejranonda/LLM-Autonomous-Agent-Plugin-for-Claude) · 个人维护

**给 Claude Code 加 36 个 agent 与 41 条命令的开发自动化插件**

Claude Code 插件，提供 36 个 agent、27 个技能与 41 条 slash 命令，覆盖代码分析、PR 审查、验证与发布流程；本地保存历史任务的模式与质量评分，用于下次自动选择技能与 agent。agent 分为分析/规划/执行/验证四组协作，可设 orchestrator 为主 agent 自主运行；附 Flask 本地监控面板。模式数据默认留在本机；实验性 agent 为提示词实验，未接入命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个 agent 分四组协作，41 条 slash 命令
- 本地模式库记录历史任务并指导技能选择
- Flask 本地监控面板，每 30 秒刷新
- /dev:model-switch 可切换 Claude 与 GLM 模型

## 适用场景

- 用自然语言需求直接生成带测试的代码与发布
- PR 审查含安全扫描与覆盖率检查
- 跨 11 个包管理器扫描 CVE 依赖
- 从其他仓库学习特性后在本仓库重建

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: A Claude Code plugin that adds 36 agents, 27 skills and 41 slash commands for code analysis, PR review, validation a
> L118: The agents are split into four groups that hand work to each other: analysis, then planning, then execution, then 

## 星数曲线

```mermaid
xychart-beta
    title "bejranonda/LLM-Autonomous-Agent-Plugin-for-Claude 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-21"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-22 28 → 2026-12-21 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5adbdf9c43b6` · [字段定义](../../DATASET.md)*
