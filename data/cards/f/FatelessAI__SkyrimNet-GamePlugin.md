# FatelessAI/SkyrimNet-GamePlugin

⭐ 394 · Papyrus · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/FatelessAI/SkyrimNet-GamePlugin) · [官网](https://fateless.ai) · 组织维护

**让 Skyrim 全部 NPC 可实时语音对话、记忆并行动的 AI 模组**

以单个 Skyrim 模组形式运行：玩家可通过语音或文字与任意 NPC 对话，NPC 以各自声音、性格实时回应。每个 NPC 维护私有记忆（按语义召回、随时间衰减），能对可见可闻的事件作出反应并互相交谈，还可从动作库中执行行为（跟随、交物品、锻造、拔武器等）。提供本地与云端 TTS、语音克隆、语音识别、视觉观察、吟游诗人作曲、可定制字幕，并向模组开发者开放 Papyrus/C++ API 与 YAML 触发器。运行需 SKSE 等前置模组，语言模型可选 Fateless 订阅、自有云账号或本地 GPU 推理。注意：项目本身并非开源（见 LICENSE）。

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

- 任意 NPC 实时语音对话，边生成边流式播报
- 每 NPC 私有记忆，按语义召回并随时间衰减
- NPC 可执行动作：跟随、交付物品、锻造、拔武器等
- 本地与云端 TTS、语音克隆，语音识别在本机运行

## 适用场景

- 给 Skyrim NPC 加上可语音对话的 AI 人格
- 让 NPC 记住玩家行为并在后续对话中提起
- 模组开发者通过 Papyrus/C++ API 扩展 NPC 动作库

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5:  Every NPC in Skyrim, brought to life with AI.
> L18: SkyrimNet turns every character in Skyrim into someone you can actually talk to. Speak into your microphone or type
> L50: SkyrimNet needs a language model: the AI that writes what NPCs say. Choose how you want to run it.

## 星数曲线

```mermaid
xychart-beta
    title "FatelessAI/SkyrimNet-GamePlugin 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 389 --> 395
    line [390, 391, 392, 393, 394]
```

2026-11-25 390 → 2026-12-05 394（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `38f99c024d12` · [字段定义](../../DATASET.md)*
