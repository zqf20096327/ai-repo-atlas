# AI4ROS/chatbot_ros

⭐ 21 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AI4ROS/chatbot_ros) · 个人维护

**ROS 2 机器人的语音对话系统：语音识别+LLM+语音合成**

基于 ROS 2 的聊天机器人包，串联 TinyASR 语音识别、llama_ros 本地 LLM、Piper 语音合成与 Silero VAD，供机器人语音交互使用。关键机制包括：说话时可被打断（barge-in）并带回声消除与回声过滤、TTS 前的应答与身份屏蔽词过滤、markdown/表情等非自然文本清理、短期对话记忆与可选的基于嵌入向量库的长期记忆。通过 vcstool 安装依赖、colcon 编译，支持 Humble/Jazzy 等 ROS 2 发行版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 说话时持续监听，用户开口即打断当前回答（barge-in）
- AEC 回声消除 + 回声相似度过滤 + 幻觉转录清理
- 可选长期记忆：llama_ros 嵌入模型 + 磁盘向量库检索注入系统提示
- TTS 前过滤 markdown/emoji 并屏蔽模型身份表述

## 适用场景

- 给 ROS 2 机器人加一套语音对话能力
- 构建支持自然打断的机器人语音交互
- 为机器人口语回答做文本清洗与身份屏蔽

## 场景标签

`聊天机器人` `语音识别` `语音合成` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L44: Launches TinyASR (STT), llama_ros (LLM), Piper (TTS), the AEC node and the
> L74: - **Short-term memory:** the most recent turns (`history.max_turns`) are sent back to the LLM with every request, s

## 星数曲线

```mermaid
xychart-beta
    title "AI4ROS/chatbot_ros 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-31 21 → 2027-01-02 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `073bd7760b04` · [字段定义](../../DATASET.md)*
