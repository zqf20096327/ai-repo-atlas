# SergiioB/xe-serve

⭐ 39 · C++ · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护

**Intel Arc Xe2 GPU 上的原生 C++20 LLM 推理引擎与 OpenAI 兼容服务器**

面向 Intel Arc Xe2 GPU（B50/B60/B65/B70）的独立 C++20/Level Zero LLM 推理引擎，提供 OpenAI 兼容的 HTTP/SSE 服务器。单二进制运行，无 Python/PyTorch/Docker。安装脚本本地编译 15 个 Xe2 内核模块或下载预编译内核包；支持 MTP/DFlash-2 投机解码、多 GPU 张量并行、连续批处理、前缀缓存，以及低内存主机的 NVMe 流式 N-gram 表驻留。需 Linux 及 Intel GPU compute runtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、零 Python/PyTorch/Docker 依赖的本地推理
- MTP 与 DFlash-2 投机解码及自适应 K
- 多 GPU 张量并行（--tp N）与连续批处理
- 低内存主机模式：O_DIRECT NVMe 流式加载 N-gram 表

## 适用场景

- 在 Intel Arc Pro B60/B70 上本地部署 Qwen 类大模型
- 为 Open WebUI/Cline/Continue 等 OpenAI 兼容客户端提供本地后端
- 低内存（8–16 GB RAM）主机上运行带大 N-gram 表的 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Native Level-Zero C++20 LLM inference engine for Intel Arc Xe2 GPUs.**
> L4: Single binary · zero Python runtime · zero PyTorch · zero Docker · OpenAI-compatible HTTP/SSE server · 3.6–9 s warm 
> L10: **Requirements:** Linux with Intel GPU compute runtime (`intel-level-zero-gpu` / `libze-dev`), `cmake >= 3.20`, and

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 16 --> 41
    line [18, 25, 39]
```

2026-12-06 18 → 2026-12-09 39（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `acef55c9811a` · [字段定义](../../DATASET.md)*
