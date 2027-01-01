# gfargo/coco

⭐ 15 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gfargo/coco) · [官网](https://coco.griffen.codes) · 个人维护

**开发者的 AI Git CLI：生成提交信息、审查、PR 与终端工作站**

以 npm 包 git-coco 发布的命令行 Git 助手：从暂存 diff 生成符合 Conventional Commits 的提交信息，支持将大 diff 拆分为多组提交、生成 changelog、AI 代码审查（含 CI severity 门控）、创建 PR，并通过 coco agent（versioned JSON/stdin）与本地 MCP 服务器（四个只读工具）向编码 agent 开放同一生成引擎。coco ui 提供含 16 个视图的键盘驱动终端工作站。开箱支持七个 provider（含完全本地的 Ollama），适配 GitHub、GitLab、Bitbucket 及 Gitea/Forgejo/Codeberg，提供 git hooks 与 pre-commit 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从暂存 diff 生成提交信息，--split 可拆分为多组逻辑提交
- coco agent 与本地 stdio MCP 服务器暴露 versioned JSON 与四个只读生成工具
- 开箱支持七个 provider，可经 Ollama 完全离线运行
- 提供复合 GitHub Action 在 CI 中运行审查并以 severity 门控

## 适用场景

- 为暂存改动生成符合规范的提交信息
- 在 CI 中对 PR 做带严重级别门控的 AI 审查
- 从编码 agent/IDE 调用结构化的提交草稿与审查接口
- 在终端用单一界面浏览历史、diff、分支与 PR

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: **AI commits, changelogs, code review, PR creation, a structured agent/MCP API, and a full keyboard-driven git work
> L147: Seven providers out of the box — **OpenAI**, **Anthropic**, **Google Gemini**, **Mistral**, **Azure OpenAI**, **AW

## 星数曲线

```mermaid
xychart-beta
    title "gfargo/coco 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `66ab0caa5758` · [字段定义](../../DATASET.md)*
