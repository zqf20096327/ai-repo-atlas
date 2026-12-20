# jschm42/taleweaver

⭐ 31 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jschm42/taleweaver) · 个人维护

**本地优先的 AI 互动小说引擎，结合确定性 RPG 机制与 LLM 叙事**

开源自托管的互动小说/文字冒险引擎，采用两遍架构：本地 RPG 引擎先验证移动、门锁、物品、骰子与 Python 脚本等游戏机制，LLM 再将验证后的状态转写为叙事文本、NPC 对话与漫画式面板，以避免幻觉世界状态。功能含卡牌战术战斗、角色与背包系统、拓扑地图寻路、AI 世界生成器、可视化编辑工作台、沙箱化 AST Python 事件脚本、多提供方 TTS/STT 与场景图像生成。提供 git clone 脚本安装与 Docker 部署，面向想创作并游玩 AI 冒险的玩家与作者。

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

- 两遍架构：确定性机制验证 + LLM 叙事生成
- 双层级校验：图可达性审计配合 LLM 情节漏洞检测
- Agent 创作技能与内置 MCP 端点（Claude Code/Cursor/Antigravity）
- 多提供方 TTS 与本地 Whisper STT 推按语音

## 适用场景

- 自托管游玩 AI 驱动的文字冒险与战术战斗
- 用可视化编辑器和沙箱脚本创作自己的冒险模组
- 通过编码 Agent 从终端设计并导入完整冒险

## 场景标签

`AI 写作` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: An open-source, local-first interactive fiction engine combining adaptive AI storytelling with deterministic Python 
> L46: **TaleWeaver separates mechanics from prose via a strict 2-pass architecture:**
> L129: Open `http://127.0.0.1:8000` in your browser. Configure your preferred LLM provider keys under **Administration → 

## 星数曲线

```mermaid
xychart-beta
    title "jschm42/taleweaver 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-06", "2026-12-12", "2026-12-20"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-21 29 → 2026-12-20 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `217fa851254e` · [字段定义](../../DATASET.md)*
