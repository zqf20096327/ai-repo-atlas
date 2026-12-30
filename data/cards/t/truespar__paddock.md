# truespar/paddock

⭐ 179 · Rust · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/truespar/paddock) · 组织维护

**面向企业生产环境的 Rust 原生开源模型推理服务器**

Rust 编写的 AI 推理服务器，面向 NVIDIA GPU 与 Apple Silicon，调度器、分页 KV 缓存、内存管理与 CUDA/Metal 内核均在本仓库内实现。提供 OpenAI 与 Anthropic 兼容 API，支持 GGUF 与 safetensors 权重及多种量化格式，内置 Studio 用于浏览与对比模型。定位为组织和公司在 Blackwell 等 GPU 上生产运行开源模型，设计目标为 agentic 负载。macOS 原生应用为 pre-release。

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

- 原生引擎，调度器/分页 KV 缓存/CUDA 与 Metal 内核全部在本仓库
- OpenAI 与 Anthropic 兼容 API，含 Realtime WebSocket 与 MCP 接口
- 支持 FP8/NVFP4/MXFP4/Q8_0/Q4_K 等量化，按张量分发
- 覆盖文本、视觉、图像生成、OCR、语音、嵌入、重排等多类模型

## 适用场景

- 在 RTX 5090/RTX PRO 6000/B200 上生产部署开源模型
- 为多个 coding-agent 会话提供长上下文推理服务
- 通过 Studio 本地对比自托管模型与云模型
- 在 Apple Silicon 上本地运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: AI inference server written in Rust, for NVIDIA GPUs and for Apple Silicon, with an OpenAI and
> L14: It is a native engine and NOT A WRAPPER - the scheduler, the paged KV cache, the memory
> L59: Paddock is aimed at making it easier for organizations and companies to run open models

## 星数曲线

```mermaid
xychart-beta
    title "truespar/paddock 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-30"]
    y-axis "stars" 169 --> 180
    line [170, 172, 173, 174, 175, 176, 177, 178, 179, 179]
```

2026-12-01 170 → 2026-12-30 179（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f32545ea3ce2` · [字段定义](../../DATASET.md)*
