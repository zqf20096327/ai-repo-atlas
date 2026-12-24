# bottomless/agent-duel

⭐ 117 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/bottomless/agent-duel) · [官网](https://agentduel.com) · 个人维护

**让开发者对战评测编码 agent 并投票排名的桌面应用**

Electron 桌面应用，让用户用同一个提示词驱动两个随机抽取的模型，各自在自己的仓库副本上完成编码任务；用户在模型匿名状态下对比差异摘要、文件改动与预览结果并投票，投票后公布模型身份，胜者结果可应用到仓库。投票数据汇入公开排行榜。执行留在本地（本地 daemon 与 Arena 运行时），官方下载版的模型调用经其闭源云服务走 OpenRouter，另有 BYOK 构建直接使用用户自己的 OpenRouter key。产品是 Paseo 的 fork，内含基于 vendored OpenCode fork 的对战引擎。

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

- 双模型盲测对战：同提示、同工具、随机分配 A/B 侧
- 投票后才公布模型身份，投票汇入公开排行榜
- 执行在本地仓库副本，历史记录存于本地 SQLite
- 支持 BYOK 模式，直接使用用户自己的 OpenRouter key

## 适用场景

- 用同一编码任务对比两个模型/agent 的产出
- 挑选胜出 agent 的结果并应用到自己的仓库
- 为公开排行榜贡献投票数据
- 本地开发环境用自备 key 运行对战

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: **2. Two models, drawn at random.** Both get the same prompt, tools and system prompt, and each works in its own co
> L141: Agent Duel is a fork of Paseo, which provides the desktop app, local daemon, and agent integrations. Its bundled b
> L143: Agent Duel adds blinded coding-agent battles, side-by-side comparison, and voting that carries the selected result

## 星数曲线

```mermaid
xychart-beta
    title "bottomless/agent-duel 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 70 --> 119
    line [74, 78, 87, 90, 96, 97, 100, 101, 102, 104, 105, 107, 112, 114, 115, 115]
```

2026-11-25 74 → 2026-12-24 115（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7790c5c3331a` · [字段定义](../../DATASET.md)*
