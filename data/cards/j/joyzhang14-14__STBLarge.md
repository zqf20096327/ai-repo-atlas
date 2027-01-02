# joyzhang14-14/STBLarge

⭐ 178 · Cuda · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/joyzhang14-14/STBLarge) · 个人维护 · 中文 README

**在小内存机器上以 SSD 流式运行大模型的推理引擎**

SSD 流式推理引擎，面向内存有限的 NVIDIA DGX Spark 机器运行高精度大模型：不经量化、保留官方权重全部比特位，通过 GPU 工程、I/O 调度与运行时设计提速，并与官方实现逐位比对输出验证。提供 stblarge run 命令下载、转换并进入终端聊天，stblarge serve 启动带 /v1/chat/completions 等端点的 HTTP API 服务器，支持流式、工具调用与并行槽位（限特定模型权重）。需 CUDA 13、Python 3.12+，主要在单台 DGX Spark 上开发测试，另有双机 200G 连接的集群方案文档。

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

- 不量化权重，保持官方发布权重的精确比特并逐位验证输出
- stblarge serve 提供 /v1/chat/completions、/v1/completions、/v1/responses、/v1/messages 端点，支持流式与工具
- stblarge run 一条命令完成下载、转换、断点续传与聊天
- 支持双 DGX Spark 经 200G 连接的集群部署（docs/cluster）

## 适用场景

- 在 128GB 内存级设备上全精度运行 300GB+ 的大模型
- 本地启动 OpenAI 风格 API 服务供其他应用调用
- 两台机器互联扩展以提升解码速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  SSD-streaming inference engine that eliminates waiting on the disk and pushes the machine to its limit.
> L80: It needs an NVIDIA DGX Spark (CUDA 13) and Python 3.12 or later.
> L91: `stblarge serve MODEL` starts an HTTP API server on port 8008. It has `/v1/chat/completions`, `/v1/completions`, `/

## 星数曲线

```mermaid
xychart-beta
    title "joyzhang14-14/STBLarge 星数(近 18 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 195
    line [6, 27, 29, 42, 47, 62, 90, 115, 147, 160, 164, 167, 170, 171, 172, 174, 178, 178]
```

2026-12-09 6 → 2027-01-02 178（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `a46c9853ca1e` · [字段定义](../../DATASET.md)*
