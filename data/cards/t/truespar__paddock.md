# truespar/paddock

⭐ 179 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/truespar/paddock) · 组织维护

**为在 NVIDIA/Apple Silicon 上运行开源模型的组织提供 Rust 原生推理服务器**

用 Rust 编写的开源模型推理服务器，自带调度器、paged KV cache、CUDA 与 Metal 内核，自称非封装（not a wrapper）。提供 OpenAI 与 Anthropic 兼容 API，覆盖文本、视觉、图像生成、语音转录/合成、嵌入、重排、人脸、分割、OCR 等端点；含 paddock-runner 与 paddock 两个二进制及内置 Studio。面向需要在生产环境运行开源模型的组织，主要目标硬件为 Blackwell GPU，Ampere 经测试支持；macOS 原生应用为 pre-release。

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

- OpenAI 与 Anthropic 兼容 API，含 batch API、Realtime WebSocket 与 MCP 接口
- 支持 GGUF 与 safetensors 权重，量化覆盖 FP8/NVFP4/MXFP4/Q8_0/Q4_K 系列
- paged KV cache、continuous batching、radix prefix caching 与 host RAM/disk KV offload
- 内置 Studio 用于模型浏览、比较与 OpenRouter 等云端模型对照测试

## 适用场景

- 组织在生产环境（RTX 5090/RTX PRO 6000/B200 等）部署运行开源模型
- 通过 OpenAI/Anthropic 兼容 API 为编码 agent 等多会话长上下文工作负载提供服务
- 在 Apple Silicon 上通过 Metal 后端与原生 macOS 应用运行模型
- 用内置 Studio 测试本地模型并与 OpenRouter 云端模型对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: AI inference server written in Rust, for NVIDIA GPUs and for Apple Silicon, with an OpenAI and
> L17: Two binaries, paddock-runner is what runs models and is really the only thing needed but we made
> L56: Paddock is aimed at making it easier for organizations and companies to run open models

## 星数曲线

```mermaid
xychart-beta
    title "truespar/paddock 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-22", "2027-01-01"]
    y-axis "stars" 169 --> 180
    line [170, 172, 173, 174, 175, 176, 177, 178, 179, 179]
```

2026-12-03 170 → 2027-01-01 179（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e7d1da9920ed` · [字段定义](../../DATASET.md)*
