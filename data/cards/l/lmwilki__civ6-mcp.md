# lmwilki/civ6-mcp

⭐ 277 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lmwilki/civ6-mcp) · [官网](https://civ6-mcp.lwilko.com) · 个人维护

**让 LLM agent 通过 MCP 完整游玩《文明 VI》的服务器**

基于 FireTuner 调试协议的 MCP 服务器：通过 TCP 连接运行中的《文明 VI》，在游戏的两个 Lua VM 内生成并执行代码，读取状态、操控单位、管理城市与外交并以文本叙述返回给模型。提供 76 个覆盖完整玩法循环的工具，end_turn 输出回合前后快照，支持存档轮换、自动恢复、broker 共享调谐器连接，并附带 evals/civbench.py 基准测试环境。依赖已购《文明 VI》并启用 Tuner 设置。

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

- 76 个工具覆盖单位/城市/外交/宗教/世界议会等完整玩法循环
- 通过游戏自带规则引擎接口操作，不使用作弊、无需视觉模型
- 内置 civbench.py 基准环境，评估 LLM 多回合战略推理
- end_turn 生成回合快照与事件报告，支持 JSONL 回放记录

## 适用场景

- 让 Claude Code 等 MCP 客户端里的 agent 代打文明 VI 对局
- 构建 LLM 战略推理的多回合基准评测
- 通过回放日志复盘 agent 的整局决策过程

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: An MCP server that lets LLM agents play full games of Civilization VI.
> L5: Connect any MCP-compatible client — Claude Code, Codex, Gemini CLI, or your own — to a running Civ 6 game. The agent
> L228: The server maintains a persistent TCP connection to Civ 6 via the FireTuner debug protocol. It generates Lua code,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `04603a54850f` · [字段定义](../../DATASET.md)*
