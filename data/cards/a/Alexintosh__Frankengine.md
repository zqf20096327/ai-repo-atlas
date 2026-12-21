# Alexintosh/Frankengine

⭐ 19 · C++ · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Alexintosh/Frankengine) · 个人维护

**面向 Blackwell GPU 的 Inkling-2-Mini 推理引擎**

以 C++/CUDA 实现的推理引擎，专门服务 Inkling-2-Mini（30B-A3.6B Looped MoE）模型，支持 RTX 5090/RTX PRO 6000、DGX Spark 单机与双机（TP=2 RoCEv2）、B200/B300 多卡（TP∈{1,2,4,8}）等 Blackwell 硬件。提供 FP8 与 bit-exact lossless（PICO12 + CERT_HEAD）两种精度模式、Vision ON、最高 1M 上下文、OpenAI 兼容 HTTP/SSE 服务器。通过 git clone 下载源码并用 CMake 编译，提供按硬件预设的启动脚本；要求 Linux、CUDA Toolkit 13.0+、NVIDIA 驱动 ≥580。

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

- 支持 FP8 与 100% bit-exact lossless（PICO12 + CERT_HEAD）两种模式
- 提供 OpenAI 兼容 HTTP/SSE 服务器（127.0.0.1:8834/v1）
- 按硬件预设的启动脚本（DGX Spark、RTX 5090、B200/B300 等 profile）
- 支持最高 1M 上下文与 Vision ON

## 适用场景

- 在 RTX 5090 32GB 上以不同 VRAM 预算运行 Inkling-2-Mini
- 用 2x DGX Spark 以 TP=2 RoCEv2 部署双节点推理
- 通过 OpenAI 兼容 API 做高并发 batch 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Frankengine is a C++/CUDA inference engine for **`Inkling-2-Mini` (`30B-A3.6B` Looped MoE)** on NVIDIA Blackwell GPU
> L36: ## Requirements
> L78: All launcher scripts serve an OpenAI-compatible API on `http://127.0.0.1:8834/v1` and follow the same precedence or

## 星数曲线

```mermaid
xychart-beta
    title "Alexintosh/Frankengine 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-21"]
    y-axis "stars" 14 --> 21
    line [15, 17, 19, 20, 19, 19]
```

2026-12-02 15 → 2026-12-21 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cc6b7109f8b0` · [字段定义](../../DATASET.md)*
