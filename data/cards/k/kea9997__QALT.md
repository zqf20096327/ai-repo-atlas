# kea9997/QALT

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kea9997/QALT) · [官网](https://kea9997.github.io/QALT/) · 个人维护

**在 24GB 单卡/双 3090 上运行 223GB MoE 大模型的本地推理引擎**

一个 Rust/CUDA/C++17 实现的三层内存推理引擎：将超出显存的 MoE 专家权重分布到 VRAM、锁页 RAM 与 NVMe 条带存储，高频专家提升至显存驻留。内置三抽头 MTP 投机解码与 prompt lookup 加速，原生提供 OpenAI /v1/chat/completions 与 Anthropic /v1/messages 两种 API，支持流式与并行工具调用。空闲时卸载模型归零显存占用并保持 API 监听。推理不依赖 PyTorch，仅以 numpy、regex、jinja2 为运行时依赖。Windows x64 提供构建脚本，另有 Linux 双 RTX 3090 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层内存（VRAM + 锁页 RAM + NVMe 条带）承载超显存尺寸的 MoE 权重
- 168.5 MB 三抽头 EAGLE 草稿头与 prompt lookup 投机解码
- 原生 OpenAI 与 Anthropic 双 API，支持流式与并行工具调用
- 空闲卸载至 0 MiB 显存并保持本地 API 监听

## 适用场景

- 在 24GB 显存的笔记本上本地运行 223GB 级 MoE 模型
- 给 Cline、Cursor、Claude Code 等客户端提供本地 OpenAI/Anthropic 兼容端点
- 在双 RTX 3090 的 Linux 工作站上运行量化 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L28: - **Three memory tiers.** A CUDA, C++17 and Rust core overlaps striped NVMe reads with execution and promotes frequ
> L32: - **Two native APIs.** OpenAI `/v1/chat/completions` and Anthropic `/v1/messages` support streaming and parallel to

## 星数曲线

```mermaid
xychart-beta
    title "kea9997/QALT 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 11
    line [6, 7, 8, 9, 10, 10]
```

2026-12-17 6 → 2026-12-31 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `475b167f7641` · [字段定义](../../DATASET.md)*
