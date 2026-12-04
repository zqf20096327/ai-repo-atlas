# zouyee/dmlx

⭐ 61 · Zig · MIT · 推送 2026-11-25 · [GitHub](https://github.com/zouyee/dmlx) · 个人维护

**Apple Silicon 上的本地 LLM 推理运行时，支持投机解码与超内存 MoE 模型**

用 Zig 编写的本地推理运行时，基于 Apple MLX、自定义 Metal 内核与原生 SSD 流式执行路径，在 Mac 上运行本地语言模型。提供 OpenAI Chat Completions 与 Anthropic Messages 兼容 API、工具调用与流式输出，面向 agent harness 场景；两条旗舰路径为 Qwen3.8-27B-4bit 的 MTP 投机解码与 DeepSeek V4 Flash 284B MoE 在 48GB 统一内存内的 SSD 专家流式执行。项目状态为 experimental，其余注册架构为兼容路径。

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

- Qwen3.8 路径：MTP 投机解码，含 GPU 链式草稿、多 token 验证与自适应草稿深度控制
- DeepSeek V4 原生路径：284B MoE 在 48GB 内存预算内运行，冷专家从 SSD 读取
- OpenAI 与 Anthropic 双 API 兼容，`dmlx connect` 一键写入 Claude Code/Codex/aider/Cline 配置
- 服务进程不依赖 Python 运行时，发布包捆绑 libmlx 与 Metal 库

## 适用场景

- 在 Mac 上为 Claude Code、Codex 等 agent harness 提供本地模型后端
- 在 48GB 内存的 Mac 上运行超出统一内存容量的 MoE 大模型
- 本地开展投机解码与 Metal 内核实验
- 为多轮 agent 会话复用长前缀 KV 快照以降低重复 prefill 成本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A Zig inference runtime for Apple Silicon, built for model-specific speculative decoding and memory-bounded local ex
> L13: `dmlx` runs local language models through a Zig-controlled serving and inference stack backed by Apple MLX, custom 

## 星数曲线

```mermaid
xychart-beta
    title "zouyee/dmlx 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 60 --> 63
    line [61, 62, 61, 61]
```

2026-11-01 61 → 2026-12-04 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dc278839bdec` · [字段定义](../../DATASET.md)*
