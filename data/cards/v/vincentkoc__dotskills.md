# vincentkoc/dotskills

⭐ 111 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/vincentkoc/dotskills) · 个人维护

**面向 Codex/OpenClaw 等 agent 的个人可复用技能集合仓库**

作者以 dotfiles 思路管理 AI 执行技能：每个技能是可安装、可版本化、可校验的模块，捆绑提示逻辑（SKILL.md/AGENT.md/AGENTS.md）、知识资产与确定性执行脚本。仓库收录 24 个公开技能，覆盖工作流自动化、技术调试、GitHub 运维、tmux agent 编排等场景；通过 npx skills add 单装或 make sync 批量同步到 codex/cursor 目标，并附带 AgentSkills 规范与 OpenAI 元数据的校验流程。macOS/Linux 提供 make sync；本地私有技能放在被忽略的 private-skills/ 目录且不入库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个公开技能，npx skills add 逐个安装
- 技能捆绑提示逻辑、参考资源与确定性脚本，支持子模块引入外部技能
- make validate 校验 AgentSkills 规范与 OpenAI 元数据
- managed_sync.py 支持带恢复机制的受控源迁移

## 适用场景

- 为 Codex/Cursor/OpenClaw 积累跨项目可复用的 agent 技能
- 用 tmux 技能编排多路 coding agent 并生成管理摘要
- 批量清理 GitHub 组织的陈旧分支与去重 issue/PR

## 场景标签

`提示工程` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L17: This is my personal **.skills** repository for Codex, Cursor, OpenClaw and agent-first tooling. `.skills` is the do
> L43: ## Public skills
> L45: |Skill|What it does|Install|

## 星数曲线

```mermaid
xychart-beta
    title "vincentkoc/dotskills 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 109 --> 113
    line [112, 110, 111, 111]
```

2026-11-02 112 → 2026-12-05 111（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ca90ce637ca8` · [字段定义](../../DATASET.md)*
