# alebgl77/claude-inc

⭐ 23 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/alebgl77/claude-inc) · [官网](https://alebgl77.github.io/claude-inc/) · 个人维护

**为 Claude Code 等 agent 提供 64 份部门技能手册与跨团队任务协调**

以 Claude Code 插件（orgware 命名空间）、CLI（company 命令）与浏览器路径三种形式分发：九个部门、64 份技能手册定义角色与指令，CEO agent 将简报转为任务并跨团队协调，项目工作区以 JSON 记录任务契约与决策历史；提交记录文件 SHA-256 哈希，review 要求文件不变；impact 命令本地计算变更波及，无模型调用。最新发布版 v1.5.1 含 8 部门 54 手册，main 分支的 Growth 与 CAIO 为未发布内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九部门 64 份技能手册，CEO agent 协调跨团队任务
- 项目工作区记录任务契约，提交与验收基于 SHA-256 文件哈希
- company project impact 本地计算变更影响，无需模型调用
- 可选 harness 提供分阶段评审门与提交次数上限

## 适用场景

- 用一份简报让 agent 团队生成并跟踪发布计划
- 在 Claude Code 中按部门手册执行预算检查、设计评审等任务
- 决策变更后排查哪些已验收工作需要复核

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Claude Code provides the session, agent tools, model and permissions.
> L187: profile. `start` launches a real Claude Code session in that project with the

## 星数曲线

```mermaid
xychart-beta
    title "alebgl77/claude-inc 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-20"]
    y-axis "stars" 22 --> 25
    line [24, 23, 23]
```

2026-11-21 24 → 2026-12-20 23（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `80fee5ec3dee` · [字段定义](../../DATASET.md)*
