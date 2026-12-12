# lopadova/claude-mem-sync

⭐ 31 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/lopadova/claude-mem-sync) · [官网](https://doc.claude-mem-sync.padosoft.com) · 个人维护

**团队共享 claude-mem 记忆：经 git 在开发者间同步与蒸馏**

面向使用 claude-mem（Claude 会话记忆工具）的开发团队：claude-mem 本身只支持单机单用户，本工具以 git 为传输层，把各成员的本地记忆数据库按类型/关键词/标签过滤导出到共享仓库，再做跨人去重、评分淘汰与 CI 自动合并。提供 Claude Code 插件（PostToolUse hook 追踪记忆实际访问以调整评分）、跨平台定时调度（systemd/cron/launchd/任务计划）、PR 审阅模式、Web 仪表盘，以及用 LLM 从团队观察中蒸馏 CLAUDE.md 规则与知识文档。支持 GitHub/GitLab/Bitbucket。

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

- 过滤导出+组合键去重+评分淘汰的团队记忆共享管道
- PostToolUse hook 追踪 Claude 实际访问的记忆以计算淘汰分
- GitHub Actions/GitLab CI/Bitbucket Pipelines 合并机器人模板
- LLM 驱动的知识蒸馏与开发者知识画像、知识缺口分析

## 适用场景

- 让团队所有成员共享彼此发现的决策与 bugfix 记忆
- 记忆入库前走 PR 人工审阅流程
- 从团队观察记录自动提炼 CLAUDE.md 规则文档
- 分析团队知识覆盖与 bus-factor 风险

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L24: **claude-mem-sync** bridges this gap with filtered, scored, deduplicated team memory sharing using git as the trans
> L49: - **Knowledge distillation** — LLM-powered extraction of CLAUDE.md rules and knowledge docs from team observations
> L127: This single step installs both the **plugin** (PostToolUse hook for access tracking) and the **CLI tool** (`mem-sy

## 星数曲线

```mermaid
xychart-beta
    title "lopadova/claude-mem-sync 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12"]
    y-axis "stars" 26 --> 32
    line [27, 28, 30, 31, 31]
```

2026-11-13 27 → 2026-12-12 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `859001fddef0` · [字段定义](../../DATASET.md)*
