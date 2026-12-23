# Weschera/mlx-exl3

⭐ 8 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Weschera/mlx-exl3) · 个人维护

**Apple Silicon 上的 EXL3 量化模型推理运行时与 OpenAI 兼容服务器**

基于 MLX 与自研融合 Metal 内核的推理运行时，用于在 Apple Silicon 上加载并生成 ExLlamaV3（EXL3）量化模型输出，含 GLM-5.3-Flash 专属架构支持。提供 OpenAI 兼容服务器（/v1/chat/completions 等）与命令行 generate/bench/info 子命令，支持 MTP/N-gram/外部草稿模型三种投机解码路径、1–8 bpw 全码本量化格式、macOS F_NOCACHE 流式加载与内存上限护栏。安装使用 uv sync，运行依赖 Apple Silicon 硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器，支持 SSE、tool_call 解析与多轮前缀 KV/KDA/MTP 缓存复用
- MTP、N-gram、外部草稿模型三种无损投机解码路径
- 支持全部 EXL3 码本与 1–8 bpw 整数/半整数比特率
- macOS 内存护栏，按 max_recommended_working_set_size 自动设限

## 适用场景

- 在 Apple Silicon Mac 上本地运行 EXL3 量化大模型并生成文本
- 为 Hermes Agent 或 OpenAI SDK 提供本地推理端点
- 测试不同比特率与内核配置的解码速度

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Native Apple Silicon (**MLX + custom fused Metal kernels**) inference runtime and OpenAI-compatible server for **ExL
> L19: - **OpenAI-compatible server (Spark Bench v7.1 verified):** Ready for **Hermes Agent**, OpenAI SDKs, and agentic ha

## 星数曲线

```mermaid
xychart-beta
    title "Weschera/mlx-exl3 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-23"]
    y-axis "stars" 5 --> 9
    line [6, 8, 8]
```

2026-12-14 6 → 2026-12-23 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6bbd126be85c` · [字段定义](../../DATASET.md)*
