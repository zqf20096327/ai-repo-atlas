# jedld/natural_20.py

⭐ 13 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jedld/natural_20.py) · 个人维护

**D&D 5e 规则引擎+Gymnasium 环境，供 AI 研究**

D&D 5e 模拟引擎，提供 Gymnasium 兼容的强化学习/LLM agent 环境、完整 Web 虚拟桌面（Flask 实时多人、角色构建、物品管理）及 LLM 驱动的 DM/NPC 对话与战斗决策。覆盖 12 个职业、视线/掩护/回合制战斗等 SRD 规则，仅含 SRD 内容，付费扩展包不入公开仓库。仓库用 git submodule 拆分引擎与 VTT，需 Python 3.10+、Node.js 18+、Git LFS。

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

- Gymnasium 兼容的 RL 与 LLM agent 研究环境，附 DQN/LLM 对战示例
- 多 provider LLM 集成：OpenAI、Anthropic、Ollama、llama.cpp
- Web VTT 支持实时多人、角色构建、视觉特效与 TTS 语音
- 带种子的 Monte Carlo 遭遇模拟报告

## 适用场景

- 训练强化学习 agent 与规则型 AI 或 LLM 对战
- 在线跑团时用 LLM 扮演 DM 和 NPC
- 对固定队伍与怪物做可复现的遭遇模拟

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: This project provides a complete Gymnasium compatible environment for performing AI research on the Dungeons and Dra
> L16: - **AI research**: Gymnasium-compatible environments for reinforcement learning and LLM agents
> L18: - **LLM Integration**: Multi-provider LLM support (OpenAI, Anthropic, Ollama, llama.cpp) for DM conversations, NPC 

## 星数曲线

```mermaid
xychart-beta
    title "jedld/natural_20.py 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-14", "2026-12-17", "2026-12-24"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-02 10 → 2026-12-24 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `1cd25a70a9d1` · [字段定义](../../DATASET.md)*
