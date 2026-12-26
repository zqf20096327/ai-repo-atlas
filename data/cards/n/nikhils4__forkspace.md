# nikhils4/forkspace

⭐ 3 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nikhils4/forkspace) · [官网](https://forkspace-app.netlify.app) · 个人维护

**为 Claude Code agents 提供多画布并行工作区的开源编辑器**

面向使用 Claude Code 的开发者的开源工作区：在同一画布上并行运行多个 agent，以标签页与侧栏管理，按需注意状态排序；支持从任意历史步骤分出分支（代码随 git worktree 分支）、实时查看 diff、行级评论回传给 agent，以及手机端审批。内置 PR 前审查工具、对抗性审查子 agent、团队模式流程与代码库讲解。需 Node 20+、git 与 Anthropic API key，仅支持 macOS/Linux，以 API key 登录，不使用 Claude.ai 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行运行，按 needs you/failed/ready 等状态排序侧栏
- 任意步骤分支：每个分支在独立 git worktree 中运行，Keep 才提交
- 内置 PR 前审查与对抗性审查子 agent，可自定义子 agent
- Team mode 六步流程：brief 审批、构建、检查、挑战、修复

## 适用场景

- 并行管理多个 Claude Code agent 的编码任务
- 从某一步分支尝试不同实现思路再择优保留
- 推送或开 PR 前用内置审查与对抗 agent 验证改动
- 用手机审批 agent 的请求与产出

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open source workspace for Claude Code. Run many agents side by side, see at a glance which one needs you, branch 
> L33: Forkspace is a third party app, so it signs in with an API key. Anthropic asks third party apps not to use Claude.a

## 星数曲线

```mermaid
xychart-beta
    title "nikhils4/forkspace 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `0980a8ed6ea4` · [字段定义](../../DATASET.md)*
