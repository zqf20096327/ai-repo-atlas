# antongulin/robin

⭐ 79 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/antongulin/robin) · [官网](https://www.robinreview.dev) · 个人维护

**给个人开发者的免费 AI PR 代码审查 GitHub Action**

以 GitHub Action 形式运行的代码审查机器人：PR 打开或评论 /robin 时触发，输出摘要与行内评论，可带一键修复建议；默认启用仓库工具读取（callers/types/tests），可显式关闭为 diff-only。采用 BYOK 模式——在仓库内运行并调用用户自配的 LLM 端点，无订阅与按席费用；通过 npx 安装器生成 workflow 文件并为本地编码 agent 安装 companion skill，提供 token 用量报告与自托管 runner 支持。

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

- PR 触发的行内评论审查与 /robin 手动重审
- BYOK：workflow 调用用户自配的 LLM URL，无独立服务注册
- 默认 agent-mode 可读取仓库文件，agent-mode: off 保持 diff-only
- LLM 用量报告以 JSON 输出供下游 job 读取

## 适用场景

- 个人项目每个 PR 自动获得 AI 代码审查
- 用 OpenRouter 免费档零模型费用跑审查
- 自托管 runner 上离线执行审查流程

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Working on your own? Robin gives you a second pair of eyes on the code you or your coding assistant want to merge. W
> L24: You are **not** signing up for a separate review bot service. The workflow runs in your repo and calls the AI URL y

## 星数曲线

```mermaid
xychart-beta
    title "antongulin/robin 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 54 --> 81
    line [56, 58, 60, 63, 65, 66, 67, 71, 72, 73, 74, 76, 78, 79]
```

2026-11-24 56 → 2026-12-23 79（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c0fd41fd6a91` · [字段定义](../../DATASET.md)*
