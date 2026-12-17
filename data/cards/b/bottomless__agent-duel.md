# bottomless/agent-duel

⭐ 107 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/bottomless/agent-duel) · [官网](https://agentduel.com) · 个人维护

**让开发者在桌面端对比两个编码 agent 输出并投票的评测应用**

Electron 桌面应用：用户提交一个编码任务，系统随机抽取两个模型，各自在仓库副本上以相同工具与系统提示运行；用户在模型名公布前阅读差异摘要、查看文件改动并预览各版本，投票保留其中一个结果（或平局），保留结果可应用到本地仓库。投票数据汇入公开排行榜。官方下载版推理经 Agent Duel 云服务转发至 OpenRouter，也提供自带 API key 的 BYOK 构建；执行均在本地进行，历史记录存于本地 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 盲测对比：先投票后公布模型名，随机分配 A/B 侧
- 同提示、同工具、同系统提示在各自仓库副本上运行
- 保留胜出 agent 的结果并应用到本地仓库
- 提供 macOS/Windows/Linux 安装包，官方版推理免费包含

## 适用场景

- 用同一编码任务对比两个模型的实际产出
- 为编码 agent 盲测投票并贡献排行榜数据
- 选中美观代码版本后直接续用到自己仓库

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  A desktop app for head-to-head coding agent battles, with single-agent mode and free inference. Pick the winning ag
> L23: **2. Two models, drawn at random.** Both get the same prompt, tools and system prompt, and each works in its own co
> L43: The shipped product is the Electron desktop app. `packages/app` can run in a

## 星数曲线

```mermaid
xychart-beta
    title "bottomless/agent-duel 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 57 --> 111
    line [61, 65, 69, 70, 71, 74, 78, 87, 90, 96, 97, 100, 101, 102, 104, 105, 107, 107]
```

2026-11-18 61 → 2026-12-17 107（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7339af0d3715` · [字段定义](../../DATASET.md)*
