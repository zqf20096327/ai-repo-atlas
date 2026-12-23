# prestonlogan/Qwen3.8-Flash-Next-Single-DGX-Spark-Ultrafast

⭐ 60 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/prestonlogan/Qwen3.8-Flash-Next-Single-DGX-Spark-Ultrafast) · 个人维护

**单台 DGX Spark 上运行 Qwen3.8-Flash-Next 的提速部署配方**

面向 NVIDIA DGX Spark（GB10）单机部署 Qwen3.8-Flash-Next 的配方仓库：基于 dedene 的 Hibana 引擎方案，默认使用 `fast` profile（3-bit 专家 + FP8 主干），叠加蒸馏草稿头、GB10 内核与重叠补丁，README 记录 144 tok/s（prose，temperature 0）等基准数据。通过 Docker Compose 部署，在端口 8888 提供 OpenAI/Anthropic 兼容 API，支持思考、工具调用与图像输入。硬件限定为 GB10、驱动 580、CUDA 13，约 200 GB 磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Hibana 引擎 fast profile，含 MTP 投机解码与蒸馏草稿头
- 新增图像输入支持（上游 Hibana 不加载），VISION_MAX_PIXELS 可配置
- 提供 OpenAI/Anthropic 兼容 API（端口 8888），支持思考与工具调用
- 多种运行模式：TUNING=v1.1 / v1.1-exact / stock，PROFILE=fast / exact / throughput

## 适用场景

- 在单台 DGX Spark 上本地部署 Qwen3.8-Flash-Next 推理服务
- 通过 OpenAI/Anthropic 兼容 API 供应用调用本地模型
- 本地运行支持图像输入与工具调用的多模态 agent 任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Hibana, Cornell's GB10 inference engine, in its `fast` profile,
> L147: **Hardware:** DGX Spark (GB10, sm_121, aarch64), driver 580, CUDA 13, Docker with the NVIDIA Container Toolkit,

## 星数曲线

```mermaid
xychart-beta
    title "prestonlogan/Qwen3.8-Flash-Next-Single-DGX-Spark-Ultrafast 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1 --> 65
    line [6, 9, 14, 27, 29, 32, 34, 40, 45, 52, 56, 55, 56, 57, 58, 59, 58, 59, 60, 60]
```

2026-11-24 6 → 2026-12-23 60（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f5d29fc31696` · [字段定义](../../DATASET.md)*
