# enwove/flyx

⭐ 240 · C++ · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**零依赖本地 LLM 推理引擎：单二进制运行 GGUF 模型并提供兼容 API**

以约 60 MB 单文件（Windows exe / Linux tarball）分发的本地 LLM 推理引擎，无需安装依赖，仅要求 NVIDIA 驱动（≥580）。读取 GGUF/NVFP4 模型，内置推测解码（MTP、DSpark、DFlash 等多类 drafter）、原生长上下文（消费级硬件可达 1M）与按 GPU 的内核调优表，自动分配显存/内存布局。提供 OpenAI 与 Anthropic 兼容 API、7 语言 Web 仪表盘（模型管理、对话、吞吐与显存监控）以及 Claude Code/Codex CLI 一键集成。模型架构支持范围有限（Qwen 系列、Inkling-2-Mini、Llama 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件零依赖分发，CUDA 与 C++ 运行时已链接，仅需 NVIDIA 驱动（≥580）
- 内置多类推测解码 drafter 与按 GPU 的内核调优表，自动设定上下文长度与 K/V 精度
- OpenAI 与 Anthropic 兼容 API，带 Web 仪表盘与遥测端点
- 支持 CPU/host offload、LoRA 适配器、图像输入与文档（PDF/Word 等）读取

## 适用场景

- 在没有 CUDA Toolkit/Python 的机器上本地运行 GGUF 模型
- 为 Claude Code、Codex CLI 等编码 agent 提供本地 API 后端
- 在消费级 GPU 上跑长上下文会话并监控显存/吞吐
- 将模型打包为 .flyx 文件或容器化固定部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~60 MB Windows `.exe` — fast speculative decod
> L35: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 
> L33: - **No install, no dependencies, ~60 MB** — CUDA and C++ runtimes are linked in; only the NVIDIA driver (≥ 580) is 

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 262
    line [17, 37, 56, 111, 131, 161, 204, 228, 235, 240]
```

2026-11-25 17 → 2026-12-05 240（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7352728cd462` · [字段定义](../../DATASET.md)*
