# sahenjp/siliex

⭐ 4 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sahenjp/siliex) · 个人维护

**纯 Rust 零依赖的 GGUF LLM 推理引擎，多后端运行**

以纯 Rust 实现的本地推理引擎，Cargo 依赖列表为空，运行 dense 与部分 MoE 的 GGUF 模型；GPU 驱动在运行时动态加载。后端覆盖 CPU SIMD（AVX2/AVX-512/NEON）、CUDA PTX（无需 CUDA SDK 构建）、AMD HIP/ROCm 与 OpenCL 1.2+，支持自动回退。提供 serve 子命令开放 OpenAI 兼容 API 与离线浏览器 Playground，支持流式输出、JSON 约束解码、投机解码、连续批量和 KV 压缩（PHOTON/RecGen），并内置图像生成的 VRAM 分区。需用 cargo 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 Cargo 依赖，GPU 驱动运行时动态加载，CUDA PTX 构建无需 CUDA SDK
- CPU/CUDA/HIP/OpenCL 四种后端，含自动回退与分层部分 offload
- OpenAI 兼容 API、SSE 流式、连续批量与 MoE 热专家缓存
- 投机解码（LayerSkip self-spec 与 draft model）与 KV 缓存压缩

## 适用场景

- 在无 CUDA SDK 的环境下编译并运行 GPU 推理服务
- 消费级/AMD/多平台 GPU 上本地运行 GGUF 模型并开放 OpenAI 兼容接口
- 需要 JSON 约束输出、投机解码或 KV 压缩的推理实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: `siliex` runs dense and supported mixture-of-experts GGUF language models on CPU, CUDA, AMD HIP, or OpenCL. The Carg
> L25: `--backend auto` tries CUDA, HIP, OpenCL, and CPU in that order. `--backend cuda` falls back to OpenCL and CPU. `--
> L93: `serve` exposes an OpenAI-compatible API and a browser playground at `http://127.0.0.1:8080/` with the command abov

## 星数曲线

```mermaid
xychart-beta
    title "sahenjp/siliex 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `68eab75beac0` · [字段定义](../../DATASET.md)*
