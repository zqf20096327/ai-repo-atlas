# lmwilki/civ6-mcp

⭐ 282 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lmwilki/civ6-mcp) · [官网](https://civ6-mcp.lwilko.com) · 个人维护

**让 LLM agent 通过 MCP 游玩《文明 VI》的服务器**

一个 MCP 服务器，通过《文明 VI》自带的 FireTuner TCP 调试接口连接运行中的游戏，供 Claude Code、Codex、Gemini CLI 等 MCP 客户端中的 agent 读取游戏状态、操作单位与城市、进行外交并结束回合，全程走游戏自身的规则校验 API，无需视觉模型、不作弊。提供 80 个工具覆盖完整游玩循环，每回合 end_turn 输出回合前后快照与事件报告；另含 OCR 菜单导航的 GUI 自动化、co-pilot 建议模式、回放日志与 benchmark harness（evals/civbench.py）。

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

- 80 个工具覆盖单位/城市/外交/科技/宗教/世界议会等完整游玩循环
- 通过游戏自带 FireTuner 规则接口操作，无作弊、无需视觉模型
- end_turn 每回合输出快照与事件报告；支持 replay jsonl 回放记录
- co-pilot 模式：真人游玩时 agent 仅提供建议；附带 benchmark harness

## 适用场景

- 让 MCP 客户端里的 agent 自主玩一整局文明 VI
- 跑无人值守的 agent 对局评测基准
- 真人游玩时让 agent 作为副驾驶给出建议

## 场景标签

`模型评测` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: An MCP server that lets LLM agents play full games of Civilization VI.
> L5: Connect any MCP-compatible client — Claude Code, Codex, Gemini CLI, or your own — to a running Civ 6 game. The agent
> L9: 80 tools covering the full gameplay loop:

## 星数曲线

```mermaid
xychart-beta
    title "lmwilki/civ6-mcp 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 254 --> 280
    line [256, 257, 259, 260, 261, 262, 263, 264, 265, 266, 267, 269, 270, 272, 273, 275, 277, 278, 278]
```

2026-12-04 256 → 2027-01-02 278（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `771fff754d72` · [字段定义](../../DATASET.md)*
