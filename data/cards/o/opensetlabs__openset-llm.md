# opensetlabs/openset-llm

⭐ 3,284 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/opensetlabs/openset-llm) · 组织维护

**在普通 CPU（无 GPU、8GB 内存）上运行本地 LLM 推理的服务器**

面向 x86-64 CPU 的 LLM 推理引擎，基于 PrismML 的 llama.cpp 分支修改内核与运行时，当前运行 Qwen3.8-27B 三值量化模型（5.95 GB）。提供 OpenAI 兼容 API、内置聊天页面、多请求并发（--multi）与推测解码。安装提供一键脚本、每版本预构建引擎与 ghcr 容器镜像，也可 git clone 后用 cmake/C++ 编译。平台限定 Linux 或 WSL2，CPU 需 AVX-512 或 AVX2，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 GPU、8 GB 内存运行 27B 模型的推理引擎
- OpenAI 兼容 API，现有客户端与 agent 无需改动
- 每版本提供预构建引擎、容器镜像与一键安装脚本
- 支持 AVX2 机器的 256-bit 内核与推测解码、磁盘断点续读

## 适用场景

- 在没有 GPU 的笔记本或云虚拟机上本地运行 27B 级别模型
- 为本地部署的 agent 或现有 OpenAI 客户端提供推理后端
- 在边缘/低成本服务器上离线运行搜索、抽取等 LLM 任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L62: openset-llm is an inference engine for ordinary CPUs; more models and more hardware will follow. Today it runs
> L64: (5.95 GB), on x86 CPUs: fastest with AVX-512, and on our 256-bit kernels where the CPU only has AVX2. It is a set o
> L65: serves an OpenAI-compatible API, so the clients and agents you already use work unchanged.

## 星数曲线

```mermaid
xychart-beta
    title "opensetlabs/openset-llm 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 516 --> 3535
    line [767, 1726, 2181, 2310, 2561, 2936, 3132, 3284]
```

2026-11-26 767 → 2026-12-04 3,284（+2,517）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `25c6e3cf071d` · [字段定义](../../DATASET.md)*
