# HuanMeng-official/LumenFlow

⭐ 30 · Dart · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HuanMeng-official/LumenFlow) · 组织维护 · 中文 README

**本地优先的 AI 聊天与角色扮演跨平台客户端**

基于 Flutter 的 AI 聊天/角色扮演客户端，覆盖 5 个平台（Windows/macOS/Linux/Android/iOS）。通过 4 种协议接入 13 个 AI 平台与任意 OpenAI 兼容端点；内置 sherpa-onnx 离线语音（Whisper Small ASR、Matcha/Supertonic TTS、Silero VAD）；支持图像生成与本地/LAN ComfyUI 工作流、Agent 工具与 MCP（带确认门）、局域网端到端加密的设备配对与同步、滚动摘要与全局记忆、角色卡与世界书编辑器；数据以 SQLite 本地存储，凭据经 OS 加密存储。安装需 Flutter 3.50+ 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 协议接入 13 个平台及任意 OpenAI 兼容端点
- 内置 sherpa-onnx 实现 100% 离线 ASR/TTS
- MCP 服务器接入与终端/Computer Use 工具，全部经用户确认门
- 角色卡、世界书、成长阶段与全局记忆的角色扮演体系

## 适用场景

- 在手机和桌面间无缝续聊并远程调用桌面工具
- 完全离线的语音输入与朗读
- 接入 ComfyUI 在对话中生成和编辑图片
- 管理角色卡与世界书进行角色扮演

## 场景标签

`聊天机器人` `AI 助手` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L11: - **13 AI platforms, 4 protocols** – OpenAI, Claude, Gemini, DeepSeek, Kimi, MiniMax, Zhipu AI, SiliconFlow, Xiaomi
> L14: - **Agent tools & MCP** – parallel tool execution, built-in utilities, configurable 13-engine web search, importabl
> L16: - **Long-term memory & role-play** – automatic rolling summaries, global cross-chat memory, character cards, world 

## 星数曲线

```mermaid
xychart-beta
    title "HuanMeng-official/LumenFlow 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 27 --> 31
    line [28, 30, 30]
```

2026-12-02 28 → 2027-01-01 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6917a55745a9` · [字段定义](../../DATASET.md)*
