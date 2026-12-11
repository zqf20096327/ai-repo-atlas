# TDSchreur/jidoka

⭐ 4 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/TDSchreur/jidoka) · 个人维护

**给开发者的 AI 编码代理工作流工具：从想法到已评审的 PR**

用 Rust 编写的 CLI 工具，将 Claude Code、Codex 或 GitHub Copilot 等编码代理组织进 Define→Build→Check→Finish 的工作流：为代理安装工作流技能（skills）、为每次运行分配独立 git worktree、提供本地仪表盘展示运行状态与待人工决策项。每次运行产出 PR 并等待 CI 通过；三种工作流模式（full/balanced/fast）对应不同风险级别，Check 阶段的评审发现可触发 Rework。支持 GitHub 与 Azure DevOps 的 PR 操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种工作流模式（/jidoka-full、/jidoka-balanced、/jidoka-fast）按任务风险选择流程
- 每次运行使用独立 git worktree，本地仪表盘展示运行状态与待办决策
- 约 19 个可独立调用的技能：代码评审、安全扫描、兼容性检查、TDD、跨仓库变更等
- 记录 token 用量并按 API 牌价估算成本

## 适用场景

- 让编码代理按固定流程完成从规格到 PR 的开发任务
- 本地仪表盘跟踪多个代理运行并及时介入需人工决策的运行
- 用技能独立执行安全评审、PR 评审或跨仓库变更
- 统计代理运行的 token 消耗与估算成本

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **The AI software factory.** Jidoka takes a piece of work from idea to a reviewed pull request, using coding agents 
> L9: Every run follows the same line: **Define → Build → Check → Finish**. Jidoka gives your agent the workflow as skills

## 星数曲线

```mermaid
xychart-beta
    title "TDSchreur/jidoka 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `34ec4efe0cc0` · [字段定义](../../DATASET.md)*
