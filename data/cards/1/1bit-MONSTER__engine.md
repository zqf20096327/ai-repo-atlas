# 1bit-MONSTER/engine

⭐ 17 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/1bit-MONSTER/engine) · [官网](https://1bit.gg/) · 个人维护

**为 AMD Strix Halo 提供本地 LLM 推理的一体化引擎与系统镜像**

面向 AMD Ryzen AI MAX+ 395（Strix Halo）Linux 平台的模型无关本地 LLM 推理引擎：通过 AMD HRX 运行时与 Loom 模型程序在 Radeon 8060S iGPU 上服务模型，自研 NPU 运行时支持 XDNA 2 NPU，并作为 Lemonade Server 后端提供 OpenAI 兼容 API。分发方式为 USB 镜像（1bit-os），写入 16GB 以上 U 盘启动即用；也可在已有 Ubuntu 的 Lemonade 上以 lemonade-onebit 包接入。GPU 路线分 Loom 门控模型与其他 GGUF（llama.cpp fork）两条，NPU 支持 Q4NX 与 Ryzen AI NPU 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制引擎，嵌入 Lemonade Server 提供 OpenAI 兼容 API
- GPU 双路线：Loom 门控模型走 loom-serve，其余 GGUF 走 llama.cpp fork（ggml-hrx）
- 自研 NPU 运行时支持 XDNA 2 上的 Q4NX 与 Ryzen AI NPU 包
- USB 镜像启动即用，支持 Secure Boot 与 1bit-install 落盘、1bit-update 更新

## 适用场景

- 在 Strix Halo 设备上用 U 盘启动一个本地 LLM 服务器
- 已有 Lemonade 的 Ubuntu 用户接入该引擎作为后端
- 通过 OpenAI 兼容 API 让局域网客户端调用本地模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: One binary to rule them all. The 1bit engine is a model-agnostic local LLM inference engine for the AMD Ryzen AI
> L15: programs, and on the XDNA 2 NPU through our own NPU runtime, as a backend of AMD's
> L16: Lemonade Server and its OpenAI-compatible API. Boot a USB stick, and the

## 星数曲线

```mermaid
xychart-beta
    title "1bit-MONSTER/engine 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 13, 14, 15, 16, 17, 17]
```

2026-12-02 10 → 2026-12-31 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `839f95e9a0a3` · [字段定义](../../DATASET.md)*
