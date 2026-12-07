# jaedync/crucible-strix-halo

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · [官网](https://srv.jaedyn.me/strix-halo-engine-optimization/index.html) · 个人维护

**在 AMD Strix Halo 上运行 EXL3/FP8 模型的推理引擎**

面向 AMD Ryzen AI Max+ 395（gfx1151）单机环境的 LLM 推理引擎，提供 EXL3 与 FP8 模型的运行时，支持投机解码、内存与 SSD 分层的多轮对话 KV 缓存、最高 1M 上下文（长上下文经 YaRN 扩展），并暴露 OpenAI 兼容 API（流式、工具调用、视觉）。通过一条 curl 安装命令或源码编译部署，内置 setup 检查、服务管理与回滚更新。README 声明其为研究软件、仅支持单一 GPU 架构、非生产服务；服务器默认仅监听 127.0.0.1、无密钥无 TLS，公网地址需设置密钥。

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
- 精确投机解码（Flash-Next 位精确；Qwen4 greedy 32/32）
- 内存与 SSD 分层对话缓存，重启后多轮会话快速恢复
- OpenAI 兼容 API，支持流式、工具调用、推理强度与视觉，最多 8 会话

## 适用场景

- 在 Strix Halo APU 上本地部署大上下文对话模型
- 通过 OpenAI 兼容接口接入本地 LLM
- 多会话长上下文推理与多轮会话缓存恢复

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: An inference engine for EXL3 and FP8 models on AMD Strix Halo (Ryzen AI Max+ 395, 128 GB).
> L4: It serves Qwen4-35B-A3B and Qwen3.8-Flash-Next with speculative decoding (exact on Flash-Next) and a memory and SSD 
> L113: - OpenAI-compatible API with streaming, tool calls, reasoning effort, and vision, up to 8 sessions.

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 65
    line [7, 19, 20, 21, 26, 32, 33, 34, 35, 38, 41, 44, 47, 48, 49, 50, 51, 53, 56, 58, 60]
```

2026-11-07 7 → 2026-12-07 60（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `94a84f92c3af` · [字段定义](../../DATASET.md)*
