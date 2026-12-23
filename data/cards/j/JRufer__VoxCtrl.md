# JRufer/VoxCtrl

⭐ 32 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/JRufer/VoxCtrl) · [官网](https://jrufer.com/voxctrl/) · 个人维护

**Linux 语音输入网关：本地语音转写并路由到任意应用/命令/LLM**

Rust + Tauri 2 + Svelte 5 构建的桌面语音输入工具，支持 whisper.cpp、Moonshine、Cohere Transcribe、Parakeet 四个本地 STT 引擎与 OpenAI 兼容远程端点，全程可离线运行。转写文本经可编程路由器分发到 12 种输出目标（窗口注入、剪贴板、shell、webhook、MCP、LLM 对话等），支持语音指令与多目标广播；附 9 个离线 TTS 引擎、S1-mini 文本清理 sidecar、MCP server、HUD 覆盖层与加密听写历史。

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

- 四个本地 STT 引擎加远程 OpenAI 兼容转写端点，每引擎独立 GPU 开关与 Speed test 基准
- 12 种输出路由类型（inject/clipboard/exec/pipe/socket/file/dbus/http/webhook/mcp/speak/chat）
- 9 个离线 TTS 引擎，含语音克隆与空闲内存自动卸载
- 内置 MCP server，向 Claude Desktop、Cursor 等 AI 客户端暴露语音工具

## 适用场景

- 在编辑器或终端中用热键语音听写代替打字
- 语音触发 shell 命令或 webhook 实现智能家居自动化
- 给本地 AI 助手提供语音输入与语音播报通道
- 会议/日志场景把口述追加到带时间戳的 markdown 文件

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: A high-performance, private, on-device voice-to-text dictation application and programmable **voice input broker** b
> L23: * **High-Performance Offline Speech Recognition**:
> L37:  * Route dictation to focused windows (`inject`), system clipboard (`clipboard`), shell commands (`exec`), FIFO pip

## 星数曲线

```mermaid
xychart-beta
    title "JRufer/VoxCtrl 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-24 31 → 2026-12-23 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b489ca710921` · [字段定义](../../DATASET.md)*
