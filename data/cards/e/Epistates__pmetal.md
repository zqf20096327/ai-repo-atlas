# Epistates/pmetal

⭐ 340 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Epistates/pmetal) · [官网](https://pmetal.io) · 个人维护

**为 Mac 用户在 Apple Silicon 上本地微调、推理与服务 LLM 的 Rust 框架**

用 Rust 编写的 Apple Silicon LLM 训练与推理框架，绕开 Python/CUDA，运行在 Mac GPU 与 Neural Engine 上（底层为 MLX 加自研 Metal kernel）。提供 LoRA 家族微调、GRPO/DPO 等偏好与推理训练、蒸馏、预训练、量化（GGUF/NVFP4/FP8/MXFP4）、投机解码、多 Mac 集群与 SSD 层流。同一套 job spec 生成 CLI、TUI、桌面应用、MCP server（61 工具）、Python 绑定与 Rust SDK；服务器暴露 OpenAI/Anthropic/Ollama 三族 API。桌面应用可从 Releases 下载，亦可源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LoRA/QLoRA/DoRA 等全家族微调，adapter 兼容 PEFT 布局
- 单服务器提供 OpenAI、Anthropic、Ollama 三族 API 与热插拔多 LoRA
- Neural Engine 全模型推理（int8/LUT4/LUT6）与动态 ANE 训练路径
- 多 Mac 集群（Thunderbolt 5 RDMA/JACCL）与 MoE 专家 SSD 卸载

## 适用场景

- 在 Mac 上微调并本地运行开源模型，无需云 GPU
- 本地起 OpenAI/Ollama 兼容 API 供应用调用
- 通过 Claude Desktop/Code 的 MCP 工具控制训练与推理
- 桌面应用图形化管理训练任务与模型下载

## 场景标签

`微调` `模型训练` `模型量化` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: **Powdered Metal**: fine-tuning, inference and serving for Apple Silicon, written in Rust.
> L11: PMetal trains and runs large language models on the Mac's GPU and Neural Engine, with no Python or CUDA in the loop
> L20: - **One server, three API families.** OpenAI (`chat/completions`, `completions`, `responses`, `embeddings`, `audio/

## 星数曲线

```mermaid
xychart-beta
    title "Epistates/pmetal 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 329 --> 341
    line [330, 332, 333, 334, 333, 334, 336, 337, 338, 339, 340, 340]
```

2026-11-07 330 → 2026-12-07 340（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `c3f2c4f81df3` · [字段定义](../../DATASET.md)*
