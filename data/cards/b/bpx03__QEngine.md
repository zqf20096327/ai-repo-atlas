# bpx03/QEngine

⭐ 125 · Cuda · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**面向 RTX 30/40/50 系显卡的本地 LLM 推理引擎与兼容 API 服务器**

以 C++/CUDA 编写、Python 服务器承载的开源（MIT）推理引擎：单一服务器加载多个模型权重，同时提供 OpenAI 与 Anthropic 兼容 API，支持工具调用、结构化输出、调度与缓存。针对 RTX 3090 级多卡环境做量化与调优，README 给出各模型的吞吐、prefill 速度与 KL 质量指标，并附按卡数（1-4+）配置的运行配方。安装途径为 Docker 镜像或从源码编译，需 Linux、CUDA 13.1 及配套 NVIDIA 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个服务器通过 OpenAI 兼容与 Anthropic 兼容 API 服务多个模型
- 提供工具调用、结构化输出、调度与缓存等服务端能力
- 给出各模型在 3×RTX 3090 上的吞吐与 prefill 实测数据
- 支持 Docker 镜像与源码编译两种运行方式，附按卡数配置配方

## 适用场景

- 在多张 RTX 3090 上本地运行大模型推理服务
- 给 Claude Code 等 agent 客户端提供本地兼容 API 后端
- 按手中显卡数量选择模型与并行模式部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: QEngine is an open-source (MIT) inference engine for six models on NVIDIA RTX 3000, 4000 and 5000 series cards, with
> L12: C++/CUDA engines are built as shared libraries; the Python server loads them and handles the API, tool calls,

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 14 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 64 --> 130
    line [69, 71, 74, 77, 78, 82, 85, 87, 89, 90, 91, 93, 107, 125]
```

2026-11-16 69 → 2026-12-07 125（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `7932f80cfebc` · [字段定义](../../DATASET.md)*
