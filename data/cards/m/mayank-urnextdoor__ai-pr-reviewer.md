# mayank-urnextdoor/ai-pr-reviewer

⭐ 3 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/mayank-urnextdoor/ai-pr-reviewer) · 个人维护

**GitHub Action：用 Claude 审查 PR 并发内联评论**

一个 GitHub Action，在 pull_request 事件触发时读取 diff 并调用 Anthropic Claude API 生成结构化审查结果，以 GitHub review 形式发布：变更行上的内联评论、可一键采纳的修复建议块和一个随推送更新的总结评论。内置 diff 行校验、指纹去重、token/条数/严重度上限等成本与噪声控制，不执行 PR 代码、无需 checkout。当前状态为 v1 early，尚未有完整真实 API 运行记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 所有 finding 与 diff 可评论行核对后才发布，越界行被丢弃
- 隐藏指纹去重，重复推送不重发相同评论，总结评论原地编辑
- severity_threshold/max_comments/max_chunks 等参数限制噪声与花费
- 通过 GitHub API 读取 diff，不 checkout、不执行不受信代码

## 适用场景

- CI 中为每个 pull request 自动生成内联代码审查评论
- 限制 AI 审查花费与评论数量后接入团队工作流
- 以 dry_run 模式先在 job summary 中试看审查结果
- 对高严重度 finding 配置 fail_on 阻断步骤

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: A GitHub Action (repository `ai-pr-reviewer`) that reviews pull requests with Claude and posts the results as a norm
> L74: |`model`|`claude-sonnet-5-5`|Claude model ID.|

## 星数曲线

```mermaid
xychart-beta
    title "mayank-urnextdoor/ai-pr-reviewer 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c41e95407a13` · [字段定义](../../DATASET.md)*
