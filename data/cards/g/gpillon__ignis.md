# gpillon/ignis

⭐ 81 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/gpillon/ignis) · 个人维护

**面向编码 agent 的单卡 NVIDIA RTX 推理引擎，提供 OpenAI 兼容 API**

Ignis 是一个针对单一模型家族与 NVIDIA RTX 显卡专门化的推理引擎：加载 NVFP4/量化格式的 Qwen3.8-27B、Qwen3.8-Flash-Next 125B MoE 与 Qwen-Image-2.1-Turbo，通过 OpenAI 兼容 HTTP API 提供流式补全与图像生成/编辑路由，二进制内附带 Playground、Monitor 与 Prometheus 指标。架构上 Rust 负责调度与 KV 记账，C++/CUDA 实现前向计算；8 条常驻解码 lane 按 batch-wide round 运行，支持模型间不重启切换、空闲自动卸载、对话状态保留与推测解码。发布物为 Windows/Linux 预编译包与容器镜像，权重托管在 Hugging Face（图像模型权重仅限非商用）。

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

- OpenAI 兼容 v1 API、Playground、Monitor 与 Prometheus 指标集成在单一二进制
- 8 条常驻解码 lane 的 batch-wide round 与逐字节预算的 paged KV cache
- 服务器不重启切换模型，空闲 5 分钟自动卸载释放显存
- 支持 NVFP4、trellis 重量化与 DFlash2 推测解码等量化/加速路径

## 适用场景

- 为编码 agent 及其 subagents 提供本地 LLM 后端
- 在单张 RTX 卡上同时运行文本、图像生成与图像编辑路由
- 在 12-32 GB 显存的消费级卡上运行量化版大模型

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L56: Ignis is a deliberately specialized engine: **one model family, NVIDIA RTX
> L60: completions over the OpenAI v1 API, and is shaped around the workload a
> L118: Rust owns everything above the *step* — scheduling, admission, KV accounting,
> L126: Take a build from **Releases** — a

## 星数曲线

```mermaid
xychart-beta
    title "gpillon/ignis 星数(近 13 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13"]
    y-axis "stars" 62 --> 82
    line [63, 66, 67, 70, 71, 72, 74, 75, 76, 79, 80, 81, 81]
```

2026-11-14 63 → 2026-12-13 81（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0468d0414061` · [字段定义](../../DATASET.md)*
