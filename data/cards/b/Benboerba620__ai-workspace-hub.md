# Benboerba620/ai-workspace-hub

⭐ 91 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Benboerba620/ai-workspace-hub) · [官网](https://mp.weixin.qq.com/s?__biz=MzcwNTA3NjkzNQ==&mid=2247484256&idx=1&sn=8b7af107a56947b1d14b944445f19d38) · 个人维护 · 中文 README

**把 AI 编程助手变成长期记忆研究工作台的个人系统**

一套基于 Markdown 文件协议的研究工作区：AI agent（Codex/Claude Code/Cursor/Cline）进入目录后按 AGENTS.md/CLAUDE.md 路由读取规则，完成 wiki 摄入、股票研究、快速筛选、假设追踪、播客整理、日报六类任务。核心机制是文件 frontmatter 记录状态、Research Preflight 按需加载知识、假设与证据用 ID 关联。Core Mode 不需要 API key，Enhanced Mode 按市场选配数据源 key；不做自动交易，不提供云端托管。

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

- 六大能力开箱即用，Core Mode 零 API key 运行
- 知识按 source→exploration→pattern→rule 逐级提炼并保留确认记录
- 研究、假设、证据以稳定 ID 关联，状态存于 Markdown frontmatter
- 可选本地 Node.js 看板查看行情、持仓与研究材料

## 适用场景

- 用 AI agent 做上市公司研究并长期追踪假设
- 把文章和播客自动整理进个人 wiki
- 建立 A/H/美股盯盘日报与价值回归筛选

## 场景标签

`Agent 记忆` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Turn Codex, Claude Code, Cursor, and Cline into a persistent research workspace.**
> L176: 核心不是"文件夹长什么样"，而是：**agent 进入目录后知道先读什么、做研究时先查本地 wiki、输出时事实与推测分开、证据和判断不混写、待确认动作不会随对话消失、明天继续时能从断点接上。**
> L188: > 系统不在某个模型里，而在这套文件协议里。谁读懂这套协议，谁就接上你的工作流。

## 星数曲线

```mermaid
xychart-beta
    title "Benboerba620/ai-workspace-hub 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 84 --> 92
    line [85, 86, 88, 89, 90, 91, 91]
```

2026-12-03 85 → 2027-01-02 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `86af6e5c9de7` · [字段定义](../../DATASET.md)*
