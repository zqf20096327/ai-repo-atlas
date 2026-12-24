# costajohnt/oss-autopilot

⭐ 36 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/costajohnt/oss-autopilot) · [官网](https://github.com/costajohnt/oss-autopilot#readme) · 个人维护

**帮开源贡献者追踪 PR、发现可合并 issue 的 Claude Code 插件**

面向开源贡献者的自动化工具，提供 Claude Code 插件、MCP 服务器和独立 CLI 三种形态。功能包括：按维护者活跃度、review 速度、合并率等打分筛选容易被合并的 issue；每日检查开放 PR 并按待办状态分类；agent 起草回复，须经用户批准后才推送或发布；PR 合并后将 review 反馈沉淀为按仓库的贡献指南。要求 Node.js 22+ 与 GitHub CLI 或 GITHUB_TOKEN，Windows 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue 搜索按合并概率打分，过滤已被认领或有关联 PR 的条目
- 每日检查将开放 PR 分类为需自己处理或等待他人
- agent 起草回复/修复，用户批准后才推送或发布
- 从 PR review 反馈中提取按仓库的贡献指南

## 适用场景

- 在外部贡献时挑选更可能被合并的 issue
- 每日快速整理自己所有开放 PR 的待办
- 夜间无人值守准备修复分支并生成晨间报告
- 在本地仪表盘查看 PR 状态与贡献图表

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Find issues likely to get merged, keep your open PRs moving, and learn what each maintainer wants. A Claude Code pl
> L12: Getting a PR merged as an outside contributor depends on more than the code: picking an issue the maintainers actua
> L140: Agents exist only in the Claude Code plugin. MCP and CLI users get the same underlying data through tools and comm

## 星数曲线

```mermaid
xychart-beta
    title "costajohnt/oss-autopilot 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 29 --> 37
    line [30, 31, 33, 34, 35, 36, 36]
```

2026-11-25 30 → 2026-12-24 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4279f307d927` · [字段定义](../../DATASET.md)*
