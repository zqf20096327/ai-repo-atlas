# SaloQT/rdna4-amd-infer

⭐ 35 · C · 推送 2026-12-08 · [GitHub](https://github.com/SaloQT/rdna4-amd-infer) · [官网](https://saloqt.github.io/rdna4-amd-infer/) · 个人维护

**RX 9070 XT 本地 LLM 推理引擎：无需系统 ROCm 即可运行**

基于 hanw/amd.c 移植并叠加 315 个自研 gfx1201 GPU 内核的本地推理引擎，面向 AMD RX 9070 XT（RDNA4）16 GB 显卡，Windows 通过用户态 ROCm wheels 在 Adrenalin 驱动上构建，Linux 走 ROCm + AMD clang。内置 ie-serve 提供 OpenAI 兼容 API（chat/completions、流式、工具调用），支持 DSpark 投机解码、256K 上下文、视觉输入，需自备 GGUF 模型权重并从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 315 个自定义 gfx1201 内核（218 Inkling-2-Mini、81 Saluki-27B、16 vision）
- ie-serve 提供 OpenAI 兼容 API，支持流式与工具调用
- DSpark 投机解码下 16 GB VRAM 支持最高 256K 填充上下文
- Windows 无需系统级 ROCm 安装，仅用用户态 ROCm wheels

## 适用场景

- 在 RX 9070 XT 上本地跑 Inkling-2-Mini / Saluki-27B 等 GGUF 模型
- 通过 OpenAI 兼容接口接入 Open WebUI、Cline 等客户端
- 16 GB 显存下运行长上下文（128K/256K）推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: - **Drop-in server:** `ie-serve` speaks the OpenAI API (`/v1/chat/completions`, streaming, tool calls) and works wi
> L18: - **Windows-native:** builds with user-space ROCm wheels on the normal Adrenalin driver. Linux ROCm works too.
> L19: - **315 custom `gfx1201` kernels** (218 Inkling-2-Mini, 81 Saluki-27B, 16 vision) on top of Han Wang's `hanw/amd.c`

## 星数曲线

```mermaid
xychart-beta
    title "SaloQT/rdna4-amd-infer 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1 --> 38
    line [4, 10, 13, 15, 20, 22, 26, 28, 29, 30, 32, 34, 35, 34, 35, 35]
```

2026-11-26 4 → 2026-12-17 35（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `f606b895af36` · [字段定义](../../DATASET.md)*
