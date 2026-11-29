# gpillon/ignis

⭐ 74 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/gpillon/ignis) · 个人维护

**为编码 agent 及其子 agent 在单张 RTX 卡上运行 Qwen 系列的推理引擎**

Ignis 是一个单 GPU 推理引擎，专门服务 Qwen3.8（27B 与 125B Flash-Next MoE）与 Qwen-Image-2.1-Turbo，通过 OpenAI 兼容 HTTP API 交付流式与非流式补全，Playground、Monitor 与 Prometheus 指标内置于同一二进制。架构为 Rust 调度/服务层加 C++/CUDA 内核库，含八 lane 批量解码轮次、字节预算的分页 KV 缓存、DFlash2 投机解码、模型免重启切换与闲置卸载。以 Windows zip、Linux tar.gz 与 ghcr 容器镜像预编译分发，面向单个主 agent 加少量子 agent 并发访问同一张卡的负载。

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

- OpenAI 兼容 v1 API，Playground、Monitor 与 Prometheus 指标内置于同一二进制
- 支持文本、图像生成/编辑（/v1/images/generations）与模型免重启热切换
- DFlash2 投机解码与按字节预算的 hq-e8-2b KV 格式
- 以预编译发布包与 ghcr 容器镜像分发，无需自行编译

## 适用场景

- 给编码 agent 及其子 agent 提供单卡本地 OpenAI 兼容推理后端
- 在单张 RTX 卡上运行 Qwen3.8 与图像生成模型的服务
- 通过 Playground 与 Prometheus 指标监控本地推理服务

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L45: Ignis is a deliberately specialized engine: **one model family, NVIDIA RTX
> L49: completions over the OpenAI v1 API, and is shaped around the workload a
> L115: Take a build from **Releases** — a
> L116: Windows `.zip`, a Linux `.tar.gz`, or the `linux/amd64` container image on

## 星数曲线

```mermaid
xychart-beta
    title "gpillon/ignis 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 29 --> 78
    line [35, 37, 43, 46, 47, 49, 50, 33, 60, 63, 66, 67, 70, 71, 72, 74, 74]
```

2026-10-27 35 → 2026-11-29 74（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e38781e00cd7` · [字段定义](../../DATASET.md)*
