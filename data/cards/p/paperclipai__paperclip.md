# paperclipai/paperclip

⭐ 121,001 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/paperclipai/paperclip) · [官网](https://paperclip.ing) · 组织维护

**管理工作中 AI agent 团队的开源编排服务器**

Node.js 服务器加 React UI 的控制平面：用户把不同 agent（Claude Code、Codex、Cursor、Gemini CLI 等可接收心跳的运行时）编入组织架构，分配目标与任务，通过审批门、预算硬停、原子任务签锁、会话持久化与计划例程进行治理和协调。提供任务线程、技能工作室、成本追踪、多组织隔离、手机端管理与即装团队模板。以 MIT 许可开源，另有 Paperclip Cloud 等候名单。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 29,217 位贡献者
- 涨星:近 1 天 **+610**(自 20261016 起算)
- 安装:npm 包 `paperclipai@latest` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- Bring Your Own Agent：任何可接收心跳的 agent 均可接入
- 组织架构、审批门与 RBAC/SSO 治理机制
- 按公司/agent/项目/模型维度的预算与成本控制
- cron/webhook/API 触发的计划例程与运行历史

## 适用场景

- 把多个编码 agent 编排为团队并分配目标
- 控制 agent 长时运行的 token 开支与预算
- 给重复性工作（报告、社媒）设置计划例程
- 从手机审批和监控 agent 的自主工作

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: Open-source orchestration for teams of AI agents.
> L27: Paperclip is a Node.js server and React UI that orchestrates a team of AI agents to run a business. Bring your own 

## 星数曲线

```mermaid
xychart-beta
    title "paperclipai/paperclip 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 112919 --> 121735
    line [113653, 113893, 114108, 114352, 114552, 114798, 115167, 115454, 115661, 115929, 116351, 117029, 117369, 117596, 117861, 118189, 118513, 118841, 119163, 119502, 119716, 119962, 120279, 120765, 121001]
```

2026-11-13 113,653 → 2026-12-12 121,001（+7,348）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7232bd344a26` · [字段定义](../../DATASET.md)*
