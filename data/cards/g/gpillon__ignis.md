# gpillon/ignis

⭐ 80 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/gpillon/ignis) · 个人维护

**面向编码 agent 的单卡 RTX 推理引擎，OpenAI 兼容 API**

面向编码 agent 工作负载的单 GPU 推理引擎，专注 Qwen3.8 模型族（27B NVFP4、125B Flash-Next MoE）与 Qwen-Image-2.1-Turbo 图像模型。八条常驻解码 lane 以批量回合运行，paged KV cache 按字节预算，内置 DFlash2 投机解码与 YaRN 上下文扩展，服务可在模型间免重启切换、空闲五分钟自动卸载。二进制内置 OpenAI 兼容 v1 API、Playground、Monitor 与 Prometheus 指标。Rust 核心 + C++/CUDA kernel，仅支持 RTX 30 系起的 NVIDIA 卡（≥12 GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 HTTP API 与 Playground 打包在单一二进制中
- 八 lane 批量解码回合，从 per-width CUDA graphs 重放
- DFlash2 投机解码与 NVFP4/trellis 量化权重
- 模型间免重启切换，空闲五分钟自动卸载释放显存

## 适用场景

- 为编码 agent 与其 subagents 提供本地 LLM 推理后端
- 在单张 RTX 卡上运行 27B/125B Qwen3.8 模型
- 本地生成与编辑 2048² 图像（Qwen-Image-2.1-Turbo）
- 通过 Prometheus 指标与 Monitor 监控推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  OpenAI-compatible HTTP API &nbsp;·&nbsp; Rust core &nbsp;·&nbsp; C++/CUDA kernel leaf &nbsp;·&nbsp; one RTX card
> L50: completions over the OpenAI v1 API, and is shaped around the workload a
> L116: Take a build from **Releases** — a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `de4421f36930` · [字段定义](../../DATASET.md)*
