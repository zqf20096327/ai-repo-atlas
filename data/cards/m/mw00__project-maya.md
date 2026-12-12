# mw00/project-maya

⭐ 3,862 · C++ · MIT · 推送 2026-12-10 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在自有 GPU 上本地运行多个大型开源 LLM 并提供兼容 API**

Project Maya 是一个本地 LLM 推理项目，为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash、Ling-3.2-air、Inkling 2 等模型各提供专用引擎，采用专家权重在 GPU/RAM/NVMe SSD 间分层调度的方式运行，并按显存+内存池大小提供 XS/S/M/L 多档量化。提供浏览器聊天界面、模型下载管理页、多请求并发（最多 8 个）以及 OpenAI/Anthropic 兼容 API。面向想在自有硬件上运行这些模型的用户；不同模型的硬件门槛从 8 GB 显卡到数百 GB 内存池不等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个模型配备专用引擎，专家权重按使用频率在 GPU/RAM/SSD 间分层调度
- 提供 OpenAI- 和 Anthropic 兼容 API，支持工具调用与最多 8 个并发请求
- 内置浏览器聊天界面、实时监控、模型下载/加载/删除管理页
- 量化与原模型的一致率以数据标出（如 Maya-S 对原模型 next-token 一致率 92.6%）

## 适用场景

- 在自有工作站 GPU 上本地运行超大参数开源模型
- 为本地运行的 coding agent 提供 OpenAI/Anthropic 兼容接口
- 用 --bench 命令测量并分享自己在特定硬件上的推理速度

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L29: Models this size usually need a datacenter. Maya runs seven of them on the hardware you already have:
> L39: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L56: The setup asks which model you want, downloads it, builds everything once and **starts the model**. Then open

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2775 --> 3960
    line [2873, 2895, 2931, 2966, 2995, 3028, 3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764, 3799, 3840, 3862]
```

2026-11-13 2,873 → 2026-12-12 3,862（+989）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `21882783a2c5` · [字段定义](../../DATASET.md)*
