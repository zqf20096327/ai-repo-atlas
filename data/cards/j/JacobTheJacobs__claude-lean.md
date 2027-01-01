# JacobTheJacobs/claude-lean

⭐ 512 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/JacobTheJacobs/claude-lean) · [官网](https://www.npmjs.com/package/claude-lean) · 个人维护

**为 Claude Code 用户降低 token 消耗与编码成本的优化器**

一个针对 Claude Code 的开源 token/成本优化工具：通过减少后台请求（下一条提示建议、自动会话标题、空闲回顾）、移除极少使用的工具条目、缩短重复的 skill 描述、避免 prompt 缓存失效来降低开销，不改变行为指令。安装时备份现有配置，可一键卸载回滚；基于本地日志生成用量成本报告（完整版/卡片版）。README 附带 SWE-bench 等基准的测量结果，并注明结果随工作量、模型与 Claude Code 版本而异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装，可逆卸载，安装时备份现有配置
- 基于本地日志生成成本报告与卡片式摘要
- 附带 SWE-bench Verified（33 任务）与 THOL 基准的测量数据
- 无可遥测声明，MIT 许可

## 适用场景

- 降低 Claude Code 的 API 用量成本
- 排查 token 被后台功能消耗的原因
- 在保持现有编码工作流的前提下精简提示上下文

## 场景标签

 · 领域:开发者工具/LLM 用量优化

## 证据(README 行号)

> L1: # Claude Lean — Claude Code Token & Cost Optimizer
> L11: **Claude Lean is a free, open-source Claude Code optimizer** that helps reduce this hidden overhead while keeping y
> L27: Claude Lean reduces background requests, removes a rarely used tool entry, shortens repeated skill descriptions, an

## 星数曲线

```mermaid
xychart-beta
    title "JacobTheJacobs/claude-lean 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 0 --> 562
    line [9, 11, 12, 13, 506, 508, 509, 512, 512]
```

2026-12-13 9 → 2027-01-01 512（+503）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f2b308ea3f67` · [字段定义](../../DATASET.md)*
