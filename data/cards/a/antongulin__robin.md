# antongulin/robin

⭐ 79 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/antongulin/robin) · [官网](https://www.robinreview.dev) · 个人维护

**GitHub Action 形式的 PR AI 代码审查工具：自带 key、无配额**

以可复用 GitHub Workflow/Action 形式安装到用户仓库，在开 PR 或收到 /robin 评论时调用用户配置的 LLM 端点生成审查：输出 PR 摘要与逐行内联评论，附一键修复建议。默认 agent 模式下模型可通过仓库工具读取调用方、类型与测试；`agent-mode: off` 保持仅 diff 审查。支持 OpenRouter 免费档起步，提供 LLM token 用量报告与自托管 runner 配置。需 GitHub 仓库与 Node.js（或 curl 安装脚本）。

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

- npx robin-review 一条命令生成 workflow 并为本地编码 agent 安装配套 skill
- BYOK 模式：无订阅、无按席位费用，OpenRouter free 档可用
- 默认工具化审查（读取调用方/类型/测试），可切 diff-only 模式
- Actions 汇总页提供 prompt/completion/缓存 token 用量报告

## 适用场景

- 给个人项目的每个 PR 自动加一道 AI 审查
- 团队在 CI 中以自有 API key 控制审查成本与模型选择
- 用自托管 runner 在本地机器上运行审查任务

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L24: You are **not** signing up for a separate review bot service. The workflow runs in your repo and calls the AI URL y
> L65: - **Data:** Robin sends the pull request's changes to the AI provider you configure. By default the model can also 

## 星数曲线

```mermaid
xychart-beta
    title "antongulin/robin 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 59 --> 80
    line [60, 63, 65, 66, 67, 71, 72, 73, 74, 76, 78, 79, 79]
```

2026-11-26 60 → 2026-12-25 79（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `64622ffa2a60` · [字段定义](../../DATASET.md)*
