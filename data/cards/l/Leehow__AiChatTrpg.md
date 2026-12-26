# Leehow/AiChatTrpg

⭐ 12 · Python · Apache-2.0 · 推送 2026-05-28 · [GitHub](https://github.com/Leehow/AiChatTrpg) · [官网](https://aichattrpg.com) · 个人维护 · 中文 README

**面向 TRPG 玩家的开源 AI 游戏主持人，本地自托管运行**

以 LLM 充当跑团 Game Master 的本地优先自托管应用：读取规则书 PDF 与冒险模组后驱动结构化跑团会话。采用预处理→生成→后处理三阶段流水线与流式输出，不使用 function calling 而是以回合末文本标记变更游戏状态；维护 JSON 结构化状态与 LLM 压缩叙事的双记忆，预掷骰池保证检定可审计。支持多 LLM 提供方，提供邀请制托管测试部署。当前为 pre-alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三阶段流水线（preprocess→generate→postprocess）与流式输出
- 零 function calling：回合末文本标记解析状态变更
- 结构化 JSON 状态 + LLM 压缩叙事的双记忆机制
- 预掷骰池输出确定性检定结果，支持 OpenAI 兼容、Gemini、Claude 多提供方

## 适用场景

- 本地自托管一个由 LLM 主持的跑团会话
- 把自己的规则书 PDF 和冒险模组喂给 AI 主持人开团
- 以邀请制房间进行单机流程的线上测试

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source AI Game Master for tabletop RPGs. Bring your own LLM, point at a
> L15: AiChatTrpg runs a structured TRPG session driven by an LLM acting as Game Master. It implements:
> L22: - **Multi-provider LLM** — OpenAI-compatible (OpenAI / DeepSeek / Kimi / GLM / Doubao / Qwen / Grok), Gemini, Claud

## 星数曲线

```mermaid
xychart-beta
    title "Leehow/AiChatTrpg 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `06f686657290` · [字段定义](../../DATASET.md)*
