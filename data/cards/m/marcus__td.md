# marcus/td

⭐ 264 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/marcus/td) · 个人维护

**AI 编码会话的任务追踪 CLI：跨会话交接状态**

面向使用 AI 编码代理的开发者的轻量命令行工具，解决会话上下文结束后的状态丢失问题：通过结构化交接（done/remaining/decision/uncertain）、`td usage` 单命令输出当前上下文、基于会话的评审流程，让新会话从准确状态继续。数据存储于本地 SQLite，集成 Git 快照，提供 TDQ 查询语言、查询式看板、依赖图与关键路径、Epic 树、文件 SHA 追踪与全局 JSON 输出。可独立运行，也可嵌入 Sidecar 仪表盘；支持复制 skill 到 Claude 类环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化交接字段（done/remaining/decisions/uncertain）供下一会话继续
- `td usage` 单命令输出当前焦点、待评审、未决问题与近期决策
- TDQ 查询语言与查询式看板、依赖关键路径分析
- 全局 `--json` 标志与一致输出信封，便于脚本集成

## 适用场景

- 在 Claude Code/Cursor/Copilot 会话间保留任务进度与决策记录
- 管理多议题并行工作会话与依赖排期
- 对代理产出进行会话级评审与审批记录

## 场景标签

 · 领域:开发工具/任务管理

## 证据(README 行号)

> L7: A minimalist CLI for tracking tasks across AI coding sessions. When your context window ends, your agent's memory en
> L11: `td` is a lightweight CLI for tracking tasks across AI coding sessions. It provides structured handoffs (done/remai

## 星数曲线

```mermaid
xychart-beta
    title "marcus/td 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 257 --> 265
    line [258, 259, 258, 259, 260, 261, 262, 263, 264, 264]
```

2026-11-27 258 → 2026-12-26 264（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d94b82905708` · [字段定义](../../DATASET.md)*
