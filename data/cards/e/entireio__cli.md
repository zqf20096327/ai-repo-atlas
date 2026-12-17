# entireio/cli

⭐ 5,418 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/entireio/cli) · [官网](https://entire.io) · 组织维护

**面向 agent 协作开发的 Git 托管平台 CLI：捕获并索引 AI agent 会话**

Entire CLI 是 Entire 平台（entire.com）的终端入口：提供分布式 Git 托管与 GitHub 仓库镜像，通过 git hooks 捕获 agent 会话生成 checkpoint，以 `Entire-Checkpoint` trailer 关联到提交，存储为独立 Git refs；Trail 功能以评估 agent 在每次 push 时打分并给出 findings，替代纯 diff 审查。支持混合（语义+关键词）检索会话与提交，兼容 Claude Code、Codex、Cursor 等多种 agent。会话记录默认推送到你的 Git remote，公开仓库任何人可读；提供 secret 事后掩除（best effort）。MIT 许可，需系统已装 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 git hooks 将 agent 会话捕获为 checkpoint 并按提交索引
- 混合语义+关键词检索 checkpoints、commits 与 sessions
- Trail 评估 agent（风险/安全/漂移等预设）逐次 push 打分
- 多区域集群 Git 托管，支持 GitHub 镜像与数据驻留设置

## 适用场景

- 为团队保留代码由哪个 agent 如何写成的可检索记录
- 在推送时让评估 agent 自动审查变更并产出 findings
- 在多集群托管 Git 仓库并镜像 GitHub 保持权限与分支保护

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Entire is a Git forge built for agent–human collaboration. This CLI is how you and your agents use Entire from the t
> L106: `entire enable` connects your agents and installs Entire's git hooks, keeping any hooks you already have. Use your

## 星数曲线

```mermaid
xychart-beta
    title "entireio/cli 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5335 --> 5425
    line [5342, 5344, 5349, 5353, 5354, 5351, 5352, 5354, 5357, 5362, 5363, 5368, 5373, 5377, 5380, 5384, 5383, 5390, 5394, 5400, 5409, 5411, 5412, 5415, 5414, 5418]
```

2026-11-18 5,342 → 2026-12-17 5,418（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `82fce0741185` · [字段定义](../../DATASET.md)*
