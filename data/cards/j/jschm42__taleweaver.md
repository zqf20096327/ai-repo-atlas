# jschm42/taleweaver

⭐ 31 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jschm42/taleweaver) · 个人维护

**本地优先的 AI 互动小说引擎：确定性机制+LLM 叙事**

开源互动小说/文字冒险引擎，采用两遍架构：第一遍由本地 RPG 引擎确定性地校验移动、门锁、背包、骰子和 Python 脚本等游戏机制，第二遍由 LLM 将校验后的状态转为叙事散文、NPC 对话与漫画式面板，以规避纯 LLM 文字游戏的世界状态幻觉。提供漫画叙事流、卡牌战术战斗、拓扑地图、可视化编辑工作台、沙箱化 Python 事件脚本、双层级校验（图可达性审计+LLM 情节漏洞检测）、MCP 服务端与面向 Claude Code/Cursor/Antigravity 的 agent 创作技能包。技术栈为 Python 3.13/FastAPI/Vue 3/SQLite，支持 Docker 部署与多用户自托管。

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

- 确定性 2-Pass 架构：本地 RPG 引擎校验机制，LLM 仅负责叙事
- Agent 创作技能（npx taleweaver-skills）与内置 MCP 服务端（/mcp）
- 沙箱 AST 解释器运行确定性 Python 事件脚本
- 多 provider TTS（Gemini/ElevenLabs/Kokoro）与本地 Whisper STT

## 适用场景

- 自托管游玩由 AI 生成世界观与剧情的文字冒险
- 用 Claude Code/Cursor 等 agent 设计并导入完整冒险模组
- 制作带确定性规则与战斗系统的互动小说
- 社区内浏览、下载和分享冒险目录

## 场景标签

 · 领域:游戏/互动小说引擎

## 证据(README 行号)

> L7: An open-source, local-first interactive fiction engine combining adaptive AI storytelling with deterministic Python 
> L46: **TaleWeaver separates mechanics from prose via a strict 2-pass architecture:**
> L170: ## 🔌 Supported AI Ecosystem

## 星数曲线

```mermaid
xychart-beta
    title "jschm42/taleweaver 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-06", "2026-12-12", "2026-12-23"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-24 29 → 2026-12-23 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b930d226c0ac` · [字段定义](../../DATASET.md)*
