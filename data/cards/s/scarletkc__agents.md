# scarletkc/agents

⭐ 234 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/scarletkc/agents) · 个人维护

**面向 Claude Code/Codex CLI 等 coding agent 的可复用技能集合**

以 SKILL.md 格式组织的技能仓库，收录十余个技能条目：委托 Antigravity/Codex/Devin/Grok 等 CLI 执行任务、范围受控的代码变更、worktree 分支与 PR 准备、图片水印、产品文案与 UX 文案审校等。安装方式为向 coding agent 发送提示词，或通过 GitHub CLI（gh skill install）与 skills CLI（npx skills add）按技能选择安装；附带打包脚本生成可上传的 ZIP，技能 CLI 捆绑共享任务运行时并可独立安装。License 为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 SKILL.md 格式技能，含多个外部 coding agent CLI 的委托技能
- 支持 gh skill install 与 npx skills add 两种安装器，可按技能与目标 agent 选择
- 提供打包脚本将技能打包为可上传 ZIP，evals 与构建产物被排除
- 技能共享运行时捆绑分发，测试套件校验副本一致性

## 适用场景

- 为 Claude Code 或 Codex CLI 扩充可复用技能
- 让主 agent 把有界任务委托给 Devin/Grok 等 CLI 并跟踪进度
- 给面向用户的文案与文档建立写作/审校规则技能

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3: Skills for AI coding agents: Claude Code, Codex CLI, and anything else that
> L12: ## Skills
> L14: Each summary is generated from the skill's own metadata. Open its `SKILL.md`

## 星数曲线

```mermaid
xychart-beta
    title "scarletkc/agents 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-15", "2026-12-19", "2026-12-20"]
    y-axis "stars" 227 --> 235
    line [228, 229, 230, 232, 233, 234, 234]
```

2026-11-21 228 → 2026-12-20 234（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c402a67be94a` · [字段定义](../../DATASET.md)*
