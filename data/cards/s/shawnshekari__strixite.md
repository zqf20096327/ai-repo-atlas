# shawnshekari/strixite

⭐ 111 · C++ · AGPL-3.0 · 推送 2026-11-16 · [GitHub](https://github.com/shawnshekari/strixite) · [官网](https://huggingface.co/wemoh/Qwen3.8-Flash-Next-strixw) · 个人维护

**面向 AMD Strix Halo 单芯片的从零手写 LLM 推理引擎**

作者用 HIP 从零编写的 LLM 推理引擎，仅针对一个芯片（AMD Strix Halo, gfx1151）和一个模型（Qwen3.8-Flash-Next）实现，不依赖 llama.cpp/ggml 或厂商库，每个 kernel 手写并与 CPU 参考实现对照。提供 OpenAI 兼容 API 服务器（流式、工具调用、结构化输出）、图像输入、多 token 预测、RAM/磁盘 prompt cache 与 YaRN 512k 上下文。需 128 GB 内存的 Linux 机器与约 120 GB NVMe 空间，从源码构建或用容器镜像运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器，支持流式、工具调用、结构化输出与 logit_bias
- 512k 上下文：YaRN + 8-bit KV cache，官方数据中 decode 速度在 0-490k 上下文区间保持平稳
- prompt cache 存于 RAM/磁盘，长对话续接不重读前文
- 在 podman/docker 容器镜像中带 ROCm 运行时可直接运行

## 适用场景

- 在 Strix Halo 迷你主机上本地运行大上下文 MoE 模型
- 为 agent 编码会话提供本地长上下文推理服务
- 作为 OpenAI 兼容后端接入现有客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L53: strixite is an LLM inference engine I wrote from scratch in HIP for exactly one chip and one model:
> L65: - **OpenAI-compatible server** - chat completions with streaming, tool calls, reasoning, structured output and

## 星数曲线

```mermaid
xychart-beta
    title "shawnshekari/strixite 星数(近 16 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 74 --> 114
    line [86, 89, 91, 92, 77, 99, 100, 102, 104, 106, 107, 108, 109, 110, 111, 111]
```

2026-10-29 86 → 2026-12-01 111（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `1029e4ceb014` · [字段定义](../../DATASET.md)*
