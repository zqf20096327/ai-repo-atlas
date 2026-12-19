# zach0028/oxil

⭐ 86 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护 · 中文 README

**面向 Apple Silicon 的 Rust/Metal 本地 LLM/VLM 推理引擎**

用 Rust + C++20 基于 libmlx 并手写 Metal kernel 的本地推理引擎，面向在 MacBook 上运行长上下文编码 Agent 的场景。README 以基准测试为主体，覆盖吞吐、首 token 延迟、~1M 上下文的 KV 内存与 NVMe 断点恢复、连续批处理（B=1..32）、图片与视频视觉输入，并以 BF16 参考 logits、HumanEval 与 NIAH 测试做质量门控。当前版本（v0.1.9）支持 Qwen4-35B-A3B 与 Mistral 5 Nano 95B-A7B 两个模型检查点，产物为独立二进制 oxil-server，无 Python 依赖。基准数据均由 2021 M1 Max 64 GB 测得，其他机型依赖社区报告。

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

- Rust/C++20 + 手写 Metal kernel，独立二进制无 Python/transformers 依赖
- 无损推测解码（DFlash2/MTP）与 TQ4 KV 量化、PLE mmap 内存卸载
- 原生图片与视频视觉输入及 Anthropic /v1/messages 与 OpenAI SSE 兼容接口
- B=1..32 连续批处理与 NVMe SSD 断点恢复

## 适用场景

- 在 MacBook 上本地跑长上下文编码 Agent（如 Claude Code/OpenCode）
- 本地多模态推理：识别图片与视频内容
- 64 GB 统一内存内运行约百万 token 上下文的会话

## 场景标签

`推理引擎` `多模态` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Low-level LLM &amp; VLM inference engine pushing Apple Silicon to its limits.
> L4:  Written in Rust + C++20 over <code>libmlx</code> with hand-written Metal kernels.
> L17: Running long-context coding agents (`OpenCode`, `Claude Code`) locally on a 64 GB MacBook hits three walls fast:

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 78
    line [14, 52, 57, 66, 73]
```

2026-12-14 14 → 2026-12-19 73（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7724d253ab90` · [字段定义](../../DATASET.md)*
