# thebasedcapital/ane-infer

⭐ 39 · Rust · MIT · 推送 2026-10-02 · [GitHub](https://github.com/thebasedcapital/ane-infer) · [官网](https://tbcresearch.org/research/ane-infer/) · 个人维护

**在 Apple Silicon 神经引擎上本地运行 LLM 的推理引擎**

用 Rust + Obj-C + Metal 从零实现的 LLM 推理引擎，针对 Qwen3.5（Gated DeltaNet + GQA）混合架构，在 Apple Silicon 上同时使用 ANE、Metal GPU 与 CPU 三种加速器：ANE 批量 prefill（私有 _ANEClient API）、13 个 Metal compute shader 做单 token decode、CPU NEON/AMX 并行 GEMV。读取 GGUF（Q8_0/Q4_0）模型，CLI 提供 generate 等命令。项目自述非生产就绪，私有 API 可能随 macOS 更新失效，仅支持 batch_size=1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ANE 批量 prefill + Metal GPU decode + CPU 并行 GEMV 的三后端混合流水线
- 逆向 ANE 私有 API（_ANEClient、ANE chaining、fused mega-kernels 3.6 TFLOPS）
- 读取 GGUF Q8_0/Q4_0 量化模型，13 个自定义 Metal compute shader 单 command buffer 解码
- CLI 提供文本生成命令（-m/-p/--max-tokens/--temp）

## 适用场景

- 在 M 系列 Mac 上本地生成 Qwen3.5 文本
- 研究 Apple Neural Engine 私有 API 的推理调用方式
- 对比 ANE/GPU/CPU 三后端在 Apple Silicon 上的推理速度与功耗

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Hybrid ANE+Metal+CPU inference engine for LLMs on Apple Silicon.**
> L16: A from-scratch LLM inference engine that runs Qwen3.5-2B on three Apple Silicon accelerators simultaneously:
> L22: No CoreML. No Python. No MLX. Just system frameworks + `objc_msgSend`.

## 星数曲线

```mermaid
xychart-beta
    title "thebasedcapital/ane-infer 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2027-01-01 39 → 2027-01-02 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5ea28bf7fc4e` · [字段定义](../../DATASET.md)*
