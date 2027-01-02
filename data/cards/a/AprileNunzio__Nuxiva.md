# AprileNunzio/Nuxiva

⭐ 42 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/AprileNunzio/Nuxiva) · [官网](https://nunziotech.com/) · 个人维护

**面向家庭与工作场景的 Linux 本地优先 AI 助手**

在自有 Linux 机器上运行的自托管 AI 助手，将语音识别、语音合成、人脸识别、语言模型、家居自动化与存储全部保留在本地。核心机制：通过 Ollama 运行本地模型（云服务商可选，同列于优先级列表）、离线唤醒词与 STT/TTS、多智能体任务规划（DAG 并行执行、敏感操作需人工批准）、Home Assistant 集成与数字孪生、带审计日志的 MCP 服务器、以及零信任沙箱（Rust 核心、egress 代理、gVisor/Firecracker 隔离）。安装脚本面向 Debian 12/Ubuntu 22.04+，提供 Android、Windows、Linux Edge 与 ESP32 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ollama 本地 LLM 优先，云服务商为可选项并自动回退
- 离线唤醒词、语音识别/合成、人脸/手势识别全在本地运行
- 带审批门与审计日志的多智能体自动化与 MCP 服务器
- 零信任沙箱：Rust 核心 forbid(unsafe)、egress 代理、gVisor/Firecracker

## 适用场景

- 在家中搭建不联网的私有语音助手与智能家居中枢
- 通过自然语言管理摄像头、NVR 与 Home Assistant 自动化
- 在本地运行长任务的多智能体自动化并保持人工审批
- 用本地人脸/手势识别与语音控制替代云语音助手

## 场景标签

`AI 助手` `语音 Agent` `多智能体` `人脸识别` · 领域:Agent 开发

## 证据(README 行号)

> L16:  What is Nuxiva? An open-source, Zero-Trust Distributed Cognitive Meta-OS &amp; Polyglot Robotics Framework (Rust ·
> L23:  Offline wake word, neural STT/TTS, Ollama local LLMs (cloud optional) and a Rust zero-token reflex compiler resolv
> L50: Nuxiva turns a Linux machine, or a small group of machines, into a private assistant for the household and the work

## 星数曲线

```mermaid
xychart-beta
    title "AprileNunzio/Nuxiva 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-27", "2027-01-02"]
    y-axis "stars" 37 --> 45
    line [38, 41, 43, 44, 43, 42, 42]
```

2026-12-10 38 → 2027-01-02 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a2c1844f8a14` · [字段定义](../../DATASET.md)*
