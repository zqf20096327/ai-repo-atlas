# surya-koritala/Glyd

⭐ 186 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**面向开发者的开源 LLM 推理引擎，以无损压缩降低显存占用**

Rust 编写、自带 CUDA kernel 的开源大模型推理引擎：对模型权重做无损或可选有损压缩（penguin/kestrel/linnet/wren/hummingbird 五档），按本机 GPU、内存与磁盘规划模型分布，通过 OpenAI/Anthropic/Ollama 兼容 API 提供服务。支持单机多卡与多机集群（实验性），内置后台服务按请求加载/卸载模型，提供 Prometheus 指标、OpenTelemetry 追踪与 API key 安全机制。另含独立的对象文件压缩工具。基准数据为其自测结果，多数模型家族仅在小型模型上验证过布局。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五档权重压缩（含 MoE 专家 2-3 bit 的 hummingbird 档）与自动选档规划器
- 提供 OpenAI、Anthropic、Ollama 三种兼容 API
- 支持 40 余个模型家族，从 Hugging Face Hub 或 GGUF/AWQ/GPTQ 等检查点读取
- glyd service 多模型共存与 LRU 卸载，glyd cluster 多机部署

## 适用场景

- 在笔记本 GPU 或多卡服务器上本地部署开源大模型
- 为 LangChain、Claude Code、aider 等工具提供本地推理后端
- 显存不足以放下完整模型时用压缩档位加载
- 为多个应用统一提供模型服务并按需加载

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L24: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L26: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs.
> L155: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 181 --> 188
    line [187, 186, 187, 186, 185, 184, 183, 182, 183, 182, 183, 186, 186]
```

2026-12-04 187 → 2027-01-02 186（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `1de26a91aad8` · [字段定义](../../DATASET.md)*
