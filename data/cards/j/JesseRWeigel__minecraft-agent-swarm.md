# JesseRWeigel/minecraft-agent-swarm

⭐ 42 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/JesseRWeigel/minecraft-agent-swarm) · 个人维护

**五个本地 LLM 代理组队协作玩 Minecraft 的开源项目**

基于 mineflayer 与 Ollama 构建的五代理群体：Atlas 侦察、Flora 种田、Forge 采矿冶炼、Mason 建造、Blade 战斗，通过共享箱子与状态板协作，目标是取得 Minecraft Java 1.21.4 的全部进度成就。每个代理有独立决策循环与记忆，行为由编写的技能与游戏规则控制，生成代码默认关闭且需操作者批准后才能进入隔离候选。运行需 Node.js 22.13+、本地 Ollama 模型与 Minecraft Java 1.21.4 服务器，从源码安装。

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

- 五个分工代理共享箱子补给与团队状态板协作
- 通过本地 Ollama 模型运行，默认模型 qwen3.6:35b-a3b
- 提供本地 viewer（3000 端口）与 Mission Control（3010 端口）
- 进度账本记录 42/122 项成就，无物品发放或传送救援

## 适用场景

- 在本地 Minecraft 世界运行多代理协作采集、建造与战斗
- 观察本地 LLM 代理在游戏任务中的群体行为
- 基于 mineflayer 技能机制编写自定义代理技能

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Five AI agents share a Minecraft survival world. Atlas scouts, Flora farms, Forge mines and smelts, Mason builds, an
> L5: The goal is to earn every non-recipe advancement in Minecraft Java 1.21.4. The bots use local models through Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "JesseRWeigel/minecraft-agent-swarm 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 36 --> 43
    line [37, 38, 39, 40, 41, 42, 42]
```

2026-11-24 37 → 2026-12-23 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `542dae5f2af0` · [字段定义](../../DATASET.md)*
