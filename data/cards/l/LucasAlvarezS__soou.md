# LucasAlvarezS/soou

⭐ 15 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/LucasAlvarezS/soou) · 个人维护

**为 AI agent 提供本地 Markdown 记忆库与任务编排**

soou 由两部分组成：大脑从磁盘收割 agent 会话记录，蒸馏为互链的 Markdown 概念笔记并构成图谱，通过 MCP 服务器（JSON-RPC 2.0/stdio）在 agent 回答前提供上下文；harness 按复杂度与风险对任务分类，按成本路由到合适的 agent 与模型，在独立 git worktree/branch 上运行写入任务并向 agent 回传失败测试。笔记带来源与验证状态字段，替换链保留历史，冲突双列不静默取舍。零第三方依赖，本地运行，不绑定任何供应商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话蒸馏为互链 Markdown 笔记，wiki/ 目录为唯一事实源，soou.db 仅可重建索引
- MCP 工具集：recall/query/note_write/capture/health/orchestrate
- 按 trivial/contextual/complex/high-risk 分类路由任务到不同 agent 与模型
- 写入在独立 git worktree/branch，基于起始 commit 校验，绝不自动合并

## 适用场景

- 让多个 AI 编码 agent 共享并延续跨会话的项目上下文
- 按任务复杂度自动选择便宜或高阶的 agent/模型以控制成本
- 对高风险 agent 写操作加分支隔离与验证门禁

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L44: |Serves them over MCP before the agent answers|Runs writes on a separate git worktree and branch|
> L116: The server speaks JSON-RPC 2.0 over `stdio`, written by hand on the standard
> L199: soou belongs to no AI provider. It is the layer between you and whichever agents

## 星数曲线

```mermaid
xychart-beta
    title "LucasAlvarezS/soou 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-30"]
    y-axis "stars" 9 --> 16
    line [10, 11, 10, 11, 12, 13, 15, 15]
```

2026-12-01 10 → 2026-12-30 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9eced7e3fe1c` · [字段定义](../../DATASET.md)*
