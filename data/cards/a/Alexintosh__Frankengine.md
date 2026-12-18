# Alexintosh/Frankengine

⭐ 19 · C++ · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Alexintosh/Frankengine) · 个人维护

**面向 Blackwell GPU 的 Inkling-2-Mini C++/CUDA 推理引擎**

C++/CUDA 编写的推理引擎，服务对象为 Inkling-2-Mini（30B-A3.6B Looped MoE）模型，运行在 NVIDIA Blackwell 系列 GPU（RTX 5090、RTX PRO 6000、DGX Spark、B200/GB200）上。支持 FP8 与位精确无损两种模式、Vision ON、最高 1M 上下文、TP=2 双节点 RoCEv2 张量并行，并提供 OpenAI 兼容的 HTTP/SSE 服务器。通过 git clone 获取源码并经 CMake 构建，提供按硬件分档的启动脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 FP8 与 PICO12 + CERT_HEAD 位精确无损两种精度模式
- 提供 OpenAI 兼容的 HTTP/SSE API 服务器（端口 8834）
- 支持 2× DGX Spark TP=2 RoCEv2 双节点张量并行
- 提供按硬件配置分档的启动脚本与 DRY_RUN 预览

## 适用场景

- 在 RTX 5090 / RTX PRO 6000 上本地部署 Inkling-2-Mini 模型
- 在 2× DGX Spark 双节点上以 TP=2 运行推理服务
- 通过 OpenAI 兼容 API 接入多智能体并发服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: Frankengine — Blackwell CUDA Inference
> L3: Frankengine is a C++/CUDA inference engine for **`Inkling-2-Mini` (`30B-A3.6B` Looped MoE)** on NVIDIA Blackwell GPU

## 星数曲线

```mermaid
xychart-beta
    title "Alexintosh/Frankengine 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-18"]
    y-axis "stars" 14 --> 21
    line [15, 17, 19, 20, 19, 19]
```

2026-12-02 15 → 2026-12-18 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5e9b6cf0b9a4` · [字段定义](../../DATASET.md)*
