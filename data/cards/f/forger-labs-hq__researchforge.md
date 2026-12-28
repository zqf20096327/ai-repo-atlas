# forger-labs-hq/researchforge

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/forger-labs-hq/researchforge) · [官网](https://www.researchforgehq.com/) · 组织维护

**过夜自动跑 ML 实验的研究代理：只保留击败基线的改动**

以 Claude Code/Cursor 插件或纯终端 CLI 形式运行的自动化实验工具：用户给出 Kaggle 竞赛或自己的仓库，AI 提出实验改动，在隔离 git worktree 中运行并与冻结基线对比，仅保留真正提升的改动；Kaggle 模式每小时跟踪公开 notebook 排名并在此基础上继续实验，任何提交/合并都需用户批准。驱动方式可选 Claude 订阅、Cursor、API key 或本地 Ollama 模型；提供 localhost 仪表盘与 ntfy 手机通知。需 Python 3.12+ 和 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结基线 + 隔离 git worktree 逐轮对比，仅保留击败基线的改动
- 每小时跟踪 Kaggle 公开 notebook 排名并自动采纳为实验轮次
- 所有提交/合并前需用户批准，支持仪表盘与 ntfy 手机审批
- 驱动后端可选 Claude 订阅、Cursor、API key 或本地 Ollama 模型

## 适用场景

- 睡前给一个 Kaggle 竞赛让它整夜追赶榜单并实验
- 对自己的仓库自动提出并验证改进指标（如 F1、延迟）的改动
- 早晨收到简报后一键批准提交或合并获胜分支

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15:  Give it a Kaggle competition or your repository before bed. On Kaggle it keeps your score current: every hour it f
> L105: |**One-time setup**|`researchforge claude install --user`|`researchforge cursor install --user`|an API key: `expor

## 星数曲线

```mermaid
xychart-beta
    title "forger-labs-hq/researchforge 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11 --> 19
    line [12, 13, 16, 17, 18, 18]
```

2026-11-29 12 → 2026-12-28 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4e0dfb094424` · [字段定义](../../DATASET.md)*
