# JesseRWeigel/minecraft-agent-swarm

⭐ 40 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/JesseRWeigel/minecraft-agent-swarm) · 个人维护

**5 个本地 LLM 机器人协作玩 Minecraft 的多智能体群**

基于 mineflayer + Ollama 的 Minecraft 多智能体项目：5 个机器人分工探索、 farming、采矿、建造与战斗，通过共享上下文、中央资源仓库与 Team Bulletin 协调，带持久记忆、混合技能系统（手写 TS 技能、Voyager 式 JS 技能、LLM 动态生成技能）与技能自动退役机制。内置直播支持（Mission Control 面板、3D 观看器、OBS overlay、TTS、Twitch 集成）。默认本地 Ollama 运行，可切换任意 OpenAI 兼容 API；模型必须支持 JSON mode。另设实验性评估轨道，README 明确未证明模型学习效果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 5 个分工机器人协作玩 Minecraft，中央仓库共享资源
- 混合技能系统：TS 手写技能 + Voyager 式 JS 技能 + LLM 动态生成
- 默认本地 Ollama，兼容任意 OpenAI 兼容 API（OpenRouter/Groq/vLLM 等）
- 直播支持：Mission Control 面板、3D 观看器、OBS overlay、TTS、Twitch

## 适用场景

- 让多个 LLM agent 在 Minecraft 中协作完成采集、建造、战斗任务
- 研究多智能体协调与技能自我生成机制
- 搭建可观看的多机器人游戏直播内容

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A swarm of local-LLM agents that play Minecraft together, with persistent memory, shared coordination, and a hybrid 
> L98: |LLM client|`src/llm/index.ts`|Ollama API with retry + JSON repair|
> L125: - Ollama with `gpt-oss:20b` pulled (one MoE model serves all decision types — chosen by A/B trial over qwen3.6 and

## 星数曲线

```mermaid
xychart-beta
    title "JesseRWeigel/minecraft-agent-swarm 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 33 --> 41
    line [34, 36, 37, 38, 39, 40, 40]
```

2026-11-07 34 → 2026-12-07 40（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c518a8f3977d` · [字段定义](../../DATASET.md)*
