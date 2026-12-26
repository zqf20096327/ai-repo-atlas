# obra/superpowers

⭐ 343,659 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/obra/superpowers) · 个人维护

**为编码 Agent 提供可组合技能库与软件开发方法论**

Superpowers 以插件形式安装到多种编码 Agent 工具（Claude Code、Codex、Cursor 等），注入一组自动触发的技能：先通过 brainstorming 澄清需求并产出设计文档，再生成实施计划，随后以 subagent-driven-development 或内联方式逐任务执行，强制 TDD（RED-GREEN-REFACTOR）、代码审查与 git worktree 隔离。技能含系统性调试、会话故障诊断等，可自建新技能。按不同 harness 分别安装，MIT 许可，另提供企业商业支持联系方式。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 8.2 天,年发版 15,37 位贡献者
- 涨星:近 1 天 **+926**(自 20261016 起算)

## 能力要点

- 覆盖需求澄清到分支收尾的 7 步开发工作流技能
- subagent-driven-development：每任务派发子代理并审查
- 强制 TDD 流程，删除先于测试编写的代码
- diagnosing-superpowers 技能读取会话记录定位异常

## 适用场景

- 让编码 Agent 在写代码前先澄清需求并产出设计文档
- 以子代理逐任务执行实施计划并自动审查
- 在编码 Agent 中推行一致的 TDD 与调试流程

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Superpowers is a complete software development methodology for your coding agents, built on top of a set of composab
> L23: ## Installation
> L295: **The agent checks for relevant skills before any task.** Mandatory workflows, not suggestions.

## 星数曲线

```mermaid
xychart-beta
    title "obra/superpowers 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 325799 --> 345282
    line [327422, 328251, 329022, 329804, 330949, 331012, 332027, 332790, 333271, 333840, 334514, 335576, 336104, 336544, 336948, 337421, 338093, 338721, 339647, 340305, 340795, 341231, 341799, 342292, 342823, 343257, 343659]
```

2026-11-27 327,422 → 2026-12-26 343,659（+16,237）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3531f31b0e65` · [字段定义](../../DATASET.md)*
