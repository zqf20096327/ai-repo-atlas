# AprileNunzio/Nuxiva

⭐ 43 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/AprileNunzio/Nuxiva) · [官网](https://nunziotech.com/) · 个人维护

**Linux 自托管本地优先家庭/办公 AI 助手**

将一台或多台 Linux 机器转为自托管私有助手：离线唤醒词、神经 STT/TTS、通过 Ollama 运行本地 LLM（云服务可选）、多 Agent 工作流、Home Assistant 集成、人脸/手势识别与 NVR 检索、原生 /mcp 服务器与客户端。核心为 93 个 crate 的 Rust 原生层（禁用 unsafe）配 Python/FastAPI 后端与 React Web 客户端，另有 Android/Windows/ESP32 客户端；提供安装脚本（Debian 12 / Ubuntu 22.04+）、setup 向导、PAM 认证与 gVisor/Firecracker 沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama 运行本地 LLM，云提供商可选并按优先级列表自动回退
- 离线语音：唤醒词、STT/TTS、说话人与人脸识别
- 工具型多 Agent：任务图（DAG）并行执行，敏感操作需人工确认
- 原生 MCP 服务器（含审计日志与授权）及 Home Assistant 数字孪生模拟

## 适用场景

- 在家中和办公室部署完全本地化、不外发数据的语音助手
- 通过自然语言控制 Home Assistant 设备与自动化
- 在本地运行多 Agent 工具编排与代码沙箱执行
- 用摄像头做本地人脸识别与 NVR 事件检索

## 场景标签

`AI 助手` `语音 Agent` `多智能体` `人脸识别` · 领域:Agent 开发

## 证据(README 行号)

> L21:  Offline wake word, neural STT/TTS, Ollama local LLMs (cloud optional) and a Rust zero-token reflex compiler resolv
> L48: Nuxiva turns a Linux machine, or a small group of machines, into a private assistant for the household and the work
> L94: A single priority list that mixes local Ollama models with optional cloud providers (OpenAI-compatible endpoints in

## 星数曲线

```mermaid
xychart-beta
    title "AprileNunzio/Nuxiva 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 37 --> 45
    line [38, 41, 43, 44, 43, 43]
```

2026-12-10 38 → 2026-12-17 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `7c6e9351e138` · [字段定义](../../DATASET.md)*
