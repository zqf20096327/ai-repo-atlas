# jitllm/jitllm

⭐ 62 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/jitllm/jitllm) · [官网](http://jitllm.org/) · 个人维护

**面向本地硬件的自适应 LLM 推理引擎与服务器**

以'LLM 推理操作系统'为定位的推理引擎：加载时按机器的 CPU/GPU 生成 JIT 内核（x86/Arm 机器码、CUDA PTX、Vulkan SPIR-V、Metal），支持层在 CPU 与 GPU 间迁移并保留 KV 状态，大于内存的模型从磁盘按页载入。提供服务器 jitllmd（OpenAI/Anthropic 兼容 API、工具调用、连续批处理、Prometheus 指标）、CLI、桌面与终端应用。以自包含二进制分发，macOS/Windows/Linux 可用；ROCm 路径未在 AMD 硬件上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载时按本机硬件生成 JIT 内核，覆盖 CUDA/Vulkan/Metal/CPU
- 模型大于内存时从磁盘分页载入，MoE 每个专家独立分页
- 层可在 CPU/GPU 间迁移并携带 KV 与会话状态
- 服务器提供 OpenAI/Anthropic 兼容 API、结构化输出与 Prometheus 指标

## 适用场景

- 在显存装不下模型的工作站上运行大模型
- 用一套二进制在 macOS/Windows/Linux 本地部署多模型服务
- 把模型块在 GPU 之间实时调度而不断开对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  An operating system for LLM inference.
> L44: I wanted to build something easier to live with: one binary you can drop onto a
> L88: One binary, `jitllmd`, many models and many sessions at once:

## 星数曲线

```mermaid
xychart-beta
    title "jitllm/jitllm 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 57 --> 63
    line [58, 59, 60, 61, 62, 62]
```

2026-11-13 58 → 2026-12-12 62（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0444e90b82e4` · [字段定义](../../DATASET.md)*
