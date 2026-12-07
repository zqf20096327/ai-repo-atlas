# gpillon/ignis

⭐ 80 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/gpillon/ignis) · 个人维护

**面向编码 agent 的单卡 RTX Qwen 系列推理引擎**

Ignis 是一个专门化的单 GPU 推理引擎，服务 Qwen3.8 27B（NVFP4/16GB 量化）与 Flash-Next 125B MoE 及 Qwen-Image-2.1-Turbo 图像生成，目标负载是一个主 agent 加若干 subagent 同时请求一张 RTX 卡。Rust 核心 + C++/CUDA 内核，八条解码 lane 按批宽一轮执行，分页 KV 按字节预算，支持 1M 上下文（YaRN）、DFlash2 投机解码、流式输出与图像输入。以 Windows/Linux 预编译包或容器镜像发布，内置 Playground、Monitor 与 Prometheus 指标。仅支持 RTX 30 系起、算力 8.6/12.0 的卡；NVFP4 与图像模型仅限 Blackwell。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 v1 API 与 Playground、Monitor、Prometheus 指标打包在单一二进制
- 热切换模型无需重启，空闲五分钟自动卸载释放显存
- NVFP4/trellis 量化使 27B 可在 12-16GB 卡运行、125B MoE 在 32GB 卡运行
- 内置 rtX5090/rtx-16gb/rtxpro6000 配置档自动适配卡片

## 适用场景

- 为编码 agent 和 subagent 在单张 RTX 卡上本地服务 Qwen 模型
- 在 RTX 5090/PRO 6000 上本地生成与编辑图像
- 无需编译，从 Releases 或容器镜像直接部署推理服务

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L7:  OpenAI-compatible HTTP API &nbsp;·&nbsp; Rust core &nbsp;·&nbsp; C++/CUDA kernel leaf &nbsp;·&nbsp; one RTX card
> L56: Ignis is a deliberately specialized engine: **one model family, NVIDIA RTX
> L60: completions over the OpenAI v1 API, and is shaped around the workload a

## 星数曲线

```mermaid
xychart-beta
    title "gpillon/ignis 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 29 --> 84
    line [33, 60, 63, 66, 67, 70, 71, 72, 74, 75, 76, 79, 80, 80]
```

2026-11-07 33 → 2026-12-07 80（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `93cdd7eb5014` · [字段定义](../../DATASET.md)*
