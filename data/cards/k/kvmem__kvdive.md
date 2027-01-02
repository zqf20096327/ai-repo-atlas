# kvmem/kvdive

⭐ 5 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kvmem/kvdive) · [官网](https://kvmem.github.io/kvdive/) · 个人维护 · 中文 README

**Windows/Linux 本地语音桌面 agent，用自然语言操控电脑**

原生 Rust 编写的本地优先语音桌面 agent：用户通过全双工语音或文本输入发出指令，agent 通过 Win32/UI Automation（Windows）或 X11/XTest（Linux）执行桌面操作。内置 Silero VAD 与本地 ASR（SenseVoice-Small INT8 或 Qwen3-ASR）、磨砂玻璃 HUD、16 工具 stdio MCP 服务器。需搭配 OpenAI 兼容多模态 LLM 端点（默认本地 KVMem 服务器），也支持 OpenAI Responses/Anthropic Messages 云端 API 与可选 Qwen-Omni 云端音频模式。提供 GitHub Releases 二进制包与 cargo 源码构建两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件原生二进制，Windows 走 Win32/COM/UI Automation，Linux 纯 Rust X11/XTest 无需 C -dev 头文件
- 本地语音链路：Silero VAD + SenseVoice-Small INT8 ONNX（CPU 0 VRAM）或 Qwen3-ASR GGUF
- 16 工具 stdio MCP 服务器，可注册到 Codex/Claude Code 等客户端
- 与 KVMem 协同设计的全双工机制：SpeechStart 零解码预填充、优先级抢占、毫秒级打断

## 适用场景

- 用语音或一句自然语言命令让 agent 操作桌面应用
- 把桌面自动化工具作为 MCP 服务器接入外部 agent 客户端
- 本地 ASR/本地 LLM 环境下做隐私优先的语音助手
- 用基准套件评测 computer use 能力（14 个可复现套件）

## 场景标签

`GUI 自动化` `语音 Agent` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L5: **KV-Dive** is a native Rust, local-first voice and MCP desktop agent for **Windows and Linux**, engineered for low-
> L7: It compiles into a single self-contained native binary (`kv-dive.exe` on Windows, `kv-dive` on Linux) with direct Wi
> L43: - **Local LLM server**: An OpenAI-compatible multimodal endpoint at `http://127.0.0.1:18200` (tested with KVMem run

## 星数曲线

```mermaid
xychart-beta
    title "kvmem/kvdive 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-30 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3b6b63c29178` · [字段定义](../../DATASET.md)*
