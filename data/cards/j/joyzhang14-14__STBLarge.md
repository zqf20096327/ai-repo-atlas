# joyzhang14-14/STBLarge

⭐ 171 · Cuda · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/joyzhang14-14/STBLarge) · 个人维护 · 中文 README

**面向小内存机器的大模型 SSD 流式推理引擎**

从零实现的推理引擎，通过 SSD 流式读取、GPU 工程、I/O 调度与运行时设计，在内存有限的 NVIDIA DGX Spark 上运行未量化的大模型，且输出与官方实现逐位对齐。提供 CLI 聊天（stblarge run）、HTTP API 服务器（stblarge serve，兼容 OpenAI 风格端点）、模型下载与转换（stblarge convert/list），支持 thinking 模式、JSON 输出、并行请求与专家缓存管理。需 DGX Spark（CUDA 13）与 Python 3.12+。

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

- SSD 流式推理，在不量化的前提下运行超出内存的大模型
- OpenAI 风格 HTTP API（/v1/chat/completions 等，含流式与 tools）
- 模型下载/转换可断点续传，stblarge doctor 自检硬件
- 多机扩展：两台 DGX Spark 通过 200G 互连分摊专家

## 适用场景

- 在 131GB 内存的 DGX Spark 上本地运行数百 GB 的模型
- 本地起一个兼容 OpenAI 端点的推理 API 服务
- 验证本地推理输出与官方实现的一致性

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  SSD-streaming inference engine that eliminates waiting on the disk and pushes the machine to its limit.
> L76: It needs an NVIDIA DGX Spark (CUDA 13) and Python 3.12 or later.
> L87: `stblarge serve MODEL` starts an HTTP API server on port 8008. It has `/v1/chat/completions`, `/v1/completions`, `/

## 星数曲线

```mermaid
xychart-beta
    title "joyzhang14-14/STBLarge 星数(近 15 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 187
    line [6, 27, 29, 42, 47, 62, 90, 115, 147, 160, 164, 167, 170, 171, 171]
```

2026-12-09 6 → 2026-12-25 171（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `747c28bbf82b` · [字段定义](../../DATASET.md)*
