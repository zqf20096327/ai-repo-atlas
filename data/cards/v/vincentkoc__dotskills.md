# vincentkoc/dotskills

⭐ 112 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/vincentkoc/dotskills) · 个人维护

**为 Codex/Cursor/OpenClaw 等工具提供可安装的 agent 技能集**

个人 .skills 仓库：将提示词从一次性文本转为可安装、版本化、可测试的技能模块（SKILL.md/AGENT.md 及捆绑脚本与知识资产）。公开 26 个技能，覆盖工作流自动化、技术调试、CI 优化、git 仓库维护、tmux agent 编排、文档审计等；通过 `npx skills add` 按技能安装，`make sync` 同步到 codex/cursor 目标，提供验证流水线（repo 策略检查、AgentSkills 规范、OpenAI 元数据）与受管副本的源迁移机制。同步命令要求 macOS/Linux。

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

- 26 个公开技能，均给出 `npx skills add` 安装命令
- 技能捆绑提示逻辑、参考资产与确定性执行脚本，可版本化并经 `make validate` 校验
- make sync 支持 codex/cursor 目标并同步 slash-command 提示
- 受管技能副本的源迁移与恢复目录机制，防止误覆盖

## 适用场景

- 为自己的 agent 工具链安装现成的工作流/调试技能
- 把个人提示词沉淀为可测试、可复用的技能仓库
- 批量整理 GitHub issue/PR 与组织分支清理等运维任务

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: We are moving from "prompt as text" to **skill as runtime module**. Each skill acts like a lightweight, containeriz
> L17: This is my personal **.skills** repository for Codex, Cursor, OpenClaw and agent-first tooling. `.skills` is the do
> L45: |Skill|What it does|Install|

## 星数曲线

```mermaid
xychart-beta
    title "vincentkoc/dotskills 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 109 --> 113
    line [111, 110, 111, 112, 112]
```

2026-11-27 111 → 2026-12-26 112（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `52c7afb9c2d7` · [字段定义](../../DATASET.md)*
