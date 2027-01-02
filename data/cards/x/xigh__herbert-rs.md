# xigh/herbert-rs

⭐ 56 · Rust · MIT · 推送 2026-11-01 · [GitHub](https://github.com/xigh/herbert-rs) · [官网](https://philippe-anel.fr/en/blog/2026/03/15/herbert-comprendre-avant-optimiser/) · 个人维护

**本地 LLM 推理引擎：为交互使用优化解码速度**

用 Rust 从零实现的本地 LLM 推理引擎，矩阵乘、attention kernel 与量化例程均自行实现（无 GGML/llama.cpp 依赖），含手写 x86-64 汇编 AVX-512 内核、92 个 Metal compute shader 与 31 个 Vulkan GLSL shader。支持 Qwen3 系（dense/MoE/VL）、Mistral/Ministral 系模型的 BF16/INT8/Q4 量化与混合精度。提供 CLI、Anthropic Messages API 兼容 HTTP server 与 Tauri 桌面应用三种形态。README 顶部声明本仓库已停止维护，作者转向按后端拆分的新仓库重写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现全部推理内核：手写 AVX-512 汇编与 Metal/Vulkan compute shader
- BF16/INT8/Q4 量化与同模型混合精度，INT8 KV cache 降低解码带宽
- 支持 dense/MoE/VL 三类架构与多图输入
- 提供 CLI、Anthropic 兼容 HTTP API 与 Tauri 桌面应用

## 适用场景

- 在本机 CPU 或 GPU 上运行 Qwen3/Mistral 系开源模型对话
- 通过 Anthropic Messages API 兼容接口接入本地推理服务
- 长上下文交互场景下复现其基准测试方法学

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: A local LLM inference engine written from scratch in Rust, with hand-written SIMD kernels and GPU compute shaders. 
> L137: ### `herbert-server` — HTTP API
> L152: ### `herbert-desktop` — Desktop App

## 星数曲线

```mermaid
xychart-beta
    title "xigh/herbert-rs 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 46 --> 57
    line [47, 48, 49, 52, 55, 56, 56]
```

2026-12-04 47 → 2027-01-02 56（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `be1ebb1f3637` · [字段定义](../../DATASET.md)*
