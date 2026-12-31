# MaestroAI-Company/sampler-hub

⭐ 13 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/MaestroAI-Company/sampler-hub) · [官网](https://maestroai.company/sampler/) · 组织维护

**自托管同步中枢：跨设备同步数据并共享本地 AI 模型**

用 Rust 编写的自托管服务器，把一台电脑或服务器变成 Sampler 协议的中枢：同步 Opera 设备间的会话、设置与 AI provider，支持多用户 profile 且端到端加密（XChaCha20-Poly1305、Argon2id），中枢无法读取加密内容。可把中枢机器上运行的 Ollama、LM Studio、llama.cpp 暴露给所有已配对设备，也能自行下载运行 llama.cpp 模型并自动选择 GPU 后端。传输用 iroh QUIC 直连或中继，无需开端口。提供 Windows/macOS 安装包与 Linux 安装脚本，可从源码编译，许可为 AGPL v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端加密同步：每条记录设备端加密，SQLite 落库再加密，密钥存 OS keychain
- 共享本地 AI：中枢机器上的 Ollama、LM Studio、llama.cpp 可供所有配对设备使用
- 自动安装 llama.cpp 官方构建并按硬件选 CUDA/Vulkan/Metal/CPU 后端
- iroh QUIC 直连或中继传输，外网可用且无需开端口，可自建 relay

## 适用场景

- 在家里自建中枢，让手机、桌面、浏览器共享同一套对话与设置
- 把家里电脑上的本地模型从外网安全地调用
- 与同住者共享一台中枢但各自数据互相隔离

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Sampler** is a protocol for managing AI through a central hub shared with other clients.
> L11: - **Shared AI**: Ollama, LM Studio and llama.cpp running on the hub's computer can be used from every paired device
> L112: - **Transport**: devices reach the hub through iroh QUIC connections, encrypted end to end and authenticated by ke

## 星数曲线

```mermaid
xychart-beta
    title "MaestroAI-Company/sampler-hub 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-10", "2026-12-31"]
    y-axis "stars" 2 --> 14
    line [3, 11, 13, 13]
```

2026-11-27 3 → 2026-12-31 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d7eab4874deb` · [字段定义](../../DATASET.md)*
