# thefullctx/bare-engine

⭐ 24 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/thefullctx/bare-engine) · [官网](https://bareengine.dev) · 组织维护

**面向 NVIDIA DGX Spark/GB10 的单二进制 LLM 推理引擎**

以单个 Rust 二进制发布的 LLM 推理引擎，专门针对 DGX Spark 的 GB10 芯片编写 sm_121a CUDA 内核，使用 NVFP4/MXFP8/FP8/BF16 权重路径，支持无损推测解码（DFlash2/MTP-3）与热切换 LoRA 适配器、262K 上下文、.bssd NVMe 检查点与 VMM 按需分页 KV。对外提供 OpenAI 与 Anthropic API，Claude Code 可将其作为本地后端；通过 curl 安装脚本部署，无需 Python/PyTorch/Docker。v0.10.1 起改为非商用 source-available 许可，商用需书面许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个约 27.1 MB Rust 二进制，无 Python/PyTorch/Docker 依赖
- 提供 OpenAI /v1/chat/completions、/v1/responses 与 Anthropic Messages API
- 支持 NVFP4/MXFP8/FP8/BF16 权重格式与逐 token 校验的无损推测解码
- 支持 LoRA 热切换、262K 上下文与 .bssd 增量检查点

## 适用场景

- 在 DGX Spark 上以本地 API 形式运行开源 LLM
- 让 Claude Code 等工具通过 Anthropic API 连接本地模型
- 从 Hugging Face 仓库直接加载 safetensors 权重推理
- 多实例/多 lane 并行服务多个模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Fast, lightweight LLM inference built only for NVIDIA DGX Spark (GB10).
> L23: - **Fits your tools.** OpenAI (`/v1/chat/completions`, `/v1/responses`) and Anthropic APIs, so Claude Code and Herm
> L79: - **Checkpoint format** — Standard Hugging Face `.safetensors` repositories or local directories with `config.json`

## 星数曲线

```mermaid
xychart-beta
    title "thefullctx/bare-engine 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 25
    line [16, 17, 20, 21, 22, 24, 24]
```

2026-12-16 16 → 2027-01-02 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d98f2112bc1d` · [字段定义](../../DATASET.md)*
