# webdevtodayjason/hermes-embodiment

⭐ 10 · Python · MIT · 推送 2026-05-31 · [GitHub](https://github.com/webdevtodayjason/hermes-embodiment) · 个人维护

**给 Hermes agent 加上动画表情、RGB 灯效与语音的实体化插件**

作为 Hermes Agent 的实体化层插件，通过注册生命周期钩子（pre_llm_call、pre_tool_call 等）将 agent 的实时状态经 SSE 推送到动画脸、机箱 RGB LED、语音播报与状态文字条。Minnie 是示例人设，全部由 config.yaml 配置；无特殊硬件时退化为浏览器中的静态人脸页面。通过 Hermes 插件管理器或 install.sh 安装，语音依赖 ElevenLabs key（缺省回退到 Hermes 已配置的 TTS）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 种表情的 SVG 动画脸， Vanilla HTML/CSS/JS 无构建步骤
- 18× WS2812 RGB 经 SPI 直驱，按 agent 状态变色
- 流式语音播报 + 本地 Whisper 按键说话与打断
- 全离线 kiosk 渲染，配置驱动人设

## 适用场景

- 为桌面 AI agent 加一个带表情和灯效的实体形象
- 在 Pironman 5 树莓派壳上搭建实体伴侣
- 对 agent 工具调用过程做可视化状态展示

## 场景标签

 · 领域:AI agent 硬件实体化/桌面伴侣

## 证据(README 行号)

> L11: `hermes-embodiment` is the **embodiment layer** for Hermes Agent. It takes the agent's *real* per-turn state — thin
> L18: None of this is faked or scripted. The plugin registers Hermes lifecycle hooks (`pre_llm_call`, `pre_tool_call`, `p
> L138: - Built on **Hermes Agent** — the agent runtime whose lifecycle hooks and TTS this plugin embodies.

## 星数曲线

```mermaid
xychart-beta
    title "webdevtodayjason/hermes-embodiment 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-06"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-06 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1ea3aa37b134` · [字段定义](../../DATASET.md)*
