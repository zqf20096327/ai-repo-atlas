# bpx03/QEngine

⭐ 218 · Cuda · MIT · 推送 2026-12-15 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**面向 RTX 3090 级显卡的本地 LLM 推理引擎与 API 服务器**

用 C++/CUDA 编写、以共享库形式构建的推理引擎，配 Python 服务器提供 OpenAI 与 Anthropic 兼容 API、工具调用、结构化输出、调度与缓存。针对 RTX 3000/4000/5000 系列卡上的七个模型提供调优配置与量化权重，附各模型的显卡数量、主机内存需求与质量指标（KL、top-1 agreement）。支持 Docker 镜像或源码构建，仅支持 Linux，无 API key 机制。基准数据来自作者单台 3×RTX 3090 机器。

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

- 一个服务器经 OpenAI/Anthropic 兼容 API 服务七个模型
- 提供 Docker 镜像与源码构建（CUDA 13.1、CMake、Ninja）两种运行方式
- 附各模型显卡数量、主机内存需求与 KL/top-1 质量指标
- 支持工具调用、结构化输出、KV cache 量化与 GPU P2P

## 适用场景

- 在多张 RTX 3090 上本地跑大参数模型并对外提供 API
- 为 Claude Code 等 agent 客户端提供本地模型后端
- 按显卡数量选择不同模型的量化配置与并行模式

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: QEngine is an open-source (MIT) inference engine for six models on NVIDIA RTX 3000, 4000 and 5000 series cards, with
> L11: **OpenAI-compatible** and an **Anthropic-compatible** API (it works with agent clients such as Claude Code). The
> L12: C++/CUDA engines are built as shared libraries; the Python server loads them and handles the API, tool calls,

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 55 --> 232
    line [69, 71, 74, 77, 78, 82, 85, 87, 89, 90, 91, 93, 107, 125, 158, 183, 193, 196, 201, 211, 218]
```

2026-11-17 69 → 2026-12-16 218（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `a0e32f218163` · [字段定义](../../DATASET.md)*
