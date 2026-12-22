# kanfu-panda/pdlc-skills

⭐ 19 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/kanfu-panda/pdlc-skills) · [官网](https://kanfu-panda.github.io/pdlc/) · 个人维护 · 中文 README

**为 AI 编码代理提供 39 条命令的 PDLC 开发流程插件**

面向 AI 编码代理的开发工作流插件，将产品开发生命周期拆为 39 条命令：写 PRD、技术设计、测试先行、实现、代码评审、发布、部署与复盘，产物落盘到 docs/，并以逐特性状态文件跟踪进度。核心机制是以命令退出码而非模型自述判定步骤通过，状态写入后运行契约检查，另含行为评估。以 Claude Code 插件为主形态，其他支持 Agent Skills 标准的工具可一条命令安装；代价是需要接受 39 条命令与固定 docs/ 目录结构。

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

- 以真实退出码（而非模型报告）判定 tests/lint/coverage 是否通过
- 逐特性状态机与状态契约检查（pdlc-state-lint.sh）
- 需求与设计确定后可无人值守循环运行 tdd→实现→评审，多特性并行（git worktree）
- 附慢查询/EXPLAIN/死锁检查与发布前质量报告命令

## 适用场景

- 用 AI 按需求→设计→测试先行→实现的顺序构建功能，且每步可审计
- 团队推广 AI 编码时统一流程并审计 AI 实际改动
- 对无文档遗留项目做只读扫描生成健康报告
- 排查 MySQL/PostgreSQL 慢查询与死锁问题

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: **pdlc-skills** is a development-workflow plugin for AI coding agents. It breaks **PDLC** (Product Development Life
> L18: The problem it solves: AI writes code fast, but it often skips the requirements and the tests, says "all tests pass
> L34: - **Portable** — the state machine lives in your repo, so it's tool-agnostic. **Claude Code** has the richest integ

## 星数曲线

```mermaid
xychart-beta
    title "kanfu-panda/pdlc-skills 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-22"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-23 18 → 2026-12-22 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b8d7e4029ae7` · [字段定义](../../DATASET.md)*
