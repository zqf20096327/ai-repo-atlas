# Minhaj401/localhostai

⭐ 15 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Minhaj401/localhostai) · [官网](https://local-host-ai.vercel.app) · 个人维护

**笔记本+安卓手机协同的本地 LLM 推理系统**

由 Rust 终端应用（TUI/协调器）、内嵌 LAN HTTP API 与 Flutter 安卓应用组成的本地推理系统：笔记本运行模型，手机可选作为 RPC worker 承载超出本机内存的层与 KV cache，加载前展示层分布、可用内存与缺口预估。模型来源支持 Hugging Face 搜索、仓库浏览、直接 GGUF 链接与本地文件，下载可断点续传。通过 OpenAI 兼容 API 暴露流式推理。限制：仅 CPU worker、LAN 流量不加密、不支持 raw safetensors 与手机独立推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 手机 RPC worker 承载剩余层，加载前给出内存/层分布预估
- OpenAI 兼容聊天 API 暴露 LAN 流式推理
- GGUF 模型多来源下载：HF 搜索/仓库/直链/本地文件，支持断点续传与校验
- Rust TUI 与 Android 应用共享协调器状态与对话库

## 适用场景

- 笔记本内存不够跑大模型时用手机分担部分层
- 在局域网内用终端或手机与本地模型对话
- 用兼容客户端通过 OpenAI 格式 API 访问本地推理服务

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L21: **localhost.ai** combines a Rust terminal application, an embedded LAN coordinator, and a Flutter Android app into 
> L45:  Prompts stay on your devices and LAN in managed mode. No telemetry, account, or required cloud backend. External c
> L71: 3. **Load the selected placement.** localhost.ai starts its pinned llama.cpp runtime and connects to the phone's bu

## 星数曲线

```mermaid
xychart-beta
    title "Minhaj401/localhostai 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 16
    line [8, 11, 13, 14, 15, 15]
```

2026-12-14 8 → 2026-12-26 15（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `95b870bf66c8` · [字段定义](../../DATASET.md)*
