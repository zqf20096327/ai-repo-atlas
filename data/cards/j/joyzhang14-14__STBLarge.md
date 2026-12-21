# joyzhang14-14/STBLarge

⭐ 167 · Cuda · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/joyzhang14-14/STBLarge) · 个人维护 · 中文 README

**小内存机器上以 SSD 流式运行大模型的推理引擎**

STBLarge 是一个 SSD 流式推理引擎，通过 GPU 工程、I/O 调度与运行时设计，在内存有限的机器上运行超过内存容量的高精度模型，不依赖量化换取速度，输出与官方权重逐位一致。提供 stblarge run 一键下载转换并进入终端聊天，stblarge serve 启动带 OpenAI 风格端点（/v1/chat/completions 等）、流式与工具调用的 HTTP 服务。目前主要在单台 NVIDIA DGX Spark（CUDA 13）上开发测试，需 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSD 流式推理，运行超出内存容量的官方精度权重（bf16 等）
- stblarge run 一键下载/转换/聊天，支持断点续传与空间预检
- HTTP 服务器提供 /v1/chat/completions、/v1/responses、/v1/messages 等端点，支持流式、工具与并行槽位
- 支持集群扩展：两台 DGX Spark 通过 200G 互连拆分专家运行

## 适用场景

- 在 128GB 级内存设备上以全精度运行数百 GB 的开源大模型
- 本地启动 OpenAI 风格 API 服务接入自有应用
- 在两台设备间拆分专家权重提升解码速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  SSD-streaming inference engine that eliminates waiting on the disk and pushes the machine to its limit.
> L76: It needs an NVIDIA DGX Spark (CUDA 13) and Python 3.12 or later.
> L87: `stblarge serve MODEL` starts an HTTP API server on port 8008. It has `/v1/chat/completions`, `/v1/completions`, `/

## 星数曲线

```mermaid
xychart-beta
    title "joyzhang14-14/STBLarge 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 183
    line [6, 27, 29, 42, 47, 62, 90, 115, 147, 160, 164, 167]
```

2026-12-09 6 → 2026-12-21 167（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f21934f4c6e3` · [字段定义](../../DATASET.md)*
