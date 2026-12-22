# jschm42/taleweaver

⭐ 31 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jschm42/taleweaver) · 个人维护

**本地优先的 AI 互动小说引擎：规则与叙事分离的文字冒险游戏**

以 Python/RPG 引擎与 LLM 两段式架构运行的互动小说引擎：Pass 1 由确定性引擎校验移动、门锁、骰子、背包与沙箱 Python 脚本，Pass 2 再由 LLM 生成叙事与对话，避免纯 LLM 游戏的世界状态漂移。提供漫画式演出、卡牌战术战斗、拓扑地图寻路、世界生成器从提示词合成冒险，以及 Visual Workbench 编辑器、双层级校验、面向 Claude Code/Cursor/Antigravity 的 agent 技能包与内置 MCP 端点。自托管 SQLite，MIT 许可，支持 Docker 与源码脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 2-Pass 循环：RPG 引擎先校验状态，LLM 后生成叙事
- 世界生成器从提示词合成完整冒险、设定与 Python 脚本
- agent 技能包（npx taleweaver-skills）与内置 MCP 服务器支持 AI 编写冒险
- 多提供商 TTS（Gemini/ElevenLabs/Kokoro/浏览器）与本地 Whisper 语音输入

## 适用场景

- 本地自托管玩 AI 驱动的文字冒险游戏
- 用可视化编辑器和 Python 钩子创作互动小说
- 让 Claude Code 等 agent 设计并导入完整冒险
- 部署多用户服务器供社区游玩与分享冒险包

## 场景标签

 · 领域:游戏/互动小说

## 证据(README 行号)

> L7: An open-source, local-first interactive fiction engine combining adaptive AI storytelling with deterministic Python 
> L46: **TaleWeaver separates mechanics from prose via a strict 2-pass architecture:**
> L71: - **Cinematic Audio & Voices:** Multi-provider TTS (Gemini, ElevenLabs, Kokoro, Browser) and local Whisper STT with

## 星数曲线

```mermaid
xychart-beta
    title "jschm42/taleweaver 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-12", "2026-12-22"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-23 29 → 2026-12-22 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9638aa95fa84` · [字段定义](../../DATASET.md)*
