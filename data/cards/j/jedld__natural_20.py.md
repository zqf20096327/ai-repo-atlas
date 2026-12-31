# jedld/natural_20.py

⭐ 13 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/jedld/natural_20.py) · 个人维护

**D&D 5e 规则引擎与 Gymnasium 环境，用于 AI 研究，含网页 VTT 与 LLM DM/NPC**

面向 AI 研究的 D&D 5e 模拟引擎：提供完整规则模拟（地图渲染、视线、掩体、回合制战斗、12 个职业与种族/法术系统）、Gymnasium 强化学习环境，以及带实时多人、角色构建器、DM 控制台的 Flask 网页虚拟桌面与 Three.js 3D 客户端。LLM 集成支持多提供商，用于 DM 对话、NPC 交互与战斗决策；含种子骰子撤销回放、蒙特卡洛遭遇模拟与 TTS 语音。仓库使用 git 子模块分离引擎与 VTT/战役内容，仅含 SRD 内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gymnasium 兼容强化学习环境与 DQN/LLM 对战示例脚本
- 多提供商 LLM 集成（OpenAI、Anthropic、Ollama、llama.cpp 等）用于 DM/NPC 对话与战斗决策
- 完整 SRD 规则模拟：视线、掩体、地形高差、回合制战斗、传奇动作与反应窗口
- 带实时多人物的网页 VTT 与 Three.js 3D 客户端，含 AI 设置面板

## 适用场景

- 用 Gymnasium 环境训练 RL 智能体对抗规则 AI
- 运行 LLM vs LLM 或 LLM vs 规则 AI 的 D&D 对战实验
- 跑团时使用带 LLM NPC 的网页虚拟桌面
- 对固定队伍与怪物做种子化蒙特卡洛遭遇模拟

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: A Dungeons and Dragons 5th edition game engine that can be used for AI-related research.
> L5: This project provides a complete Gymnasium compatible environment for performing AI research on the Dungeons and Dra
> L16: - **AI research**: Gymnasium-compatible environments for reinforcement learning and LLM agents

## 星数曲线

```mermaid
xychart-beta
    title "jedld/natural_20.py 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-14", "2026-12-17", "2026-12-31"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-02 10 → 2026-12-31 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e1f96463a7e1` · [字段定义](../../DATASET.md)*
