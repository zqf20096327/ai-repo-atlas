# ericrisco/rsc-harness

⭐ 748 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ericrisco/rsc-harness) · [官网](https://ericrisco.github.io/rsc-harness/) · 个人维护

**为 AI 编码助手装配项目级技能、知识与规则的工具**

通过 npm 安装的 CLI，为已有编码助手（如 Claude Code、Codex 等 19 个目标）装配项目级 harness：读取项目内证据、询问目标后生成安装计划，用户接受前不写入任何内容。组件包括 273 个技能的渐进式加载、`02-DOCS/` 项目知识库（可作 Obsidian vault，兼容 Open Knowledge Format）、`01-TOOLS/` 工具连接约定与 provider 专属 hooks；可选接入自托管的 rsc-brain MCP 知识服务器做多仓库/多人共享。所有内容保存在项目本地，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 先审阅后安装：计划含 selected/deferred/excluded 处置与理由，变更时返回 RSC_PLAN_CHANGED 且不写入
- 273 个可用技能，渐进式加载，各助手通过 symlink 共享 `.rsc/skills/` 基底
- `02-DOCS/` 项目知识随代码版本化，可连接 rsc-brain 服务器同步团队知识
- 支持 19 个助手目标，非交互式 onboarding 支持 --accept-plan 参数

## 适用场景

- 为新项目一站式配置编码助手的知识、技能与工作规则
- 团队希望项目决策与证据沉淀在仓库内并随 PR 走评审
- 跨多个仓库共享个人或团队约定时接入自托管知识服务器
- 只想给现有 rsc 项目安装单个技能而非整套工作流

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: Keep your project knowledge, skills and working rules together across the assistants you already use.
> L38: |**rsc** (this repo)|The harness: skills and working methods for your assistants, plus each project's knowledge in 
> L93: |**Skills**|A selection from 273 available skills, loaded progressively when relevant.|

## 星数曲线

```mermaid
xychart-beta
    title "ericrisco/rsc-harness 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 647 --> 757
    line [656, 668, 673, 676, 679, 681, 691, 698, 705, 707, 713, 718, 720, 722, 725, 726, 728, 731, 734, 740, 742, 744, 745, 746, 747, 748]
```

2026-11-25 656 → 2026-12-24 748（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `336a7a8dd601` · [字段定义](../../DATASET.md)*
