# kanfu-panda/pdlc-skills

⭐ 19 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kanfu-panda/pdlc-skills) · [官网](https://kanfu-panda.github.io/pdlc/) · 个人维护 · 中文 README

**AI 编码 agent 的 PDLC 流程插件：用退出码而非模型自述判定完成**

面向 AI 编码工具的开发流程插件，将产品开发生命周期拆为 39 条命令，覆盖 PRD、技术设计、测试先行、实现、评审、发布、部署与复盘；每个阶段的产物写入项目 docs/，并按 feature 维护状态文件。核心机制是状态机中的检查脚本读取真实命令退出码来判定 tests_pass/lint_clean 等字段，阶段推进由 pdlc-advance.sh 把关，不通过则阻断。在 Claude Code 中为插件形态，其他支持 Agent Skills 标准的工具可通过 npx 一条命令安装。限制：39 条命令与 docs/ 目录结构带来的约定较多，小型功能可用 --lite 精简流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 条命令覆盖 PRD→设计→TDD→实现→评审→发布→复盘全流程
- 以真实退出码而非模型自述判定测试/覆盖/lint 通过，三态含 null
- 外部驱动支持多 feature 并行无人值守运行（git worktree 隔离），失败/无进展/超预算即停，不自动发布
- 状态机存于仓库内，工具无关；含行为 evals 对真实模型检验技能遵从性

## 适用场景

- 按需求→设计→测试先行→实现的顺序让 AI 构建功能并留痕
- 需求定稿后让 AI 无人值守完成测试、实现与评审
- 团队统一 AI 编码流程并审计 AI 实际改动
- 对无文档遗留项目做只读扫描生成健康报告与基线文档

## 场景标签

`编码 Agent` `代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L16: **pdlc-skills** is a development-workflow plugin for AI coding agents. It breaks **PDLC** (Product Development Life
> L31: - **Verified** — the test / lint / coverage results in the state machine are produced by a script from **real comma

## 星数曲线

```mermaid
xychart-beta
    title "kanfu-panda/pdlc-skills 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-27"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-28 18 → 2026-12-27 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c9aa02cbbe1d` · [字段定义](../../DATASET.md)*
