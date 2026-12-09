# JRufer/VoxCtrl

⭐ 31 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/JRufer/VoxCtrl) · [官网](https://jrufer.com/voxctrl/) · 个人维护

**Linux 桌面本地语音转写与路由工具：口述文本送往任意应用或服务**

基于 Rust/Tauri 2/Svelte 5 的桌面语音输入网关，支持四类本地语音识别引擎（whisper.cpp、Moonshine、Cohere Transcribe、Parakeet）与远程 OpenAI 兼容转写端点，全部可离线运行。口述文本经 12 种交付类型路由到焦点窗口、剪贴板、shell、socket、webhook、MCP 等目标，附带 8 个离线 TTS 引擎、S1-mini 听写文本清理、全局热键与内置 MCP 服务器。以 AppImage 等预编译二进制分发，另有 Docker/systemd 形式的 voxctrl-server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类本地 STT 引擎（whisper.cpp/Moonshine/Cohere/Parakeet）与远程 OpenAI 兼容端点
- 12 种输出路由类型（inject/clipboard/exec/socket/webhook/MCP 等）与语音命令分发
- 8 个离线神经 TTS 引擎与 S1-mini 听写清理 sidecar
- 内置 MCP 服务器暴露 transcribe_voice/speak_text 等工具

## 适用场景

- 在任意编辑器或终端中用语音口述文字
- 把会议口述自动追加到日志文件或发给 webhook
- 对接本地 LLM 做语音对话助手

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: A high-performance, private, on-device voice-to-text dictation application and programmable **voice input broker** b
> L9: VoxCtrl acts as an intelligent desktop voice gateway, routing speech to any destination—typing directly into focused
> L23: * **High-Performance Offline Speech Recognition**:

## 星数曲线

```mermaid
xychart-beta
    title "JRufer/VoxCtrl 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-12-09"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-10 30 → 2026-12-09 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `f4cc65be88d9` · [字段定义](../../DATASET.md)*
