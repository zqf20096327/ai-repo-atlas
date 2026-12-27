# JesseRWeigel/minecraft-agent-swarm

⭐ 42 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/JesseRWeigel/minecraft-agent-swarm) · 个人维护

**五个本地 LLM agent 协作玩 Minecraft：挖矿、耕种、建造、战斗**

基于 mineflayer 与 Ollama 的项目：五个 AI agent 在 Minecraft Java 1.21.4 生存世界中分工协作（探索、耕种、挖矿冶炼、建造、战斗），通过共享箱子和状态板交换物资与信息。每个 bot 有独立的决策循环与记忆，无单独协调者；行为由编写好的技能库与策略规则约束，生成的 JavaScript 默认关闭且需操作者批准。要求 Node.js 22.x、本地 Ollama 模型和 Minecraft 服务器，git clone 后 npm 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个分工 agent（Atlas/Flora/Forge/Mason/Blade）无中央协调者协作
- 通过 Ollama 使用本地模型，默认 qwen3.6:35b-a3b
- 共享箱子传送物资、团队公告板同步状态、各 bot 独立记忆
- 编写技能与策略规则控制行为，生成代码默认隔离待审

## 适用场景

- 在本地 Minecraft 服务器上运行多 agent 协作生存实验
- 研究 LLM agent 的分工协作与记忆机制
- 基于技能库扩展新的 bot 行为

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Five AI agents share a Minecraft survival world. Atlas scouts, Flora farms, Forge mines and smelts, Mason builds, an
> L5: The goal is to earn every non-recipe advancement in Minecraft Java 1.21.4. The bots use local models through Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "JesseRWeigel/minecraft-agent-swarm 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-06", "2026-12-19", "2026-12-21", "2026-12-27"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-28 38 → 2026-12-27 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `902dc5cedb65` · [字段定义](../../DATASET.md)*
