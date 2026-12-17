# fabricioctelles/jump-skills

⭐ 35 · Shell · MIT · 推送 2026-12-03 · [GitHub](https://github.com/fabricioctelles/jump-skills) · [官网](https://jumpskills.ninja) · 个人维护

**为 AI 编码 agent 提供按任务路由到专项技能的元技能库**

由多个"Ninja"元技能组成的仓库：用户描述任务后，Ninja 从策展的技能库中识别相关专项技能、按需加载其指令并执行。覆盖 AWS（230+ 技能）、Azure、Google Cloud、Google AI、Datadog、Firecrawl、Google Ads/Mobile/Firebase/Analytics 及视频制作等来源仓库，安装脚本可检测并写入 Claude Code、Kiro、Cursor、Codex、OpenCode、VS Code Copilot 等多种 agent 的 skills 目录。不能通过 npx 安装，需 clone 仓库并运行 sync-repos.sh 与 install-ninjas.sh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务描述路由到最合适的专项技能的元技能编排机制
- 聚合 AWS、Azure、Google、Datadog、Firecrawl 等官方仓库的数百条技能
- 安装脚本自动检测并写入多种 AI 编码 agent 的 skills 目录
- 需本地 clone 并运行 sync-repos.sh 同步外部技能仓库

## 适用场景

- 让编码 agent 按需调用云基础设施运维技能
- 在多 provider 云环境中由一个入口分发专项任务
- 用 agent 执行视频剪辑与网页抓取等专项工作流

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L22: **Ninjas** are intelligent **meta-skills** — master orchestrators that route your requests to the most appropriate 
> L42: > Jump Skills is a **meta-repository** that orchestrates skills from multiple external repositories. Most Ninja ski

## 星数曲线

```mermaid
xychart-beta
    title "fabricioctelles/jump-skills 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-25", "2026-12-14", "2026-12-17"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-11-18 32 → 2026-12-17 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `d5c31f10a0c4` · [字段定义](../../DATASET.md)*
