# Lourdle/cosyvoice.cpp

⭐ 66 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Lourdle/cosyvoice.cpp) · 个人维护 · 中文 README

**CosyVoice3 TTS 的 C++/GGML 推理实现，含 CLI 与 API 服务**

Python CosyVoice 推理管线的非官方 C++/GGML 移植，当前聚焦 CosyVoice3，支持 zero-shot、instruct、cross-lingual 三种 TTS 模式与流式输出。提供核心推理库、CLI 合成工具、兼容 OpenAI Speech API 的服务器（内嵌 WebUI）与 GGUF 量化工具四个组件。依赖外部 llama.cpp 发布的 GGML 1.x 库，支持 CPU/CUDA/Metal/Vulkan/SYCL 等后端，提供预编译二进制与源码构建两种获取方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI Speech API 的服务器端点与内嵌 WebUI
- 流式 TTS 与 DiT KV Cache、KV 量化等推理优化
- 内置 quantize 工具生成 Q2_K 至 F16 量化模型
- CPU/CUDA/Metal/Vulkan/SYCL/OpenCL 多后端

## 适用场景

- 本地运行 CosyVoice3 做文本转语音合成
- 给应用提供 OpenAI Speech 兼容的 TTS API
- 把参考音频编码一次后在多次合成中复用

## 场景标签

`语音合成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L14: C++/GGML port of the Python CosyVoice inference pipeline, currently focused on **CosyVoice3**.
> L19: - A core C/C++ inference library (`cosyvoice`)
> L46: |**Multiple Backends**|CPU, CUDA, Metal, Vulkan, SYCL (see Backend Test Status)|

## 星数曲线

```mermaid
xychart-beta
    title "Lourdle/cosyvoice.cpp 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-21", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 55 --> 67
    line [58, 56, 58, 59, 60, 61, 62, 63, 64, 65, 66, 66]
```

2026-11-02 58 → 2026-12-05 66（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2db5d5e2d862` · [字段定义](../../DATASET.md)*
