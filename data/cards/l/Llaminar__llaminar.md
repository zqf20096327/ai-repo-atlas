# Llaminar/llaminar

⭐ 51 · C++ · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Llaminar/llaminar) · [官网](https://llaminar.ai) · 组织维护

**C++ 编写的 LLM 推理引擎，CPU/GPU 混合运行 GGUF 模型**

用 C++ 实现的 LLM 推理引擎，可在 x86-64 CPU、NVIDIA GPU、AMD GPU 或三者混合环境上运行 GGUF 模型。提供持久化每层 megakernel 架构、NativeQuantised 内核、device-resident GPU 图捕获，以及自动多 GPU/集群布局规划；支持张量并行、流水线并行与 MoE 专家放置。通过 Docker 镜像分发，启动 OpenAI 兼容 HTTP 服务。当前处于 alpha 阶段，README 明示开发仍在继续。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动规划器根据硬件选择设备布局，计划可保存复用
- 支持 CUDA 与 ROCm 混合部署（NVIDIA 与 AMD 卡同机）
- 支持张量并行、流水线并行与 MoE 专家放置
- 提供 OpenAI 兼容 HTTP 服务器与 MTP 投机解码

## 适用场景

- 在自有 CPU/GPU 硬件上本地运行 GGUF 格式大模型
- 在 AMD ROCm 或 NVIDIA/AMD 混合环境部署推理服务
- 需要多 GPU 扩展与专家并行放置的模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Llaminar runs large language models on CPUs, NVIDIA GPUs, AMD GPUs, or a mix of
> L9: Give Llaminar a GGUF model and a context size, and its auto planner chooses how
> L86: The three steps below start an OpenAI-compatible HTTP server. Run the setup

## 星数曲线

```mermaid
xychart-beta
    title "Llaminar/llaminar 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-22"]
    y-axis "stars" 47 --> 52
    line [48, 49, 50, 51, 51]
```

2026-11-23 48 → 2026-12-22 51（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c5b463683a75` · [字段定义](../../DATASET.md)*
