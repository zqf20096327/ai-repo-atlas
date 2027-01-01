# bhurghundii/vibecheck.dev

⭐ 16 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bhurghundii/vibecheck.dev) · [官网](https://bhurghundii.com/vibecheck.dev/) · 个人维护

**自托管合并门禁：PR 作者须通过 AI 出题测试才能合并**

面向 GitHub PR 的自托管合并门禁服务：读取 diff 后由 AI 生成题目（每 15 行变更一道，固定一道高层问题），作者逐题作答，AI 评分器对照 diff 盲解读判定通过与否；通过则 `vibecheck/verdict` 状态转绿，否则阻止合并。部署方式为 Docker 容器加 Postgres 数据库，通过 GitHub Action 以 bearer token 与 FastAPI 服务通信，无需 GitHub App/OAuth/webhook。另提供 CLI 供本地练习，不触碰合并门禁。BYOK 模式，需自备 Anthropic API key 或自有 AWS 账户的 Bedrock。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按变更规模生成题目：每 15 行变更一道，锚定到 diff 具体片段
- AI 评分对照盲解读判定答案，错误可重试，答错后揭示答案
- 以 `vibecheck/verdict` commit status 集成分支保护，阻止不通过者合并
- 仅自托管：一条 Docker Compose 命令即可运行，无需安装 GitHub 应用

## 适用场景

- 在 AI 生成大量代码后，确保 PR 作者理解自己提交的改动
- 开源项目过滤无人真正阅读过的 AI 生成 PR
- 团队要求作者合并前展示对变更的基本理解，减轻评审负担

## 场景标签

 · 领域:开发者工具/代码评审

## 证据(README 行号)

> L34: 1. vibecheck reads the code change and generates a few questions about it. It then comments on the PR with a link t
> L36: 3. An AI grader marks each answer against the actual change. You can tune how much detail warrants a pass here.
> L62: - **No understanding? No merge.** The session passes once `PASSINGMARKS` screens are correct and fails as soon as t

## 星数曲线

```mermaid
xychart-beta
    title "bhurghundii/vibecheck.dev 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-03 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1b7f7bceda67` · [字段定义](../../DATASET.md)*
