# skills-lock/skil-lock

⭐ 10 · Go · Apache-2.0 · 推送 2026-09-23 · [GitHub](https://github.com/skills-lock/skil-lock) · [官网](https://github.com/skills-lock/skil-lock) · 组织维护

**给 AI Agent Skill 做行为锁定与 PR 漂移审查的 CI 安全工具**

面向在仓库中使用 Claude Code / Codex Skill 的开发团队：CLI 静态解析 SKILL.md，提取 shell 命令、网络 URL、文件读写、允许工具等能力面，写入可提交的 skills.lock 基线；每次 PR 由 GitHub Action 重新扫描、生成能力差异评论，并按策略在人工粘贴审批前阻止漂移，审批记录留存在 git 中作为审计轨迹。另支持 SARIF v2.1.0 输出接入 GitHub Code Scanning。限制：v0.1 仅支持 Claude Code 与 Codex 两种运行时，Cursor/Copilot/Windsurf 为计划项；采用静态字面提取，不覆盖全部动态行为。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 解析 SKILL.md 生成 shell/网络/文件路径等结构化能力集并做集合级 diff
- skills.lock 提交基线 + PR 评论展示具体行为变化并 BLOCK 漂移
- 粘贴式审批文件含 reviewer/reason/timestamp，作为 git 审计轨迹
- 支持 SARIF 输出接入 GitHub Code Scanning

## 适用场景

- 团队仓库中锁定已审批的 Agent Skill 行为基线
- 在 CI 中拦截 Skill 偷偷新增 shell 命令或外联域名
- 审计一个仓库里所有 Skill 的能力分布

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **`package-lock` + Dependabot + PR security review - for your AI Skills.**
> L7: `skil-lock` pins the *capability surface* - the shell commands, network hosts, and file paths each Claude Code and C
> L7: `skil-lock` pins the *capability surface* - the shell commands, network hosts, and file paths each Claude Code and C

## 星数曲线

```mermaid
xychart-beta
    title "skills-lock/skil-lock 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8d0ec69156eb` · [字段定义](../../DATASET.md)*
