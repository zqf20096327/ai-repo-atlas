# antongulin/robin

⭐ 78 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/antongulin/robin) · [官网](https://www.robinreview.dev) · 个人维护

**以 GitHub Action 形式为 PR 提供免费 AI 代码评审的机器人**

以可复用 GitHub Workflow 形式运行的代码评审机器人：PR 打开或评论 /robin 时触发，调用用户自备的 LLM API key，在 PR 上发布摘要与行内评论，可附一键修复建议。默认 agent 模式下模型可通过工具读取调用者、类型与测试，快照经 GitHub API 获取、不执行 PR 代码，工具失败时回退到 diff-only。支持 OpenRouter 免费模型及 OpenAI、Groq、Ollama 等 provider，可运行在 GitHub 托管或自托管 runner，输出 LLM 用量报告。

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

- PR 打开或评论 /robin 触发评审，附行内评论与一键修复建议
- BYOK 接入任意 OpenAI 兼容端点，OpenRouter free 路由 $0
- agent 模式读取仓库上下文，工具失败自动回退 diff-only
- npx robin-review 或 curl 脚本一键安装，幂等可重复运行

## 适用场景

- 给开源或私有仓库的每个 PR 自动跑 AI 代码评审
- 不想为 SaaS 评审机器人按席位付费、自带 API key 自建
- 在自托管 runner（Mac mini/家庭服务器）上运行评审流程

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Free AI code reviews for every pull request. You bring an API key; Robin reviews show up like a teammate left commen
> L31: - Reviews with repository tools by default, so tool-capable models can check callers, types and tests; explicit `ag
> L36: You are **not** signing up for a separate review bot service. The workflow runs in your repo and calls the AI URL y

## 星数曲线

```mermaid
xychart-beta
    title "antongulin/robin 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 54 --> 80
    line [56, 58, 60, 63, 65, 66, 67, 71, 72, 73, 74, 76, 78, 78]
```

2026-11-23 56 → 2026-12-22 78（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `067728d203d4` · [字段定义](../../DATASET.md)*
