# gregordinary/ggml-rocket

⭐ 30 · C++ · MIT · 推送 2026-12-01 · [GitHub](https://github.com/gregordinary/ggml-rocket) · 个人维护

**Rockchip NPU 的 ggml 后端：加速 llama.cpp/whisper.cpp 的 prefill**

面向 Rockchip RK3588 的可运行时加载 ggml 后端，编译为 libggml-rocket.so，通过 rocket DRM 驱动把 LLM 与 Whisper 的 prefill 卸载到 NPU；decode 保留在 CPU。以 GGML_BACKEND_PATH 方式接入原版 llama.cpp、whisper.cpp 与 transcribe.cpp 等 ggml 宿主。支持 F16/量化 GGUF 的 prefill、MoE 专家卸载与可选 int8/int4/bf16 路线，提供 ROCKET_* 环境变量调优与内存驻留配置。README 声明该项目主要由 AI（Claude）开发，无质量与更新频率保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 drop-in 后端形式接入原版 llama.cpp/whisper.cpp，NPU 显现为 ggml 设备
- 卸载 prefill GEMM、attention 与 MoE 专家，decode 留在 CPU
- 支持 F16/量化 GGUF、int8/int4/bf16 可选路线与 ROCKET_QUANT_RESIDENT 内存调优
- 附 TUNING/MODELS/MOE/API 等多份配置与测量文档

## 适用场景

- 在 RK3588 开发板上用 NPU 加速 LLM 推理的 prefill
- 在板端跑 Whisper 语音转写并加速编码器
- 在边缘设备上对多款开源模型做本地推理调优

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: ggml-rocket is a drop-in ggml backend for Rockchip NPUs
> L16: It builds as a runtime-loadable `libggml-rocket.so` for stock llama.cpp, whisper.cpp and other
> L18: `GGML_BACKEND_PATH` at it, and the NPU appears as a ggml device, as ggml's own BLAS backend does.

## 星数曲线

```mermaid
xychart-beta
    title "gregordinary/ggml-rocket 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-19", "2026-12-21"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-22 28 → 2026-12-21 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `643e8f797b43` · [字段定义](../../DATASET.md)*
