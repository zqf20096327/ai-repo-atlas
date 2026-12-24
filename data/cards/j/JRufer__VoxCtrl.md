# JRufer/VoxCtrl

⭐ 32 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/JRufer/VoxCtrl) · [官网](https://jrufer.com/voxctrl/) · 个人维护

**Linux/Windows 桌面语音输入网关：把语音转写并路由到任意目标**

用 Rust/Tauri 2/Svelte 5 构建的本地语音转文字听写与可编程语音输入路由工具，强调零遥测、默认完全离线。内置 whisper.cpp、Moonshine、Parakeet TDT、Cohere Transcribe 四种 STT 引擎与远程 OpenAI 兼容转写端点，支持 Vulkan/CUDA/WebGPU 加速；通过 targets.toml 将转写结果按 12 种投递类型（注入窗口、剪贴板、shell、socket、HTTP、webhook、MCP 等）分发，可绑定全局热键与语音指令；另含 9 个离线 TTS 引擎、S1-mini 听写文本清理、内置 MCP 服务器与加密的听写历史。提供 AppImage 二进制与源码构建。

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

- 四种本地 STT 引擎 + 远程 OpenAI 兼容转写端点，逐引擎 GPU 加速开关与 Speed test 测速
- 12 种输出投递类型，支持多目标广播与语音指令动态分发
- 9 个离线神经 TTS 引擎（含 Qwen3-TTS、Piper 等）与空闲自动卸载显存
- 内置 MCP 服务器，向 Claude Desktop、Cursor 等 AI 客户端暴露转写与语音工具

## 适用场景

- 在任意编辑器或终端里用热键语音听写输入文本
- 把语音转写同时广播到剪贴板、文件日志和 webhook 等多个目标
- 用语音命令触发 shell 命令或智能家居自动化
- 作为本地语音助手接入 Claude Desktop、Cursor 等 MCP 客户端

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: A high-performance, private, on-device voice-to-text dictation application and programmable **voice input broker** b
> L9: VoxCtrl acts as an intelligent desktop voice gateway, routing speech to any destination—typing directly into focused
> L37:  * Route dictation to focused windows (`inject`), system clipboard (`clipboard`), shell commands (`exec`), FIFO pip

## 星数曲线

```mermaid
xychart-beta
    title "JRufer/VoxCtrl 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-24"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-25 31 → 2026-12-24 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `83ce3ea6f51f` · [字段定义](../../DATASET.md)*
