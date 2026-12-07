# zouyee/dmlx

⭐ 62 · Zig · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zouyee/dmlx) · 个人维护

**Apple Silicon 本地 LLM 推理运行时：大模型在 Mac 本地运行**

dmlx 是用 Zig 编写的 Apple Silicon 本地推理运行时，基于 Apple MLX、自定义 Metal 内核与 SSD 流式 MoE 原生路径。三条旗舰路径分别面向 Qwen4-35B-A3B 的低内存 DFlash2+ANE 解码、Qwen3.8-27B 的模型专属投机解码，以及 284B 参数 DeepSeek MoE 在 48GB 统一内存预算内的 SSD 专家流式执行。服务端提供 OpenAI Chat Completions 与 Anthropic Messages API，面向 agent harness 场景；项目自述为实验性状态，旗舰配置之外为兼容路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Zig 控制的推理栈，服务进程不依赖 Python 运行时
- 模型专属投机解码（MTP 头、GPU 链式草拟、事务性回滚）
- SSD 专家流式路径在 48GB 内存预算内运行 284B MoE 检查点
- 同时提供 OpenAI 与 Anthropic Messages API 及 harness 配置生成

## 适用场景

- 在 Mac 上本地运行大参数量 MoE 模型
- 为 agent harness 提供本地推理后端
- 研究投机解码与 Metal 内核路径

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Agent-grade local inference on Apple Silicon.**
> L5: A Zig inference runtime for Apple Silicon, built for model-specific speculative decoding and memory-bounded local ex
> L49: The server is built to sit behind an agent harness, not just a chat UI:

## 星数曲线

```mermaid
xychart-beta
    title "zouyee/dmlx 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-26", "2026-12-03", "2026-12-07"]
    y-axis "stars" 60 --> 63
    line [61, 62, 61, 62]
```

2026-11-07 61 → 2026-12-07 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3b04c41069ff` · [字段定义](../../DATASET.md)*
