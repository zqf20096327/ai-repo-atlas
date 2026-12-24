# byigorduvanov/claude-adaptive-orchestration

⭐ 20 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/byigorduvanov/claude-adaptive-orchestration) · 个人维护 · 中文 README

**为 Claude Code 提供交易场景打磨的多编排器配置与守卫集**

基于真实交易系统开发整理的 Claude Code 配置：16 个带守卫的 hooks、4 个精简 agents、面向资金路径代码的独立审阅者，以及主聊天在一份磁盘看板上运行多个编排器的机制。工作流依据 Anthropic 官方指引的单循环（先查证、前置提问、≤5 行简报、小步验证），并以盲评 A/B 对比原生 Claude Code，公布全部数据含失败结果。含 688 条纯 Python hook 测试用例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单会话无固定管线，由模型按任务自行选择编排形态
- 16 个 hooks 守卫（force-push/delete-gate 等）以理由拦截而不打断用户
- 一个聊天运行多个编排器，产出合并简报与矛盾标注看板
- 盲评 A/B 结果含未奏效项全部公开

## 适用场景

- 为 Claude Code 设置任务合同与完成证明规则
- 用守卫阻止强制推送和误删受保护服务器
- 并行推进可拆分的独立任务并收取统一简报

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Adaptive Orchestration for Claude Code
> L101: Every task message goes through one loop, assembled from Anthropic's own guidance (docs/anthropic-workflow.md):

## 星数曲线

```mermaid
xychart-beta
    title "byigorduvanov/claude-adaptive-orchestration 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-16 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3f2842226969` · [字段定义](../../DATASET.md)*
