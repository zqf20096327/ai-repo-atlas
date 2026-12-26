# mthines/agent-skills

⭐ 25 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mthines/agent-skills) · 个人维护

**为 AI 编码助手提供的技能集合：覆盖审查、测试与交付流程**

一组面向 AI 编码助手的技能（skills）仓库，围绕“先写验收标准再证明”的工作流组织：intent 阶段写入并封存标准，build/prove/review/ship 各阶段按标准构建、验证、评审与合并，另有 /atelier 编排器将请求推进到已合并 PR。技能可安装进 Claude Code、Amp、Cursor 等 Agent Skills 兼容工具，通过 git clone 加符号链接同步安装，git pull 即升级。README 附各技能的评测数据（如评审召回率 71–75%）。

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

- 49 个技能按 workflow/quality/delivery/testing/design/analysis/authoring 分类
- 封存验收标准的工作流：intent 写入标准，Prove 只验证已封存条目
- /atelier 编排器：构建、评审、验证、门控合并并检查 main 流水线
- 每个技能经有/无对比评测筛选，README 给出具体指标

## 适用场景

- 给 Claude Code 等编码助手加装 PR 评审与验证技能
- 让 agent 按 PR 内封存的验收标准构建并证明改动
- 用 /atelier 把一个请求自动推进到合并完成的 PR

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L4: > Skills for coding agents, kept only where evals show they help.
> L18: The skills install into Claude Code, Amp, Cursor, Codex, Gemini CLI, Copilot, Windsurf, OpenCode, and any other Age

## 星数曲线

```mermaid
xychart-beta
    title "mthines/agent-skills 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-24", "2026-12-26"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-11-27 21 → 2026-12-26 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d6fb876fff8b` · [字段定义](../../DATASET.md)*
