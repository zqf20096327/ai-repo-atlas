# G0ldd1/ruby-gfx906

⭐ 51 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/G0ldd1/ruby-gfx906) · 个人维护

**在 AMD gfx906 GPU（MI50 等）上运行 GGUF 模型的推理引擎**

面向持有 MI50/MI60/Radeon VII 等 gfx906 显卡的用户，提供自研 GPU kernel 的本地 LLM 推理：加载时无损重排 GGUF 权重，含原生量化 matvec、int8 prefill GEMM、MTP 投机解码等机制，每个 kernel 用 KLD 门限与 llama.cpp 同文件校验。服务端为 OpenAI 兼容 API，支持流式、工具调用与 /metrics；提供预构建 Docker 镜像（内含仍支持 gfx906 的 ROCm），也支持基于 CMake/ROCm 的原生编译。当前一次处理一个请求（Qwen3.8 最多 4 路并发），多 GPU 支持尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 gfx906 GPU kernel 与加载时无损权重重排
- MTP 无损投机解码，OpenAI 兼容服务端（流式/工具调用/thinking/metrics）
- 预构建 Docker 镜像，主机只需 amdgpu 驱动
- 每个 kernel 以 KLD 门限对照 llama.cpp 校验

## 适用场景

- 在二手 MI50 上本地跑 Qwen 系列 GGUF 模型
- 给 Open WebUI/SillyTavern 等客户端提供本地 OpenAI 兼容后端
- 需要可复现基准（logs/bench 脚本）验证推理质量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: Ruby runs GGUF models on gfx906 with its own GPU kernels: native-quant matvecs, int8 prefill GEMMs, fused Gated
> L18: an OpenAI-compatible API.
> L108: - **Server:** OpenAI-compatible, streaming, tool calls, thinking, `/metrics`

## 星数曲线

```mermaid
xychart-beta
    title "G0ldd1/ruby-gfx906 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4 --> 55
    line [8, 9, 16, 21, 23, 26, 32, 40, 44, 51]
```

2026-12-07 8 → 2026-12-18 51（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0b6be4f32155` · [字段定义](../../DATASET.md)*
