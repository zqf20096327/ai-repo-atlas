# truespar/paddock

⭐ 179 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/truespar/paddock) · 组织维护

**面向 NVIDIA/Apple Silicon 的 Rust 原生推理服务器**

用 Rust 编写的开源模型推理服务器，调度器、分页 KV cache、内存管理与 CUDA/Metal 内核均在本仓库内实现，定位为非封装的原生引擎。提供 OpenAI 与 Anthropic 兼容 API 及内置 Studio 用于探索和对比模型；覆盖文本、视觉、语音、OCR、图像生成、嵌入/重排等多种任务 API。支持 GGUF 与 safetensors 权重及 FP8/NVFP4/MXFP4 等量化格式。NVIDIA 侧面向 Blackwell 与 Ampere 卡，部分架构标记 UNVALIDATED；macOS 原生应用为 pre-release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 与 Anthropic 兼容 API，含批量、Realtime WebSocket、嵌入与图像生成
- 支持 GGUF 与 safetensors，FP8/NVFP4/MXFP4/Q8/Q4 等量化按张量分发
- 内置 Studio 可对比本地与云端模型（经 OpenRouter 等 endpoint）
- macOS 提供 Swift 原生应用，使用自研 Metal 后端

## 适用场景

- 在本地 GPU 或 Mac 上通过 OpenAI 兼容 API 服务开源模型
- 为多个 coding agent 会话提供长上下文推理服务
- 用 Studio 对比本地模型与云端模型的表现
- 运行转录、OCR、人脸识别、分割等专用模型 API

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: AI inference server written in Rust, for NVIDIA GPUs and for Apple Silicon, with an OpenAI and
> L14: It is a native engine and NOT A WRAPPER - the scheduler, the paged KV cache, the memory
> L17: Two binaries, paddock-runner is what runs models and is really the only thing needed but we made

## 星数曲线

```mermaid
xychart-beta
    title "truespar/paddock 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-22", "2027-01-02"]
    y-axis "stars" 169 --> 180
    line [170, 172, 173, 174, 175, 176, 177, 178, 179, 179]
```

2026-12-04 170 → 2027-01-02 179（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `81c564fae16f` · [字段定义](../../DATASET.md)*
