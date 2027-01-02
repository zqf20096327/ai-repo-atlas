# FatelessAI/SkyrimNet-GamePlugin

⭐ 411 · Papyrus · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/FatelessAI/SkyrimNet-GamePlugin) · [官网](https://fateless.ai) · 组织维护

**让 Skyrim 全部 NPC 可实时语音对话、记忆并行动的 AI 模组**

以单个 Skyrim 模组形式运行，将游戏中的角色接入语言模型：玩家可用语音或文字与任意 NPC 对话，NPC 以各自的声音、性格与实时游戏情境生成回复；每个 NPC 拥有随时间衰减的私人记忆，可对所见所闻作出反应并执行游戏内动作。语音识别在本机运行，支持本地与云端 TTS 及声音克隆。需要用户自备语言模型来源（Fateless 订阅、OpenRouter/兼容服务或本地引擎），本体不是开源软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 NPC 的情境感知实时语音对话，边生成边播报
- NPC 私人记忆按语义召回并随时间衰减
- 本地或云端 TTS 与声音克隆，语音识别在本机运行
- 面向模组开发者提供 Papyrus/C++ API、YAML 触发器与提示词模板

## 适用场景

- 在 Skyrim 中用语音与任意 NPC 自由对话
- 让 NPC 记住玩家的行为并在后续剧情中提及
- 为模组开发接入 AI 对话与动作系统

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L18: SkyrimNet turns every character in Skyrim into someone you can actually talk to. Speak into your microphone or type
> L50: SkyrimNet needs a language model: the AI that writes what NPCs say. Choose how you want to run it.
> L131: SkyrimNet is made by Fateless. It is not open source; see LICENSE.

## 星数曲线

```mermaid
xychart-beta
    title "FatelessAI/SkyrimNet-GamePlugin 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 392 --> 411
    line [393, 394, 396, 397, 398, 399, 400, 401, 402, 403, 404, 405, 404, 405, 407, 409, 410, 410]
```

2026-12-04 393 → 2027-01-02 410（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5674f04e1538` · [字段定义](../../DATASET.md)*
