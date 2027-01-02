# gregordinary/ggml-rocket

⭐ 31 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gregordinary/ggml-rocket) · 个人维护

**为 Rockchip RK3588 NPU 提供 ggml 后端，加速 llama.cpp/whisper.cpp prefill**

以 libggml-rocket.so 形式构建的 ggml 后端，供 llama.cpp、whisper.cpp 等 ggml 宿主在运行时加载：将 LLM 与 Whisper 的 prefill 卸载到 RK3588 NPU，decode 留在 CPU。通过 GGML_BACKEND_PATH 指向即以 NPU 设备形式出现，支持 F16/F32 与多种量化 GGUF 的即时反量化 prefill，含 MoE 专家路由、int8/int4/bf16 可选路径与 ROCKET_* 环境变量调优。依赖 rocket-userspace 驱动库，需 RK3588 板卡并加载 rocket DRM 驱动，运行需 sudo 权限。README 含大量性能表与逐工作负载调优文档（TUNING/MODELS/MOE 等）。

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

- 加载即用的 ggml 后端，NPU 以设备形式出现，无需改宿主代码
- 支持量化 GGUF 在 NPU 上 prefill，运行时逐权重反量化
- MoE 专家 native-quant 路由与常驻内存预算（ROCKET_QUANT_RESIDENT）
- 提供 TUNING/MODELS/MOE/API/MEASUREMENTS 等配套调优与测量文档

## 适用场景

- 在 RK3588 边缘板卡上运行 LLM 并加速长 prompt 处理
- 在 NPU 上端到端运行 Whisper encoder 做语音转写
- 为 MoE 模型做板卡内存预算与专家放置调优

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L12: ggml-rocket is a drop-in ggml backend for Rockchip NPUs
> L16: It builds as `libggml-rocket.so`, which stock llama.cpp, whisper.cpp and other ggml hosts load at

## 星数曲线

```mermaid
xychart-beta
    title "gregordinary/ggml-rocket 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-19", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-04 29 → 2027-01-02 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c4411e1a9670` · [字段定义](../../DATASET.md)*
