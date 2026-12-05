# edgehero/pi-dispatch

⭐ 203 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在后台并行运行多个 AI 编码 agent 的自托管调度器**

pi-dispatch 围绕 pi 编码 agent 构建：将单个交互式 agent 的工作方式扩展为后台并行的多个 agent，按任务类型分三档介入程度（在环/近环/离环）。每个任务运行在用后即弃的 Docker/Podman 容器中，执行前检查花费上限，结果在单一网页控制台实时展示；GitHub/GitLab 项目上默认止步于提议变更，由人决定是否合入。通过 npm 安装，需要 Node.js 22.19+、常开机器与 AI provider 密钥或订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务在密封的一次性容器中运行，可设花费上限
- 三档介入模式：在环跟随、近环问答、离环由第二 agent 复审
- 触发规则支持定时、issue 标签、评论等方式自动启动任务
- 自带网页控制台，实时展示所有任务状态与花费

## 适用场景

- 夜间定时让 agent 清理代码或修复带标签的 issue
- 让 agent 回答 issue 评论并提交提议变更供人审核
- 在自有服务器上同时看管多个编码 agent 的运行与花费

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L19: a sealed box that is thrown away afterwards, stops at the spending limit you set, and shows up live on one web page
> L24: It is free and open source. You pay your AI provider for what the agent uses, or use a subscription you already hav

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 186 --> 204
    line [189, 187, 195, 196, 197, 196, 197, 198, 199, 200, 201, 202, 203]
```

2026-11-02 189 → 2026-12-05 203（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f8d57c201105` · [字段定义](../../DATASET.md)*
