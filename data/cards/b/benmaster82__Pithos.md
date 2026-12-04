# benmaster82/Pithos

⭐ 59 · C · MIT · 推送 2026-11-30 · [GitHub](https://github.com/benmaster82/Pithos) · [官网](https://benmaster82.github.io/Pithos/) · 个人维护

**无依赖 C 语言本地 LLM 推理引擎，面向 Liquid AI LFM2 系列模型**

用 C11 从零实现、无任何外部库依赖的本地推理引擎，运行 GGUF 格式的 Liquid AI LFM2/LFM2-MoE/LFM3 架构模型，另实验性支持 Qwen3.6、Inkling 2 Mini 与 d1-2B。单可执行文件内含终端聊天、OpenAI 兼容 HTTP 服务器、Web agent（Pandora）、终端 agent 与语音（LFM3-Audio 转录/翻译/合成）。支持 AVX2/AVX/NEON CPU 内核与可选 OpenCL/D3D12/Vulkan GPU 加速，提供 Windows/Linux/macOS 预编译二进制，也可从源码构建，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无依赖 C11 实现，仅调用操作系统 API，单可执行文件
- OpenAI 兼容 API 覆盖 chat 与 audio（转录/翻译/语音合成）
- 可选 OpenCL/D3D12/Vulkan GPU 后端，--gpu 一项选择并可自动测速
- 内置 Web agent 与终端 agent，支持 MCP 服务器与 shell 工具

## 适用场景

- 在笔记本或树莓派上本地运行 LFM2/LFM2.5/LFM3 模型聊天
- 通过 OpenAI 兼容 API 把本地模型接入现有工具链
- 让终端 agent 自动修 bug、跑测试，或用语音模式对话
- 在 Xbox One 开发者模式上跑家庭网络推理服务器

## 场景标签

`推理引擎` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L37: Pithos is an inference engine written from scratch in C11 with **no dependencies**: no external
> L68: - OpenAI-compatible HTTP server with prompt reuse across turns, also after a restart.
> L121: build\pithos.exe --server                  OpenAI-compatible API + web interface

## 星数曲线

```mermaid
xychart-beta
    title "benmaster82/Pithos 星数(近 17 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 0 --> 64
    line [3, 30, 31, 32, 34, 36, 40, 43, 44, 46, 48, 51, 52, 53, 54, 59, 59]
```

2026-10-30 3 → 2026-12-04 59（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `e9e8ea2ebaad` · [字段定义](../../DATASET.md)*
