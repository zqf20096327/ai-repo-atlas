# JRufer/VoxCtrl

⭐ 31 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/JRufer/VoxCtrl) · [官网](https://jrufer.com/voxctrl/) · 个人维护

**Linux 桌面语音输入网关：本地语音转文字并路由到任意应用**

基于 Rust/Tauri 2/Svelte 5 的桌面语音转文字与语音指令工具，默认全部本地运行。内置四种 STT 引擎（whisper.cpp、Moonshine、Cohere Transcribe、Parakeet TDT）及远程 OpenAI 兼容转写端点；llama.cpp 侧载进程做听写文本清理；9 个离线 TTS 引擎。输出经 12 种投递类型路由（窗口注入、剪贴板、shell、webhook、MCP、LLM 对话等），支持语音命令与多目标广播，并提供内置 MCP server 供 Claude Desktop/Cursor 等 AI 客户端调用。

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

- 四种本地 STT 引擎，每引擎含 CPU/GPU 切换与 Speed test 基准
- 12 种输出投递类型与语音命令动态分发
- 9 个离线神经 TTS 引擎，含语音克隆与空闲卸载
- 内置 MCP server 暴露 transcribe_voice/speak_text 等工具

## 适用场景

- 在任意编辑器、终端中用语音口述输入文字
- 把会议口述自动追加到日志文件或通过 webhook 触发智能家居
- 让本地 LLM（Ollama/llama.cpp）作为对话式语音助手
- 通过 MCP 让 Claude Desktop/Cursor 调用语音输入与播报

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5: A high-performance, private, on-device voice-to-text dictation application and programmable **voice input broker** b
> L23: * **High-Performance Offline Speech Recognition**:
> L37:  * Route dictation to focused windows (`inject`), system clipboard (`clipboard`), shell commands (`exec`), FIFO pip

## 星数曲线

```mermaid
xychart-beta
    title "JRufer/VoxCtrl 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-20 31 → 2026-12-19 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `26967979ca55` · [字段定义](../../DATASET.md)*
