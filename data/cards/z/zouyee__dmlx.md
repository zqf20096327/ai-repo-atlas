# zouyee/dmlx

⭐ 63 · Zig · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/zouyee/dmlx) · 个人维护

**Apple Silicon 本地推理运行时：以内存受限方式运行大模型**

dmlx 是用 Zig 编写的 Apple Silicon 本地推理运行时，底层经 mlx-c 调用 Apple MLX、配合自定义 Metal 内核，另为 SSD 流式加载 MoE 模型提供独立原生前缀路径。三条主打路径针对特定 Qwen/DeepSeek 模型做了投机解码与 ANE 分割 prefill 基准；其余注册架构为兼容路径。服务端暴露 OpenAI 与 Anthropic 两种 API，带 harness 配置生成命令。仅支持 macOS Apple Silicon；从源码构建需 Zig 与 mlx-c。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Zig 控制的推理/服务栈，服务进程无需 Python 运行时
- OpenAI Chat Completions 与 Anthropic Messages 双 API（含 tools 与流式）
- dmlx connect 输出 Claude Code/Codex/aider/Cline 等 harness 配置
- SSD 流式专家加载，使 284B MoE 检查点在 48GB 统一内存内运行

## 适用场景

- 在 48GB Mac 上以受限内存运行超统一内存的 MoE 模型
- 为本地 agent harness 提供带工具与流式的推理服务端
- 多轮会话复用共享前缀 KV 快照以降低 prefill 开销

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A Zig inference runtime for Apple Silicon, built for model-specific speculative decoding and memory-bounded local ex
> L13: `dmlx` runs local language models through a Zig-controlled serving and inference stack backed by Apple MLX, custom 
> L51: - OpenAI Chat Completions **and** Anthropic Messages APIs (tools + streaming)

## 星数曲线

```mermaid
xychart-beta
    title "zouyee/dmlx 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 60 --> 64
    line [61, 62, 61, 62, 63, 63]
```

2026-11-11 61 → 2026-12-10 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f12de70743b6` · [字段定义](../../DATASET.md)*
