# nirholas/PAI

⭐ 128 · Shell · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/nirholas/PAI) · [官网](https://pai.direct) · 个人维护

**可启动 Debian 12 live USB：本地离线运行 Ollama + Open WebUI 的隐私 AI 桌面**

基于 Debian 12 live-build 构建的整套可启动 live USB 操作系统：内置 Ollama（仅 CPU 推理，GPU 库被剥离）与 Open WebUI 聊天界面，预置 llama3.2:1b 模型实现首启离线可用；附带 Sway 桌面、Firefox ESR、MAC 随机化、UFW 防火墙与可选 Tor。默认易失运行，写入仅存于 RAM，不挂载宿主硬盘，关机即清空；可选 LUKS2 加密持久化在 v0.1.0 中未包含。预构建 ISO 暂不可下载，需通过 Dockerfile.build 从源码构建（每镜像 8-10 GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama 本地运行任意 GGUF 兼容模型（Llama 3.1/Mistral/Phi-3/Gemma/Qwen/DeepSeek 等），无云依赖
- 易失设计：状态存于 RAM，关机清除，宿主硬盘默认不挂载，可选 toram 全内存运行
- 隐私层：MAC 欺骗、UFW 入站拒绝、Wi-Fi MAC 随机化、Tor 透明代理（opt-in）
- 内置 whisper.cpp、Electrum 离线钱包、GnuPG/LUKS 等工具集

## 适用场景

- 在公用或借用电脑上通过 USB 启动私有离线 AI 助手，不留痕迹
- 无网络环境下进行本地 LLM 对话
- 需要 MAC 随机化与 Tor 路由的匿名上网与 AI 使用环境

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: PAI is a bootable Debian 12 live USB operating system that runs Ollama and Open WebUI locally, so you can chat with 
> L65: - **An offline AI assistant** running locally via Ollama: no cloud, no API keys, no data leaving your machine
> L199: The AI runs **entirely on-device** using Ollama. No tokens, no API keys, no cloud dependencies.

## 星数曲线

```mermaid
xychart-beta
    title "nirholas/PAI 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-21", "2026-12-26"]
    y-axis "stars" 124 --> 129
    line [125, 126, 127, 128, 128]
```

2026-11-27 125 → 2026-12-26 128（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `598f7c9a3cbc` · [字段定义](../../DATASET.md)*
