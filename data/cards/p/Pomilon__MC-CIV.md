# Pomilon/MC-CIV

⭐ 11 · Python · MIT · 推送 2026-05-25 · [GitHub](https://github.com/Pomilon/MC-CIV) · 个人维护

**把 Minecraft 服务器变成多智能体自主叙事舞台的框架**

面向 Minecraft Java 服务器的多智能体叙事系统：Python 端（Brain）负责 LLM 推理、ReAct 循环、三层记忆与 41 个动作工具，Node.js Mineflayer 端（Body）执行寻路与方块交互，二者经 WebSocket 消息总线连接；另有 World Narrator 通过 RCON 轮询服务器状态并注入事件与叙事消息。要求 Minecraft Java 1.16.5–1.20.x、Python 3.12+、Node.js 18+ 及任一 LLM API key，提供 Docker Compose 与本地安装两种方式，含 mock 模式测试路径。项目自述处于 Early Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 驱动的 World Narrator 通过 RCON 触发天气、实体与广播事件
- 41 个动作工具与三层记忆（工作/情景/语义）的智能体群体
- Brain-Body 分离架构：Python 推理 + Node.js Mineflayer 执行
- 长动作执行中可被聊天中断并分叉临时上下文

## 适用场景

- 给剧本式 Minecraft 服务器或 ARG 加入无需预写脚本的动态叙事
- 让 LLM 智能体在游戏内自主探索、生存、建造并与玩家对话
- 用 mock 模式在没有 Minecraft 的情况下测试智能体行为

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: An autonomous, multi-agent system designed to turn a Minecraft server into a living, breathing story. This project i
> L25: - **Hybrid Intelligence:** Combines LLM reasoning (Brain) with a Node.js Mineflayer client (Body).
> L40: - **Brain-Body (Commander-Executor) Pattern:** The Python backend ("Brain") issues high-level directives, while the

## 星数曲线

```mermaid
xychart-beta
    title "Pomilon/MC-CIV 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `60e9f63a50e9` · [字段定义](../../DATASET.md)*
