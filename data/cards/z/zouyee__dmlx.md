# zouyee/dmlx

⭐ 63 · Zig · MIT · 推送 2026-12-08 · [GitHub](https://github.com/zouyee/dmlx) · 个人维护

**面向 Apple Silicon 的 Zig 本地 LLM 推理运行时与服务端**

dmlx 用 Zig 实现本地语言模型的推理与服务栈，底层接 Apple MLX（经 mlx-c）、自定义 Metal 内核，并为 MoE 模型提供从 SSD 流式读取专家权重的原生路径。三条旗舰路径分别针对 Qwen4-35B（DFlash2 投机解码+ANE/GPU 混合预填充）、Qwen3.8-27B（MTP 投机解码）与 DeepSeek V4 Flash 284B（48GB 统一内存预算内运行）。服务端暴露 OpenAI 与 Anthropic 两类 API，支持工具调用与流式输出，面向 agent harness 场景。项目自述为实验状态；仅旗舰配置经过基准测试，其他架构为兼容路径。macOS/Apple Silicon 专用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型感知的投机解码：专用 MTP head、GPU 链式起草、事务性提交/回滚与自适应深度控制
- SSD 流式专家读取：284B MoE 检查点在 48GB 统一内存预算内运行
- 服务端同时提供 OpenAI Chat Completions 与 Anthropic Messages API，附 dmlx connect 生成 Claude Code/Codex/aider/Cline 配置
- 服务进程不依赖 Python 运行时；发布包捆绑 libmlx 与 Metal 库

## 适用场景

- 在 Mac 上通过 OpenAI/Anthropic 兼容 API 本地服务大模型供 agent 使用
- 在 48GB 内存预算内运行超大规模 MoE 模型
- 研究投机解码（MTP/DFlash2）与 ANE+GPU 混合预填充

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A Zig inference runtime for Apple Silicon, built for model-specific speculative decoding and memory-bounded local ex
> L13: `dmlx` runs local language models through a Zig-controlled serving and inference stack backed by Apple MLX, custom 
> L21: > **Project status:** experimental. The flagship configurations below are benchmarked and exercised regularly. Othe

## 星数曲线

```mermaid
xychart-beta
    title "zouyee/dmlx 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-08"]
    y-axis "stars" 60 --> 63
    line [61, 62, 61, 62, 62]
```

2026-11-08 61 → 2026-12-08 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ef1a1ee6eea5` · [字段定义](../../DATASET.md)*
