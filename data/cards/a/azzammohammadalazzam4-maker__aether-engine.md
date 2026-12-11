# azzammohammadalazzam4-maker/aether-engine

⭐ 6 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/azzammohammadalazzam4-maker/aether-engine) · 个人维护

**从零用纯 Rust 实现的本地 CPU LLM 推理引擎**

单二进制、仅依赖 Rust std 的本地 LLM 推理引擎：自行解析 GGUF v2/v3 文件、按名称检测 llama 架构并拒绝其他架构、逐行反量化 12 种 GGML 块格式、以分块 prefill + KV cache 在 CPU 上逐 token 生成（temperature/top-k/top-p/重复惩罚采样）。输出面为九命令 CLI 与 OpenAI 兼容 loopback HTTP 服务（SSE 流式）。目前仅 CPU 后端有实现，GPU/NPU 后端为脚手架；解码速度为个位数 tok/s，无 SIMD 内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- GGUF v2/v3 解析与 12 种量化块格式的逐行反量化
- 仅依赖 Rust std，零第三方运行时依赖，可离线构建
- OpenAI 兼容 HTTP 服务（loopback 默认）与 SSE 流式输出
- 硬件探测、内存预算规划与后端能力路由（无静默回退）

## 适用场景

- 在本机 CPU 上以 OpenAI 兼容接口运行 GGUF 模型
- 审计推理全路径的端到端实现细节
- 读取 GGUF 元数据并在加载前检查内存预算

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4: No llama.cpp wrapper, no mock kernels: the runtime loads a real GGUF model,
> L40: The output surface is the CLI (`run`, `logits`, `bench`, `diagnostics`, …) or the
> L83: |`aether-api`|OpenAI-compatible HTTP server (std only, loopback default)|

## 星数曲线

```mermaid
xychart-beta
    title "azzammohammadalazzam4-maker/aether-engine 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-11 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f97653597bf3` · [字段定义](../../DATASET.md)*
