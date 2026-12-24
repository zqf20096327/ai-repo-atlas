# gpillon/ignis

⭐ 85 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gpillon/ignis) · 个人维护

**单卡 RTX 上的 Qwen 模型推理引擎，服务编码 agent**

Rust 核心 + C++/CUDA 内核的单 GPU 推理引擎，专门服务 Qwen 系列模型（Qwen4-35B-A3B MoE、Qwen3.8-27B 稠密、125B Flash-Next MoE、Qwen-Image-2.1-Turbo），面向一个主 agent 加若干子 agent 并发访问同一张卡的负载：多解码通道、按字节预算的 paged KV cache、会话状态跨请求保留、无 token 决策接口 /v1/decide。通过 OpenAI 兼容 HTTP API 提供，Playground、Monitor 与 Prometheus 指标内置在单一二进制中。发布版按 compute capability 8.6 与 12.0 构建，仅支持 RTX 30 系列起 12 GB 以上的 NVIDIA RTX 卡，Flash-Next、NVFP4 与图像模型仅限 32 GB 以上 Blackwell 卡。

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

- OpenAI 兼容 API + Playground + Monitor + Prometheus 指标合于单一二进制
- 服务器不重启即可在多个 Qwen 模型间切换，空闲模型 5 分钟后卸载
- 按显卡档位自动选择权重文件并下载（NVFP4/trellis 编码多种规格）
- 图像模型支持生成与编辑（最多十张输入图），提示词可由 27B 先改写

## 适用场景

- 在本地一张 RTX 卡上为编码 agent 及其子 agent 提供推理服务
- 通过 OpenAI 兼容 API 把本地 Qwen 模型接入现有客户端工具链
- 在 12-16 GB 显存的消费级卡上运行 35B MoE 或 27B 稠密模型
- 本地生成与编辑高分辨率图像

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L56: Ignis is a deliberately specialized engine: **Qwen models, on NVIDIA RTX
> L58: non-streaming completions over the OpenAI v1 API, and is shaped around the
> L12:  API OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "gpillon/ignis 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 71 --> 86
    line [72, 74, 75, 76, 79, 80, 81, 82, 83, 84, 85, 85]
```

2026-11-25 72 → 2026-12-24 85（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c06d0699043e` · [字段定义](../../DATASET.md)*
