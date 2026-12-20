# truespar/paddock

⭐ 178 · Rust · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/truespar/paddock) · 组织维护

**Rust 原生推理服务器：NVIDIA/Apple Silicon 上运行开放模型**

用 Rust 编写的推理服务器，自带调度器、分页 KV cache、内存管理与 CUDA/Metal 内核，非封装实现。提供 OpenAI 与 Anthropic 兼容 API，覆盖 chat、responses、embeddings、图像生成、音频转录、rerank、对齐、说话人分离及 MCP 接口；支持 GGUF 与 safetensors 权重及 FP8/NVFP4/MXFP4/Q8/Q4 等量化。附带内置 Web Studio 用于下载、运行、并排对比模型。面向在 NVIDIA GPU 上生产运行开放模型的组织，macOS 原生应用为 pre-release。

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

- OpenAI 与 Anthropic 兼容 API，含 Realtime WebSocket 与 MCP 接口
- 原生引擎：调度器、paged KV cache、CUDA/Metal 内核均在仓库内
- 支持 GGUF 与 safetensors，量化覆盖 FP8/NVFP4/MXFP4/Q8_0/Q4 系列
- 内置 Studio 可将本地模型与 OpenRouter 等云端模型并排对比

## 适用场景

- 在 RTX 5090/RTX PRO 6000/B200 等卡上运行开放模型服务
- 通过 OpenAI/Anthropic 兼容 API 接入现有应用
- 在 Studio 中并排对比本地模型与云端模型
- 多编码 agent 会话共享长上下文前缀的服务场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: AI inference server written in Rust, for NVIDIA GPUs and for Apple Silicon, with an OpenAI and
> L17: Two binaries, paddock-runner is what runs models and is really the only thing needed but we made
> L215: **APIs.** OpenAI chat completions, completions, the Responses API, embeddings,

## 星数曲线

```mermaid
xychart-beta
    title "truespar/paddock 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 164 --> 179
    line [165, 167, 170, 169, 170, 172, 173, 174, 175, 176, 177, 178, 178]
```

2026-11-21 165 → 2026-12-20 178（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8382c5f65951` · [字段定义](../../DATASET.md)*
