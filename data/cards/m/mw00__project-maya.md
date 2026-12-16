# mw00/project-maya

⭐ 4,075 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在自有 GPU 上本地运行多个超大 MoE 模型的推理引擎与仪表盘**

本地 LLM 推理运行时，为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash、Inkling 2、Ling-3.2-air、Qwen4-35B-A3B 等模型各提供专用引擎，按使用频率把专家权重在 GPU、RAM 与 NVMe SSD 间调度，并依据机器硬件自动调优。提供浏览器内聊天界面、实时监控、模型下载/加载/删除页面，以及 OpenAI 与 Anthropic 兼容 API，支持并发请求与工具调用。安装通过 git clone 后运行 setup.sh（Windows 用 START-MAYA.bat），8 GB 显存起步，支持 NVIDIA、AMD、Intel Arc。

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

- 每个模型配有专用引擎，权重按需在 GPU/RAM/SSD 间调度
- OpenAI 与 Anthropic 兼容 API，支持工具调用与最多 8 个并发请求
- 提供自研量化档位（XS/S/M/L），并公布与原模型 next-token 一致率等测量数据
- 自带浏览器聊天界面、模型管理页与 --bench 基准命令

## 适用场景

- 在消费级或工作站 GPU 上本地运行 744B 级别的大模型
- 为本地编码 agent 提供 OpenAI/Anthropic 兼容的推理后端
- 一台机器多人或多 session 并发使用本地模型

## 场景标签

`推理引擎` `模型量化` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L30: Models this size usually need a datacenter. Maya runs seven of them on the hardware you already have:
> L40: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L54: ./setup.sh

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2860 --> 4139
    line [2966, 2995, 3028, 3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764, 3799, 3840, 3862, 3880, 3896, 3954, 4033]
```

2026-11-17 2,966 → 2026-12-16 4,033（+1,067）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ae54607f0e1b` · [字段定义](../../DATASET.md)*
