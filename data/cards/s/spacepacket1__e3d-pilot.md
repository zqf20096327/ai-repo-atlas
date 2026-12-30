# spacepacket1/e3d-pilot

⭐ 12 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/spacepacket1/e3d-pilot) · 个人维护

**多模型独立作答互评收敛的开发者决策工具**

e3d-pilot 让多个已配置的 AI 模型（Claude、Codex、Grok、Devin 等适配器）独立回答同一问题，经多轮互评、反驳或让步后收敛，输出最终答案、共识级别与具名分歧，再交由人类决策后执行并记录溯源。核心组件 bin/e3d-debate 可独立运行；e3d-mcp 是零依赖 MCP 服务器，可在 GitHub Copilot、Claude Code、Cursor 中以 npx 一行接入。运行依赖 Node 18+、jq、bash 4+ 及至少两个已登录的模型 CLI；辩论消耗用户自身的模型额度，托管功能（引价、技能写库）仅在托管服务器提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型独立作答→互评→收敛→具名分歧的辩论流程，含 consensus 级别（full/majority/split）
- discover→ideate→approve→…→outcome 全流程 append-only 账本溯源
- 零依赖 MCP 服务器，一条 npx 命令接入 Copilot/Claude Code/Cursor
- quick/thorough 两种辩论模式，可配置轮数、并发与超时上限

## 适用场景

- 在争议性设计决策上获取多个模型独立意见与反对论据
- 让编码助手在选型前调用多模型二次意见而非采信单一答案
- 追溯一个软件变更从想法到结果的完整影响来源

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: e3d-pilot is an open-source system for getting multiple AI models to work on the same problem instead of trusting a 
> L9: It starts simply. Ask several configured models (Claude, Codex, Grok, Devin, or others you wire in) the same questio
> L45: `e3d-mcp` is a zero-dependency Model Context Protocol server. It lets an AI coding assistant ask for a multi-model 

## 星数曲线

```mermaid
xychart-beta
    title "spacepacket1/e3d-pilot 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-01 11 → 2026-12-30 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `b98f3bbb6e8f` · [字段定义](../../DATASET.md)*
