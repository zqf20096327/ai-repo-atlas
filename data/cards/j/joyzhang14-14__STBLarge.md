# joyzhang14-14/STBLarge

⭐ 178 · Cuda · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/joyzhang14-14/STBLarge) · 个人维护 · 中文 README

**在小内存机器上运行大模型的 SSD 流式推理引擎**

一个推理引擎：通过 SSD 流式传输把超过内存容量的模型权重按需调度，避免量化带来的精度损失，权重保持原始位宽并与官方实现逐位对齐验证输出。主要在单台 NVIDIA DGX Spark 上开发测试，需 CUDA 13 与 Python 3.12+；源码安装，提供 stblarge run（终端聊天/单次问答）、stblarge serve（兼容多端点的 HTTP API 服务）与 doctor/list/convert 等子命令，支持 Hugging Face 模型下载、断点续传与磁盘空间检查。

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

- SSD 流式架构，在小内存机器上运行全精度大模型
- 权重保持原始位宽，输出与官方实现逐位对比验证
- serve 提供 /v1/chat/completions 等四个 API 端点，支持流式与工具
- 支持双机集群部署（200G DAC/ConnectX-7 互联）

## 适用场景

- 在 DGX Spark 上以原始精度运行超大模型
- 本地起一个 OpenAI 风格的 API 服务供客户端调用
- 模型下载体积超过内存/磁盘时按需流式加载权重

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  SSD-streaming inference engine that eliminates waiting on the disk and pushes the machine to its limit.
> L76: It needs an NVIDIA DGX Spark (CUDA 13) and Python 3.12 or later.
> L87: `stblarge serve MODEL` starts an HTTP API server on port 8008. It has `/v1/chat/completions`, `/v1/completions`, `/

## 星数曲线

```mermaid
xychart-beta
    title "joyzhang14-14/STBLarge 星数(近 17 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 0 --> 195
    line [6, 27, 29, 42, 47, 62, 90, 115, 147, 160, 164, 167, 170, 171, 172, 174, 178]
```

2026-12-09 6 → 2026-12-31 178（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d0f040d76953` · [字段定义](../../DATASET.md)*
