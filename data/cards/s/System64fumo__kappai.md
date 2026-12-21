# System64fumo/kappai

⭐ 24 · C · MIT · 推送 2026-12-20 · [GitHub](https://github.com/System64fumo/kappai) · 个人维护

**本地 LLM 推理引擎：降低本地跑模型的硬件与能耗开销**

Kappai 是一个本地 AI 推理引擎，以性能与效率为优先目标，目标是减少本地运行模型所需的硬件、时间与电力。提供针对 aarch64 与 x86_64 调优的 CPU 推理、Vulkan 与 OpenGL 后端、实验性 rk3588 NPU 后端，以及可调度的网络集群。附带 OpenAI 兼容服务器（支持工具调用），并支持图像生成与语音文本生成。README 注明代码含 AI 生成/辅助内容，仅用于教育目的。安装需按文档自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CPU 推理针对 aarch64 与 x86_64 调优，提供 Vulkan/OpenGL 后端与实验性 rk3588 NPU 后端
- OpenAI 兼容服务器，支持工具调用
- 支持网络集群、MoE expert streaming、协同 prefill 等机制
- 支持图像生成与 Text to Speech

## 适用场景

- 在本地硬件上运行 LLM 推理
- 通过 OpenAI 兼容接口为应用接入本地模型
- 在 ARM 设备或 rk3588 NPU 上部署推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Kappai is a local AI inference engine that heavily prioritizes performance and efficiency.
> L29: - An OpenAI-compatible server with tool calling

## 星数曲线

```mermaid
xychart-beta
    title "System64fumo/kappai 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-21"]
    y-axis "stars" 16 --> 25
    line [17, 18, 19, 20, 21, 24, 24]
```

2026-11-22 17 → 2026-12-21 24（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0fcc61b5e610` · [字段定义](../../DATASET.md)*
