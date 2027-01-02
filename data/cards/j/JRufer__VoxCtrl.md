# JRufer/VoxCtrl

⭐ 32 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/JRufer/VoxCtrl) · [官网](https://jrufer.com/voxctrl/) · 个人维护

**Linux 桌面语音输入路由器：本地语音转文字并分发到任意应用**

基于 Rust、Tauri 2 与 Svelte 5 的桌面语音转文字应用：内置 whisper.cpp、Moonshine、Cohere Transcribe、Parakeet 四个离线识别引擎及远程 OpenAI 兼容端点，配合 11 个离线 TTS 引擎与 s1-mini 文本清理；核心机制是 12 种输出目标路由（注入窗口、剪贴板、shell、socket、webhook、MCP 等）与语音指令派发。通过全局热键触发，带 MCP 服务器暴露给 AI 客户端。提供 AppImage 与自更新机制。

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

- 四个本地 STT 引擎与远程端点可选，每引擎 GPU/CPU 切换与测速
- 12 种输出路由目标与语音命令动态派发
- 内置 MCP 服务器，向 Claude Desktop、Cursor 等客户端暴露语音工具
- 11 个离线神经 TTS 引擎与空闲内存卸载

## 适用场景

- 在任意编辑器或终端中语音听写输入
- 语音触发 shell 命令或 Home Assistant 等智能家居自动化
- 把语音接入本地 AI 助手或终端 agent 工作流

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: A high-performance, private, on-device voice-to-text dictation application and programmable **voice input broker** b
> L9: VoxCtrl acts as an intelligent desktop voice gateway, routing speech to any destination—typing directly into focused
> L24:  * **whisper.cpp**: Native local inference via `whisper-rs` (GGUF models) with Vulkan/CUDA GPU compute and CPU fall

## 星数曲线

```mermaid
xychart-beta
    title "JRufer/VoxCtrl 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-22", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-04 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `78c0e34cc1b6` · [字段定义](../../DATASET.md)*
