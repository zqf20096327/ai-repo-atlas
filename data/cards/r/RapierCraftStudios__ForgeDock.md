# RapierCraftStudios/ForgeDock

⭐ 116 · JavaScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/RapierCraftStudios/ForgeDock) · [官网](https://rapiercraftstudios.github.io/ForgeDock/) · 组织维护

**用 Claude Code 把 GitHub issue 自主变成已合并 PR 的流水线**

ForgeDock 是一个编排层：每条 GitHub issue 进入一个 lane，由 builder 写改动、确定性检查（测试/lint/CI）、独立 review、最后合并，多个 lane 可并行；全部状态以结构化评论和标签记录在 GitHub 上，作为共享记忆支持事后审计与断点恢复。运行时基于 Claude Code，OpenCode 有对等支持但有限制；需 GitHub CLI 与 Node.js ≥18，费用走用户自己的 Claude 账户。另提供只读的 `forgedock audit`，可在任意仓库统计 agent 自生成比率 m 等指标。核心为 AGPL-3.0，专有使用需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue 进、PR 出：一条 lane 覆盖 build/check/review/merge 四步
- GitHub 作为唯一记录：状态、遥测可在 GitHub 上事后审计并恢复运行
- audit 命令只读审计任意仓库的自生成比率 m 与 issue 来源
- 按 issue 的 Depends-on 行调度 batch，lane 进程可在重启后被守护进程重新接管

## 适用场景

- 让 agent 并行处理一批 GitHub issue 直到合并
- 审计已有 agent 流水线是否在给自己制造工作量
- 在 CI 中以 headless 方式运行 agent 流水线

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9:  ForgeDock turns GitHub issues into merged pull requests with AI coding agents, one issue per lane, many lanes in pa
> L128: |Runtime|Built for Claude Code (CLI or subscription). OpenCode is supported with documented parity limits. Other a
> L150: The core is AGPL-3.0 and stays that way. A commercial license is available for proprietary use. See ForgeDock for 

## 星数曲线

```mermaid
xychart-beta
    title "RapierCraftStudios/ForgeDock 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-12"]
    y-axis "stars" 115 --> 120
    line [119, 117, 118, 117, 116, 116]
```

2026-11-13 119 → 2026-12-12 116（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `40a09846a4cb` · [字段定义](../../DATASET.md)*
