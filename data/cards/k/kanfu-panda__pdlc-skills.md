# kanfu-panda/pdlc-skills

⭐ 19 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kanfu-panda/pdlc-skills) · [官网](https://kanfu-panda.github.io/pdlc/) · 个人维护 · 中文 README

**为 AI 编码代理提供 PDLC 工作流的 39 命令插件**

pdlc-skills 是面向 AI 编码代理的开发流程插件，将产品开发生命周期拆为 39 个命令，覆盖 PRD、技术设计、测试先行、实现、代码评审、发布、部署与复盘；产物落盘到 docs/，每个 feature 有状态文件记录进度。核心机制是用脚本读取真实命令退出码来判定 tests/lint/coverage，而非采信模型自述，状态推进经 pdlc-advance.sh 与契约检查把关。在 Claude Code 中作为插件集成最深，其他遵循 Agent Skills 标准的工具可一条命令安装 37 个 skills；脚本依赖 jq 1.6+。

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

- 39 个命令覆盖需求→设计→TDD→实现→评审→发布全流程
- 以真实命令退出码而非模型自述判定测试/lint/覆盖结果
- loop 工程：多 feature 并行 git worktree 无人值守推进，失败/无进展/超预算即停，不自行发布
- 状态文件契约检查与针对真实模型的行为评测

## 适用场景

- 让 AI 按需求→测试先行→实现→评审的顺序开发功能
- 需求定稿后让 AI 无人值守完成测试到评审的环节
- 为遗留无文档代码库生成健康报告与基线文档
- 上线前生成红绿质量报告（覆盖/端到端/lint/性能预算）

## 场景标签

`工作流自动化` `编码 Agent` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L16: **pdlc-skills** is a development-workflow plugin for AI coding agents. It breaks **PDLC** (Product Development Life
> L34: - **Portable** — the state machine lives in your repo, so it's tool-agnostic. **Claude Code** has the richest integ

## 星数曲线

```mermaid
xychart-beta
    title "kanfu-panda/pdlc-skills 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `94f642feade3` · [字段定义](../../DATASET.md)*
