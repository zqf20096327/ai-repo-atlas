# EricLBuehler/mistral.rs

⭐ 7,905 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/EricLBuehler/mistral.rs) · 个人维护

**Rust 实现的 LLM 推理引擎：本地运行多模态模型并暴露 API**

以 Rust 编写的 LLM 推理引擎，支持文本、视觉、视频、音频、语音生成、图像生成与嵌入模型，覆盖 45+ 架构。`mistralrs serve` 同时暴露 OpenAI 兼容 `/v1` 与 Anthropic 兼容 `/v1/messages` 端点，并内置 Web UI、Prometheus 指标、服务端 agentic 循环（工具调用、Python/shell 执行、web 搜索、MCP 客户端）。量化支持 ISQ、GGUF、GPTQ、AWQ、UQFF 等；提供 CLI 安装脚本、Python/Rust SDK 与 GHCR 预构建 Docker 镜像。声明与 Mistral AI 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单引擎支持文本/视觉/视频/音频/语音/图像生成/嵌入
- OpenAI 与 Anthropic 兼容端点，可接入 Claude Code/Codex
- ISQ、GGUF、GPTQ、AWQ、UQFF 等多种量化方式
- Python 与 Rust 双 SDK，GHCR 提供 CPU/CUDA 预构建镜像

## 适用场景

- 本地起服务给编码 Agent（Claude Code/Codex）供模型
- 在 CPU/CUDA/Metal 设备上运行量化后的多模态模型
- 通过 Python 或 Rust SDK 在应用内嵌推理
- 搭建带工具调用与代码执行的 agentic 服务

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L1: mistral.rs - Fast, flexible LLM inference.
> L19: - **Anthropic Messages API**: `mistralrs serve` now exposes Anthropic-compatible `/v1/messages` and `/v1/messages/c
> L166: Text, multimodal, speech, image generation, and embedding models across 45+ architectures. The **supported models 

## 星数曲线

```mermaid
xychart-beta
    title "EricLBuehler/mistral.rs 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7756 --> 7918
    line [7769, 7818, 7823, 7829, 7833, 7837, 7841, 7846, 7845, 7849, 7851, 7852, 7853, 7856, 7866, 7868, 7872, 7875, 7878, 7884, 7887, 7894, 7897, 7902, 7905]
```

2026-11-07 7,769 → 2026-12-07 7,905（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a2951e04b4ae` · [字段定义](../../DATASET.md)*
