# quantumnic/ssd-llm

⭐ 67 · Rust · MIT · 推送 2026-11-21 · [GitHub](https://github.com/quantumnic/ssd-llm) · 个人维护

**在 Apple Silicon 上用 SSD 扩展内存运行 70B+ LLM 的推理引擎**

面向 Mac 的本地 LLM 推理运行时：以 mmap+madvise 将 GGUF 模型层从 SSD 按需流式载入统一内存，配合预测预取与 LRU 缓存，使大内存模型可在 16–36GB 统一内存的 MacBook 上运行。基于 Rust 编写，使用 Metal GPU 计算，提供 Ollama 兼容与 OpenAI 兼容 API 服务器、交互式聊天 CLI、模型下载器与基准测试套件。README 基准表中估计 tok/s 标注为 TBD。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按层流式加载：同一时间仅 1-2 个 transformer 层驻留内存
- Ollama 兼容与 OpenAI 兼容 HTTP API，含流式输出与 /metrics 监控端点
- 投机解码、GBNF 语法约束、LoRA 加载、MoE 专家按需加载
- KV cache 溢出至 SSD 与 INT8 量化换页，支持超长上下文

## 适用场景

- 在 16–36GB 内存的 MacBook 上运行 70B 级 GGUF 模型
- 为本地应用提供 Ollama/OpenAI 兼容的推理 API 服务
- RAG 流水线中调用本地 embeddings 接口
- 对量化模型做困惑度评测与基准测试

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Run 70B+ LLMs on Apple Silicon by using SSD as extended memory.**
> L27: Instead of loading the entire model, **ssd-llm** streams transformer layers on-demand from SSD to unified memory, c
> L152: The `serve` command starts an Ollama-compatible HTTP server:

## 星数曲线

```mermaid
xychart-beta
    title "quantumnic/ssd-llm 星数(近 12 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 54 --> 69
    line [57, 58, 59, 55, 63, 64, 65, 66, 67, 68, 67, 67]
```

2026-10-29 57 → 2026-12-01 67（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dad5986ea843` · [字段定义](../../DATASET.md)*
