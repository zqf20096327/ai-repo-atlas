# bottomless/agent-duel

⭐ 115 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/bottomless/agent-duel) · [官网](https://agentduel.com) · 组织维护

**本地运行编程 agent 对战、投票并产出到仓库的桌面应用**

Electron 桌面应用，让用户用同一 prompt 让两个随机抽取的编程 agent 在各自仓库副本上独立完成同一任务，匿名对比代码差异与预览后投票，选中结果可应用到本地仓库并计入公开排行榜。执行全部留在本地（daemon + Arena 运行时 + SQLite 历史），模型调用经官方版走 Agent Duel 云服务到 OpenRouter，BYOK 构建或本地开发则直连自己的 OpenRouter key。提供 macOS/Windows/Linux 安装包，源码基于 Paseo 与 vendored OpenCode fork，AGPL-3.0-or-later。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 prompt 下两个 agent 并行开发、匿名盲投票
- 投票后保留获胜结果并应用到本地仓库
- 执行留在本地，历史存 SQLite，免费推理包含在内
- 官方版云调用经 OpenRouter，BYOK 构建用自有 key

## 适用场景

- 对多个编程 agent 做盲测对比并选出更好的实现
- 投票保留获胜 agent 的代码继续开发
- 为公开排行榜贡献对 agent 的评价

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  A desktop app for head-to-head coding agent battles, with single-agent mode and free inference. Pick the winning ag
> L23: **2. Two models, drawn at random.** Both get the same prompt, tools and system prompt, and each works in its own co

## 星数曲线

```mermaid
xychart-beta
    title "bottomless/agent-duel 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 67 --> 119
    line [71, 74, 78, 87, 90, 96, 97, 100, 101, 102, 104, 105, 107, 112, 114, 115]
```

2026-11-24 71 → 2026-12-23 115（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b25e5fb5dfee` · [字段定义](../../DATASET.md)*
