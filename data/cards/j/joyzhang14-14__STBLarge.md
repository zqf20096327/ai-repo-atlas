# joyzhang14-14/STBLarge

⭐ 164 · Cuda · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/joyzhang14-14/STBLarge) · 个人维护 · 中文 README

**在小内存机器上以 SSD 流式推理运行大模型的引擎**

面向单台 NVIDIA DGX Spark（131 GB 内存）等小内存设备的推理引擎，通过 SSD 流式读取专家权重、I/O 调度与 GPU 工程减少磁盘等待，不依赖量化而保持官方权重精度输出。提供 stblarge run 一条命令完成模型下载、转换与终端聊天，stblarge serve 提供 /v1/chat/completions 等 OpenAI 风格 HTTP API（含流式与工具调用），支持并行槽位、专家缓存与前缀复用等参数。主要在 DGX Spark 上开发测试，也展示了两机集群的基准。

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

- SSD 流式推理，单卡 131 GB 内存可运行 328–510 GB 下载量的模型
- stblarge run 一步完成下载、转换、断点续传与聊天
- serve 提供 /v1/chat/completions、/v1/responses、/v1/messages 等端点，含流式与工具调用
- 以官方权重逐位对齐验证输出质量，不量化

## 适用场景

- 在小内存工作站上以完整精度运行数百 GB 的大模型
- 通过本地 HTTP API 接入自己的应用或客户端
- 将两台机器连成集群提高解码速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  SSD-streaming inference engine that eliminates waiting on the disk and pushes the machine to its limit.
> L76: It needs an NVIDIA DGX Spark (CUDA 13) and Python 3.12 or later.
> L87: `stblarge serve MODEL` starts an HTTP API server on port 8008. It has `/v1/chat/completions`, `/v1/completions`, `/

## 星数曲线

```mermaid
xychart-beta
    title "joyzhang14-14/STBLarge 星数(近 10 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 175
    line [6, 27, 29, 42, 47, 62, 90, 115, 147, 160]
```

2026-12-09 6 → 2026-12-19 160（+154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6dc33a63e0d1` · [字段定义](../../DATASET.md)*
