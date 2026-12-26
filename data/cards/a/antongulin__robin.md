# antongulin/robin

⭐ 79 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/antongulin/robin) · [官网](https://www.robinreview.dev) · 个人维护

**以 GitHub Action 形式为每个 PR 提供免费 AI 代码评审**

Robin 以可复用 GitHub Action 运行在用户自己的仓库中，不依赖外部评审 SaaS。打开 PR 或评论 /robin 时触发评审，生成摘要与逐行内联评论，并附一键建议修复。默认启用仓库工具模式，模型可读取调用方、类型与测试；设 agent-mode: off 则仅审 diff。密钥采用 BYOK，通过 GitHub Secrets 配置 OpenRouter 等提供方（含免费选项）。提供 npx 安装器生成工作流文件并为本地编码代理安装配套 skill，支持自托管 runner 与 LLM 用量报告。数据会发送至所配置的 AI 提供方。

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

- PR 打开或评论 /robin 时触发评审，输出摘要、内联评论与一键建议修复
- BYOK 架构：自带 API key，工作流运行在用户仓库内，无订阅无配额
- 默认工具模式可读取仓库上下文，agent-mode: off 切换为仅 diff 评审
- LLM 用量报告以 JSON output 与本地账本形式暴露

## 适用场景

- 个人开发者为自己的 PR 获取第二双眼睛式评审
- 评审 AI 编码助手生成的代码改动
- 在 CI 中按需触发（/robin）或每次 push 自动评审代码
- 用 OpenRouter 免费档在零模型成本下运行评审

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Working on your own? Robin gives you a second pair of eyes on the code you or your coding assistant want to merge. W
> L24: You are **not** signing up for a separate review bot service. The workflow runs in your repo and calls the AI URL y
> L33: npx robin-review

## 星数曲线

```mermaid
xychart-beta
    title "antongulin/robin 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 59 --> 80
    line [60, 63, 65, 66, 67, 71, 72, 73, 74, 76, 78, 79, 79]
```

2026-11-27 60 → 2026-12-26 79（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0db2a993b365` · [字段定义](../../DATASET.md)*
