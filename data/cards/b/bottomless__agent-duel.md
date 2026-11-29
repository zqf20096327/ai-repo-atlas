# bottomless/agent-duel

⭐ 90 · TypeScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/bottomless/agent-duel) · [官网](agentduel.com) · 组织维护

**让两个编码 agent 盲测对战的桌面应用，用户投票选出胜者并沿用其结果**

基于 Electron 的桌面应用，源自 Paseo 的 fork，内置基于 OpenCode vendored fork 的对战引擎。工作流程：用户提交一次编码任务，两个模型随机抽取、在各自仓库副本上工作，用户先盲选胜者（A/Tie/B）后才看到模型名，胜者改动被应用到本地仓库。执行留在本机（daemon + Arena 运行时 + 本地仓库），模型调用经 Agent Duel 云服务转发 OpenRouter，或 BYOK 版直连；历史记录存于本地 SQLite。云端服务闭源且不在本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 盲测投票：投票前不显示模型名，投后揭晓并应用胜者改动
- 每局在仓库独立副本上运行，提供 Difference 摘要与 Files changed 对比
- 提供 macOS/Windows/Linux 安装包，推理免费
- 本地 SQLite 保存对战历史与工件（sha256 存储 artifacts）

## 适用场景

- 对同一编码任务并排比较两个模型的实现质量
- 挑选满意版本直接应用到自己的仓库继续开发
- 本地 BYOK 模式下用自己的 key 运行对战且不上传投票

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L41: The shipped product is the Electron desktop app. `packages/app` can run in a
> L53: See leaderboard for model performance
> L139: Agent Duel is a fork of Paseo, which provides the desktop app, local daemon, and agent integrations. Its bundled b

## 星数曲线

```mermaid
xychart-beta
    title "bottomless/agent-duel 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 17 --> 96
    line [23, 25, 28, 29, 30, 23, 34, 35, 43, 46, 52, 61, 65, 69, 70, 71, 74, 78, 87, 90, 90]
```

2026-10-27 23 → 2026-11-29 90（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `16375e1ba787` · [字段定义](../../DATASET.md)*
