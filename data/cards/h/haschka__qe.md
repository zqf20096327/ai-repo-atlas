# haschka/qe

⭐ 38 · C · MIT · 推送 2026-12-12 · [GitHub](https://github.com/haschka/qe) · 个人维护

**针对单一 CPU 机器手工调优的 Qwen3.8-Flash-Next 推理引擎**

qe 是仅运行于 CPU 的 LLM 推理引擎，针对 Qwen3.8-Flash-Next 模型，在一台 Intel Core Ultra 7 265 + 128GB DDR5 的主机上手工调优。自包含 GGUF 读取、量化内核、路由、注意力索引、draft-head 循环、视觉塔和 HTTP 服务器，非 llama.cpp 的 fork 或封装。提供 OpenAI 兼容路由与 SSE 流式，支持图像输入与投机解码（默认关闭）。要求 Linux/x86-64 AVX2+AVX-VNNI、约 95GiB 内存，需在目标机器上以 -march=native 编译，README 声明性能数字不可移植。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自包含推理引擎：GGUF 读取、量化内核、HTTP 服务器均在本仓库内，仅链接 libpthread/libm/libdl
- CPU-only：无 CUDA/Metal/Vulkan/ROCm/OpenCL/SYCL，无 libggml
- 支持图像输入（PNG/JPEG/WebP）与 OpenAI 兼容的 /v1/chat/completions、/v1/completions 路由及 SSE 流式
- 提供 make decode/forward/score 等测量工具与 --report 打印预算

## 适用场景

- 在无 GPU 的大内存 CPU 主机上运行 Qwen3.8-Flash-Next
- 通过 OpenAI 兼容 HTTP 接口向本地应用提供文本与图像推理
- 对特定主机做内核级推理性能测量与调优

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A CPU-only inference engine for `Qwen3.8-Flash-Next`, hand-tuned to one machine:
> L136: - A C17 compiler and GNU make. No other dependency: no cmake, no curl, no
> L168: Routes: `/health`, `/v1/models`, `/v1/chat/completions`, `/v1/completions`, and

## 星数曲线

```mermaid
xychart-beta
    title "haschka/qe 星数(近 8 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-21"]
    y-axis "stars" 9 --> 40
    line [11, 24, 30, 35, 36, 37, 38, 38]
```

2026-12-06 11 → 2026-12-21 38（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `999d6792f927` · [字段定义](../../DATASET.md)*
