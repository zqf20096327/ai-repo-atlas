# quantumnic/ssd-llm

⭐ 71 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/quantumnic/ssd-llm) · 个人维护

**让 Mac 用户在内存不足时用 SSD 流式运行 70B+ GGUF 大模型**

用 Rust 编写的 GGUF 模型推理引擎：按内存预算常驻尽可能多的 transformer 层，其余每轮从 SSD 流式读取，使超过 RAM 的模型在 Apple Silicon 上运行。内存映射权重、NEON/Accelerate 量化内核、逐层批处理 prompt 以摊薄 SSD 读取；输出与 llama.cpp 对照校验（log-prob 偏差 ≤0.003）。提供 pull/run/chat/serve CLI，兼容 Ollama 与 OpenAI HTTP API，支持 LoRA、推测解码与 GBNF 语法约束。GPU 推理未接入，超 RAM 模型速度受 SSD 带宽限制，仅适合批处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内存预算外的层从 SSD 流式读取，运行超过 RAM 的 GGUF 模型
- 兼容 Ollama 与 OpenAI HTTP API（生成/嵌入/模型管理端点）
- 推测解码：草稿模型批量提议，大批量摊薄流式权重读取
- 与 llama.cpp 对照的逐 token 正确性测试

## 适用场景

- 在 16GB Mac 上批处理运行 40GB 级大模型任务
- 用现有 Ollama/OpenAI 客户端接入本地推理服务
- 需要语法约束输出的确定性生成场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run GGUF language models on a Mac, including models bigger than your RAM.**
> L7: ssd-llm keeps as many transformer layers in memory as your budget allows and
> L8: streams the rest from SSD on every pass. It speaks the Ollama and OpenAI HTTP

## 星数曲线

```mermaid
xychart-beta
    title "quantumnic/ssd-llm 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-09", "2026-12-15", "2026-12-22", "2026-12-23"]
    y-axis "stars" 65 --> 72
    line [66, 67, 68, 67, 68, 70, 71, 71]
```

2026-11-24 66 → 2026-12-23 71（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9ae2edba6f4a` · [字段定义](../../DATASET.md)*
