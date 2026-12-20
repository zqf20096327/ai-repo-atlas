# DGouron/review-flow

⭐ 48 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/DGouron/review-flow) · [官网](https://dgouron.github.io/review-flow) · 个人维护

**AI 代码审查服务：自动审查 GitLab MR 与 GitHub PR 并给出裁决**

通过 webhook 驱动的自动化 AI 代码审查工具：PR/MR 被指派审查人后进入队列，在隔离 worktree 中检出，由 Claude Code 执行审查并在线程中发布结论，每次推送后进行迭代式跟进审查。提供实时仪表盘（审查队列、3D 回放、团队统计）、多 agent 审计（自建 agent 或 7 角色听证）、去重智能队列、按维度 A–E 评级与 ready/changes 裁决机制。通过 npm 全局安装，支持 macOS/Windows/Linux，OAuth 登录无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- webhook 触发的自动化审查流水线，每次 push 后跟进复审
- 多 agent 审计：自建 agent 或 7 角色编排听证
- 实时仪表盘：队列分诊、KPI 统计、评级分布与趋势
- 按维度 A–E 评级并输出 ready/changes 裁决，支持 qualityThreshold 阻断

## 适用场景

- 为 GitLab MR 和 GitHub PR 自动指派 AI 审查人
- 管理 100+ PR 的审查队列与 SLA
- 跟踪团队的瓶颈、复发性缺陷与知识孤岛

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Assign a reviewer, get a verdict.** Reviewflow reviews your GitLab merge requests and GitHub pull requests with Cl
> L58: |**AI engine**|Reviews run on Anthropic (Claude Code). OpenAI, Google Gemini and local Ollama can be selected and h

## 星数曲线

```mermaid
xychart-beta
    title "DGouron/review-flow 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-20"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 46, 47, 48, 48]
```

2026-11-21 44 → 2026-12-20 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0657d4b01057` · [字段定义](../../DATASET.md)*
