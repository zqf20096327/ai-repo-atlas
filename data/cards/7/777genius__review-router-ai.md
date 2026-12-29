# 777genius/review-router-ai

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/777genius/review-router-ai) · [官网](https://reviewrouter.org) · 组织维护

**在 CI/CD 中运行 AI 代码评审的 GitHub/GitLab 工具**

基于 OpenCodeReview 评审管线的 GitHub PR AI 代码评审工具：在 GitHub Actions 中运行，产出按严重程度评级、定位到具体行的内联评审意见与合并/安全风险指标；支持多模型并行评审并要求一致后发布、版本化 Markdown 评审技能、Hindsight 团队记忆、远程 MCP 工具接入，以及集中管理仓库、AI 账户与评审策略的仪表盘（含 token/成本统计）。提供托管服务与 Docker Compose 自托管安装，使用用户自己的 AI 订阅或 API key。Git 平台覆盖仅 GitHub 与 GitLab。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型并行评审并要求一致后发布内联意见
- Hindsight 团队记忆与版本化 SKILL.md 评审技能
- 仪表盘管理仓库、AI 账户、评审策略与成本统计
- 托管服务或 Docker Compose 自托管两种部署方式

## 适用场景

- 在 GitHub/GitLab PR 中自动生成内联代码评审意见
- 用团队自有 Claude/OpenAI 等订阅账号跑 CI 评审
- 组织级统一配置必选检查与评审策略
- 跟踪各仓库评审发现、token 消耗与成本趋势

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: AI code review for GitHub pull requests, powered by OpenCodeReview.
> L89: - **Inline code review.** Severity-rated, line-specific findings and summaries
> L27: platform.** ReviewRouter combines OpenCodeReview's deterministic review pipeline

## 星数曲线

```mermaid
xychart-beta
    title "777genius/review-router-ai 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-14", "2026-12-23", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 13, 15, 15]
```

2026-11-30 10 → 2026-12-29 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `97b3b1d6d993` · [字段定义](../../DATASET.md)*
