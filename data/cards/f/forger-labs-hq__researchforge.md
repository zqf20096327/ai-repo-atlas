# forger-labs-hq/researchforge

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/forger-labs-hq/researchforge) · [官网](https://www.researchforgehq.com/) · 组织维护

**过夜自动跑 ML 实验的 agent：只保留超过基线的改动**

面向研究者与 Kaggle 选手的自动化实验工具：睡前给出竞赛 URL 或仓库，它按轮次提出改动、在选定算力上运行并与冻结基线比较，保留真实提升并拒绝退化改动；提交 Kaggle 前必须经用户批准。可由 Claude Code / Cursor 插件驱动，也可纯终端用 API key 或本地模型；支持每小时跟踪竞赛公共 notebook、ntfy 手机通知与本地 dashboard。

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

- 实验以 git worktree 隔离运行，冻结基线对比，保留/拒绝并给出原因
- 每小时抓取 Kaggle 公共 notebook 并将其转为后续实验轮次
- 提交前经手机或 dashboard 审批，检查每日提交限额
- 契约文件 researchforge.yaml 定义指标、硬性限制与受保护文件

## 适用场景

- 睡前挂机参加 Kaggle 竞赛并跟踪排行榜
- 通宵迭代仓库模型的指标（F1/时延等）
- 早晨收到摘要并一键提交或导出获胜分支

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L105: |**One-time setup**|`researchforge claude install --user`|`researchforge cursor install --user`|an API key: `expor
> L106: |**Who proposes experiments**|Claude, in your chat|Cursor's agent, in your chat|the API model, or your local model
> L92: |**Every round**|The AI proposes one change → it runs on your chosen GPU, or in an isolated copy of your repo → it'

## 星数曲线

```mermaid
xychart-beta
    title "forger-labs-hq/researchforge 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 11 --> 21
    line [12, 13, 16, 17, 18, 20, 20]
```

2026-12-03 12 → 2027-01-02 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1e62b55739d9` · [字段定义](../../DATASET.md)*
