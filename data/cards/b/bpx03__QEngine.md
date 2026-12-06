# bpx03/QEngine

⭐ 107 · Cuda · MIT · 推送 2026-12-05 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**面向 RTX 30/40/50 系显卡的本地 LLM 推理引擎与 OpenAI/Anthropic 兼容服务**

C++/CUDA 编写的推理引擎，以共享库形式提供，由 Python 服务加载并暴露 OpenAI 兼容与 Anthropic 兼容 API（可接 Claude Code 等 agent 客户端），支持工具调用、结构化输出、调度与缓存。针对 RTX 3090 等卡调优，一张服务器载入六种模型，README 给出各模型的显卡数量、主机内存需求与解码/prefill 吞吐数据，以及 Docker 或源码两种运行路径。需 Linux 与 CUDA 13.1；服务器无 API key，默认仅监听 127.0.0.1。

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

- C++/CUDA 引擎 + Python 服务，单服务器提供 OpenAI/Anthropic 兼容 API、工具调用与结构化输出
- 六个模型（含 Qwen3.8、DeepSeek-V4.1-Flash、GLM-5.3-Flash、gpt-oss-120B）无需额外配置即可切换
- 支持 GPU P2P、管线/张量并行、4-bit KV cache 等多卡与显存调配选项
- 提供 Docker 镜像、docker compose、监控面板与 Prometheus 指标

## 适用场景

- 在 3×RTX 3090 家庭工作站上本地运行多个开源大模型
- 给 Claude Code 等 agent 客户端提供本地 Anthropic 兼容后端
- 按显存/内存条件选择 1-4 卡部署方案与并行模式

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: QEngine is an open-source (MIT) inference engine for six models on NVIDIA RTX 3000, 4000 and 5000 series cards, with
> L10: nothing extra to install or set for any of them (tuned on the RTX 3090). One server serves any of them through an
> L12: C++/CUDA engines are built as shared libraries; the Python server loads them and handles the API, tool calls,

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 13 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 66 --> 110
    line [69, 71, 74, 77, 78, 82, 85, 87, 89, 90, 91, 93, 107]
```

2026-11-16 69 → 2026-12-06 107（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `7de745174403` · [字段定义](../../DATASET.md)*
