# skipauthenticate/torch

⭐ 10 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/skipauthenticate/torch) · 个人维护

**在 Jetson AGX Orin 上本地运行 MoE LLM 的推理引擎**

面向 NVIDIA Jetson AGX Orin 64 GB 单一设备的本地 LLM 推理引擎：以 GGUF 格式运行 Qwen4-35B-A3B 与 Qwen3.8-Flash-Next，提供 OpenAI 兼容的 chat API 服务器，支持流式输出、思考内容、工具调用、最多 262,144 token 上下文、--slots 并发请求，以及 Qwen4-35B-A3B 的图像输入。内核与默认参数针对该设备的统一内存与 NVMe 调优；采用投机解码与专家按需从 NVMe 读取的机制，声明输出与 GGUF 模型文件计算结果精确一致。安装脚本从源码构建并下载约 83.6 GB 模型文件，需约 85 GB NVMe 空间与 JetPack 7 (CUDA 13)。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 chat API 服务器（127.0.0.1:8080/v1），支持流式、思考内容与工具调用
- 声明精确推理：投机解码只改变速度不改变 token 输出
- 专家模型按需从 NVMe 读取，常用专家常驻内存
- 支持 --slots 并发、--fast-prefill 加速 prefill、图像输入（base64 data URL）

## 适用场景

- 在 Jetson AGX Orin 上离线运行本地 LLM 服务
- 为边缘设备上的应用与 agent 提供私有 OpenAI 兼容 API
- 长上下文文档处理（最高 262,144 token 上下文）
- 带图像理解的多模态边缘推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  A fast, exact local LLM engine for the NVIDIA Jetson.
> L16: chat API, so your apps, agents and coding tools get a private, offline LLM at the edge. Every CUDA kernel and defau
> L73: Then talk to it like any OpenAI-compatible server at `http://127.0.0.1:8080/v1`:

## 星数曲线

```mermaid
xychart-beta
    title "skipauthenticate/torch 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 10
    line [3, 5, 8, 9, 9]
```

2026-12-10 3 → 2026-12-30 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `4c783fa3981c` · [字段定义](../../DATASET.md)*
