# abhinand5/parley-voice-agent

⭐ 10 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/abhinand5/parley-voice-agent) · 个人维护

**单卡 32GB GPU 本地全双工语音代理与聊天应用**

基于 Fish Audio Realtime1-Mini 与 S2-Pro 的本地全双工语音代理：React Web UI 加零依赖 Node 24 桥接服务器负责 UI、WebSocket 代理与 SQLite 持久记忆，推理栈同时运行量化 Thinker（ExLlamaV3）、语义轮次检测器（ATD/Triton 内核）与 audio.cpp 流式 TTS。内置 GPU 遥测、Python 执行、SVG 图表、天气等本地工具，支持可选中断与语音克隆 Persona。要求 Linux、Docker、32GB GPU（AMD R9700 ROCm 或 RTX 5090 CUDA）及 Node 24。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个量化模型同时驻留单张 32GB GPU，实测占用约 30.2–31.0 GiB
- 支持句中打断（barge-in），warm turn-commit 到首音频 100–200 ms
- 本地工具集：GPU 遥测、run_python、SVG 图表、天气、可选 MCP 搜索
- 提供 AMD ROCm/Vulkan 与 NVIDIA CUDA 两套 Docker 构建与启动脚本

## 适用场景

- 在单张 32GB GPU 上跑无需云端 API 的全双工语音对话
- 通过语音让代理读取本机 GPU 遥测并实时绘图
- 用克隆音色的 Persona 做本地语音聊天并保留跨会话记忆

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Parley is a local full-duplex voice agent and chat app built around Fish Audio Realtime1-Mini and Fish Audio S2-Pro.
> L17: 1. A React web UI and a zero-dependency Node 24 bridge server (`src/` and `server/`). The bridge serves the UI, pro
> L18: 2. The full-duplex inference stack (`duplex/`). It runs the quantized Thinker (ExLlamaV3), the quantized semantic t

## 星数曲线

```mermaid
xychart-beta
    title "abhinand5/parley-voice-agent 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 11
    line [3, 7, 8, 10, 10]
```

2026-12-18 3 → 2026-12-25 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `494ad015881e` · [字段定义](../../DATASET.md)*
