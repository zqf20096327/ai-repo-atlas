# jaedync/crucible-strix-halo

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · [官网](https://srv.jaedyn.me/strix-halo-engine-optimization/index.html) · 个人维护

**在 AMD Strix Halo 上运行 EXL3/FP8 大模型的推理引擎**

面向 AMD Strix Halo（Ryzen AI Max+ 395, gfx1151）单机环境的本地推理引擎：以自定义 C++20 ROCm/HIP 内核运行 EXL3 与 FP8 量化模型（Qwen4-35B-A3B、Qwen3.8-Flash-Next），提供精确投机解码、内存与 SSD 分层的对话 KV 缓存，以及 OpenAI 兼容 API（流式、工具调用、视觉）。通过 install.sh 一键安装或从源码构建，`./crucible` 负责 setup、服务、回滚与卸载。README 声明其为一个 GPU 架构的研究软件，非生产服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义 C++20 ROCm/HIP 内核运行 EXL3 与 FP8 模型
- 精确投机解码（Flash-Next 位精确；Qwen4 贪心 32/32）
- 分层内存与 SSD 对话缓存，重启后快速恢复多轮会话
- OpenAI 兼容 API，支持流式、工具调用、推理努力与视觉

## 适用场景

- 在 128GB 内存的 Strix Halo 机器上本地运行大模型
- 提供 OpenAI 兼容 API 供本地客户端调用
- 需要长上下文（至 1M token）的本地推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: An inference engine for EXL3 and FP8 models on AMD Strix Halo (Ryzen AI Max+ 395, 128 GB).
> L113: - OpenAI-compatible API with streaming, tool calls, reasoning effort, and vision, up to 8 sessions.

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 15 --> 64
    line [19, 20, 21, 26, 32, 33, 34, 35, 38, 41, 44, 47, 48, 49, 50, 51, 53, 56, 58, 60, 60]
```

2026-11-08 19 → 2026-12-08 60（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `14ae36439e86` · [字段定义](../../DATASET.md)*
