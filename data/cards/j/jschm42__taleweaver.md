# jschm42/taleweaver

⭐ 31 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jschm42/taleweaver) · 个人维护

**本地优先的 AI 文字冒险引擎：确定性机制结合 LLM 叙事**

开源的本地优先互动小说引擎，采用两阶段架构：本地 RPG 引擎校验移动、锁门、背包、骰子与 Python 脚本等游戏机制，LLM 将通过校验的状态转换转写为叙事文本、NPC 对话与漫画风格画面。提供世界生成器从提示词合成完整冒险、多供应商 TTS/STT、场景图像生成、视觉编辑工作台与沙箱化 AST Python 事件脚本。支持 Docker 部署与多用户服务器，凭据本地加密存储，无云端锁定。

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

- 确定性机制与 LLM 叙事分离的 2-Pass 架构
- 世界生成器可从提示词合成冒险、世界观与 Python 脚本
- 经 LiteLLM 支持云端与自托管推理（Ollama/vLLM 等）
- Agent 创作技能与内置 MCP 服务器（Claude Code/Cursor 等）

## 适用场景

- 本地游玩 AI 驱动的文字冒险游戏
- 用可视化编辑器或 AI Agent 制作可分享的冒险模组
- 自托管多用户服务器与朋友一起玩

## 场景标签

`图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: An open-source, local-first interactive fiction engine combining adaptive AI storytelling with deterministic Python 
> L46: **TaleWeaver separates mechanics from prose via a strict 2-pass architecture:**
> L164: ## 🔌 Supported AI Ecosystem

## 星数曲线

```mermaid
xychart-beta
    title "jschm42/taleweaver 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-06", "2026-12-12", "2026-12-19"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-20 29 → 2026-12-19 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `662a52155de2` · [字段定义](../../DATASET.md)*
