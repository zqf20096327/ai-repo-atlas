# lmwilki/civ6-mcp

⭐ 277 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lmwilki/civ6-mcp) · [官网](https://civ6-mcp.lwilko.com) · 组织维护

**让 LLM agent 通过 MCP 玩《文明 VI》的服务器**

MCP 服务器，通过游戏自带的 FireTuner 调试接口与运行中的《文明 VI》建立 TCP 连接，向 MCP 客户端暴露 76 个工具，覆盖单位移动、城市管理、外交、贸易、宗教、胜利追踪等完整回合流程；每回合结束生成快照报告。游戏规则由引擎强制执行，不依赖作弊接口或视觉模型。另附 benchmark harness（CivBench）用于评测 LLM 多回合策略推理，并随论文发布。需要已购 Civilization VI（Steam 版、Gathering Storm DLC）与 MCP 客户端。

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

- 76 个工具覆盖完整游戏循环，经 FireTuner 协议直连游戏 Lua VM
- end_turn 生成回合前后快照与事件叙述
- 内置 CivBench 长周期评测 harness 与回放 Web 应用
- 带 AGENTS.md 玩法手册供 agent 参考

## 适用场景

- 让 Claude Code/Codex/Gemini CLI 等 MCP 客户端代玩文明 VI
- 评测 LLM 在 300+ 回合长周期任务中的策略推理能力
- 研究工具调用于规则封闭游戏环境的 agent 设计

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: An MCP server that lets LLM agents play full games of Civilization VI.
> L5: Connect any MCP-compatible client — Claude Code, Codex, Gemini CLI, or your own — to a running Civ 6 game. The agent
> L186: ## As a benchmark

## 星数曲线

```mermaid
xychart-beta
    title "lmwilki/civ6-mcp 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 250 --> 279
    line [252, 253, 256, 257, 259, 260, 261, 262, 263, 264, 265, 266, 267, 269, 270, 272, 273, 275, 277]
```

2026-12-02 252 → 2026-12-31 277（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1c2ac534fdfb` · [字段定义](../../DATASET.md)*
