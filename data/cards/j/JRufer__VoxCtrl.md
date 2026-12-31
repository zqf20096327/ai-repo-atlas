# JRufer/VoxCtrl

⭐ 32 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/JRufer/VoxCtrl) · [官网](https://jrufer.com/voxctrl/) · 个人维护

**Linux/Windows 本地语音输入网关：语音转文字并路由到任意应用**

基于 Rust/Tauri 2/Svelte 5 的桌面听写与语音输入路由工具：内置 whisper.cpp、Moonshine、Parakeet TDT、Cohere Transcribe 四种语音识别引擎及 OpenAI 兼容远程引擎，识别结果经 12 类输出通道（注入窗口、剪贴板、shell、socket、HTTP、webhook、MCP、TTS 回读等）分发到指定目标；另提供 11 种离线神经 TTS、S1-mini 听写文本清理、全局热键、HUD 覆盖层与内置 MCP 服务器，供 Claude Desktop/Cursor 等 AI 客户端调用语音工具。默认全本地运行、无遥测，AppImage/安装包分发。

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

- 四引擎本地 STT（whisper.cpp/Moonshine/Parakeet/Cohere）加远程 OpenAI 兼容端点，含 CPU/GPU Speed test
- 12 类可编程输出路由与口头语音命令分发、多目标广播
- 11 种离线 TTS 引擎与空闲内存自动卸载
- 内置 MCP 服务器暴露 transcribe_voice/speak_text 等工具给 AI 客户端

## 适用场景

- 在任意编辑器/终端里用热键语音输入文字
- 把口述内容自动追加到日志文件或通过 webhook 触发智能家居
- 给本地/远程 LLM 搭建语音对话入口
- 作为服务器端 STT 为多台客户端机器提供转写服务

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
    x-axis ["2026-12-02", "2026-12-22", "2026-12-31"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-02 31 → 2026-12-31 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f9abf12a59d2` · [字段定义](../../DATASET.md)*
