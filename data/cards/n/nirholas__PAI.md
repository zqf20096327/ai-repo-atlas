# nirholas/PAI

⭐ 127 · Shell · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/nirholas/PAI) · [官网](https://pai.direct) · 个人维护

**可启动 USB 上的离线隐私 AI 桌面系统**

基于 Debian 12 live-build 构建的完整可启动 live USB 操作系统，内置 Ollama 本地推理（默认预置 llama3.2:1b 模型）与 Open WebUI 聊天界面，用户无需网络即可在任意 x86_64/ARM64 主机上运行本地 AI 助手。系统集成 MAC 伪装、UFW 防火墙、Tor 可选路由，全内存运行、不挂载宿主硬盘，关机即清除全部状态。ISO 镜像 8–9 GB，v0.1.0 尚未发布预构建镜像，需从源码用 Docker 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 USB 启动的完整桌面系统，运行完全在内存中，宿主硬盘不被挂载
- 内置 Ollama 本地推理与 Open WebUI 聊天界面，支持任意 GGUF 兼容模型
- 隐私加固：MAC 伪装、UFW 防火墙、Tor 透明代理（可选）
- 附带 whisper.cpp、Electrum 钱包、GnuPG/LUKS 加密等工具

## 适用场景

- 在不可信的公用电脑上临时使用本地 AI 而不留痕迹
- 完全离线环境下进行 LLM 对话
- 对云 AI 服务数据收集有顾虑的隐私敏感场景
- 需要可携带、即插即用的 AI 工作站

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L64: PAI is a **bootable live USB operating system** built on Debian 12 that gives you a private, portable AI workstatio
> L66: - **An offline AI assistant** running locally via Ollama — no cloud, no API keys, no data leaving your machine
> L200: The AI runs **entirely on-device** using Ollama. No tokens, no API keys, no cloud dependencies.

## 星数曲线

```mermaid
xychart-beta
    title "nirholas/PAI 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 114 --> 128
    line [115, 122, 123, 124, 125, 126, 127, 127]
```

2026-11-02 115 → 2026-12-05 127（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `db80de38b7aa` · [字段定义](../../DATASET.md)*
