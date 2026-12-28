# bottomless/agent-duel

⭐ 118 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/bottomless/agent-duel) · [官网](https://agentduel.com) · 组织维护

**给开发者的编码 Agent 对战评测桌面应用**

Electron 桌面应用：用户提交一个编码任务，两个随机抽取的模型在本地仓库副本上各自完成，用户在模型名揭晓前盲选胜者或平局，选中的结果应用到自己的仓库；投票进入公开排行榜。官方版经其云服务与 OpenRouter 调用模型，另有 BYOK 构建直接用用户自己的 key；执行留在本机，历史记录存于本地 SQLite。提供 macOS/Windows/Linux 安装包，开发需 Node.js 22、Bun 与 OpenRouter key。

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

- 同题盲测两模型并在揭晓前投票，胜者结果可续用到本机仓库
- 单 Agent 模式与免费推理（官方版推理包含在内）
- 执行留在本机：本地 daemon + Arena 运行时操作本地仓库
- 投票喂给公开排行榜，模型性能数据可查

## 适用场景

- 盲测两个编码 Agent 在同一任务上的产出并挑选胜者
- 用胜出的代码版本直接继续自己的仓库工作
- 查看公开排行榜了解当前支持的模型表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  A desktop app for head-to-head coding agent battles, with single-agent mode and free inference. Pick the winning ag
> L61:  On your machine: Electron UI, then the local daemon, then the local Arena runtime, then local repositories and age
> L143: Agent Duel adds blinded coding-agent battles, side-by-side comparison, and voting that carries the selected result

## 星数曲线

```mermaid
xychart-beta
    title "bottomless/agent-duel 星数(近 15 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 88 --> 120
    line [90, 96, 97, 100, 101, 102, 104, 105, 107, 112, 114, 115, 117, 118, 118]
```

2026-11-29 90 → 2026-12-28 118（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d8bca2558314` · [字段定义](../../DATASET.md)*
