# zach0028/oxil

⭐ 320 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护

**Apple Silicon 本地 LLM 推理引擎：低层优化长上下文与即时恢复**

用 Rust 编写、面向 Apple Silicon（M1–M6）的本地 LLM 推理引擎，提供 Direct Metal 4 通用运行时、MLX safetensors、自有 FITQ/LDLQ 量化与零拷贝 GGUF v3 加载。围绕长上下文编程 agent 场景设计：SSD 冷恢复、热会话池、连续批处理、MTP/DFlash2 投机解码，以及 OpenAI 与 Anthropic 兼容 API 端点，供 Claude Code、OpenCode、Codex 等客户端本地接入；另含多模态（图片/视频/ASR）与 oxil bench 评测榜单。以独立二进制与源码形式分发，文档提供 brew 安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 MLX safetensors、FITQ/LDLQ 与零拷贝 GGUF v3 多格式加载
- 提供 OpenAI /v1/chat/completions、/v1/responses 与 Anthropic /v1/messages 兼容端点
- SSD 冷恢复与 HotSession 池支持 500K-1M 上下文的服务器重启后快速恢复
- 内置图片、视频（含音频）与 Cohere Transcribe ASR 引擎，及 oxil bench --eval --share 榜单

## 适用场景

- 在 48-64 GB 内存 Mac 上本地运行长上下文编程 agent 会话
- 为 Claude Code/OpenCode 等客户端提供完全离线的本地推理后端
- 对本地模型做量化质量与吞吐评测并提交社区榜单

## 场景标签

`推理引擎` `模型量化` `模型评测` `语音识别` · 领域:评测与运维

## 证据(README 行号)

> L1: OXIL — Low-level LLM engine pushing Apple Silicon to its limits.
> L25: Running long-context coding agents (`OpenCode`, `Claude Code`) locally on a 64 GB MacBook hits three walls fast:
> L35: > - **Stabilized MLX + FITQ + Universal Metal 4**: **`Mistral 5 Nano 95B`** (`26.0 GiB` `OXIL Lite`, `34.94 GiB` `Q

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 13 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 350
    line [14, 52, 57, 66, 73, 86, 127, 159, 172, 193, 275, 301, 320]
```

2026-12-14 14 → 2026-12-27 320（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8c361c722e7f` · [字段定义](../../DATASET.md)*
