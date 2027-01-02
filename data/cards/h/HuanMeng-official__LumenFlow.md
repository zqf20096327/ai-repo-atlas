# HuanMeng-official/LumenFlow

⭐ 30 · Dart · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HuanMeng-official/LumenFlow) · 组织维护 · 中文 README

**本地优先的跨平台 AI 聊天与角色扮演客户端**

基于 Flutter 构建的本地优先 AI 聊天与角色扮演客户端，覆盖桌面与移动 5 个平台。接入 13 个 AI 平台与 4 种协议，提供流式对话与多模态附件；内置 sherpa-onnx 运行时实现离线语音识别与朗读（Whisper Small、Matcha、Supertonic 3、Silero VAD）；支持图像生成与 ComfyUI 集成、MCP 服务器接入、终端与 Computer Use 工具（带用户确认门）、局域网手机配对同步，以及滚动摘要与全局记忆的角色扮演机制。数据存储于本地 SQLite，凭据由操作系统加密存储。需自行用 Flutter 从源码构建。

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

- 13 个 AI 平台、4 种协议的统一接入与独立配置
- 离线本地语音：内置 ONNX 运行时的 ASR 与 TTS 模型按需加载
- MCP 服务器、AI Skills、终端与 Computer Use 工具，带统一确认门
- 滚动摘要记忆、角色卡、世界信息与内置角色卡编辑器

## 适用场景

- 在桌面和手机上统一管理多个 AI 平台的对话
- 无网络环境下使用离线语音输入与朗读
- 导入角色卡与世界信息进行角色扮演对话
- 通过 MCP 与终端工具让模型执行本地操作并逐项确认

## 场景标签

`聊天机器人` `GUI 自动化` `图像生成` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L11: - **13 AI platforms, 4 protocols** – OpenAI, Claude, Gemini, DeepSeek, Kimi, MiniMax, Zhipu AI, SiliconFlow, Xiaomi
> L40: - **Embedded cross-platform runtime**: embeds sherpa-onnx natively in a dedicated background Isolate across all 5 p
> L125: flutter pub get

## 星数曲线

```mermaid
xychart-beta
    title "HuanMeng-official/LumenFlow 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 27 --> 31
    line [28, 30, 30]
```

2026-12-03 28 → 2027-01-02 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `473babe443e7` · [字段定义](../../DATASET.md)*
