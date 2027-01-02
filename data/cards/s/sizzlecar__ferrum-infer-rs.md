# sizzlecar/ferrum-infer-rs

⭐ 25 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sizzlecar/ferrum-infer-rs) · [官网](https://ferrum.pandaailabs.com/) · 组织维护 · 中文 README

**单二进制 Rust 推理引擎，服务文本/图像/视频生成**

Ferrum 以单个 Rust 二进制提供 LLM 文本、图像生成/编辑与音视频 DiT 推理，无 Python 运行时。运行于 Apple Silicon（Metal）、NVIDIA CUDA 与 CPU，提供 CLI、OpenAI 兼容 HTTP API 与内置 /playground UI，支持连续批处理与 SLO 约束的吞吐优化。安装通过一条 shell 命令完成并校验 release checksum；文本服务不需 cuDNN/FFmpeg，CUDA 图像需 cuDNN 9，视频需 FFmpeg 与 ffprobe。README 附大量与 llama.cpp、vLLM、FastVideo 在 RTX 5090 上的成对基准数据及抽样规则说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、零 Python 依赖，一条命令安装（macOS/Linux/Windows）
- OpenAI 兼容 API：Chat Completions、Responses、SSE 流式、tool calling、JSON Schema
- 文本/图像/视频三类推理统一服务，支持连续批处理
- 内置 /playground UI 与 bearer 认证选项

## 适用场景

- 在本地或服务器上部署 OpenAI 兼容的 LLM 服务
- 批量生成与编辑图像（多参考图编辑）
- RTX 5090 等显卡上运行音视频生成模型

## 场景标签

`图像生成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L14: **Text, image, and video inference in a single Rust binary — no Python runtime.**
> L16: Ferrum runs on Apple Silicon (Metal), NVIDIA CUDA (SM89/SM120), and CPU, exposing a CLI, OpenAI-compatible HTTP API
> L18: - **Single binary, zero Python**: Install with one shell command on macOS, Linux, or Windows; text serving requires

## 星数曲线

```mermaid
xychart-beta
    title "sizzlecar/ferrum-infer-rs 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-12-03 22 → 2027-01-02 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `254746814c77` · [字段定义](../../DATASET.md)*
