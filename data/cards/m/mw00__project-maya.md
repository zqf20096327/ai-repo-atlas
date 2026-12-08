# mw00/project-maya

⭐ 3,799 · C++ · MIT · 推送 2026-12-08 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**本地 GPU 运行多个超大 MoE 模型的推理引擎，配网页仪表盘与 API**

Project Maya 为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash 等 9 个模型各提供专用推理引擎，按对话使用情况把专家权重在 GPU、RAM 与 NVMe SSD 之间调度，并依据机器的 GPU/CPU/RAM/SSD 自动调优。提供 OpenAI 与 Anthropic 兼容 API（含工具调用）、浏览器内聊天与监控、模型下载/加载/删除页面，支持最多 8 个并发请求。源码方式安装，./setup.sh 询问模型后自动下载并启动，服务地址 127.0.0.1:8080；另提供 Windows 的 START-MAYA.bat。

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

- 为 9 个模型各建专用引擎，专家权重按热度在 GPU/RAM/SSD 间调度
- OpenAI 与 Anthropic 兼容 API，含工具调用，面向 coding agents
- 最多 8 个请求并发，浏览器内聊天、监控与模型管理页
- 提供 Maya 自有量化（XS/S/M/L 档）并公布与原模型的 token 一致率

## 适用场景

- 在单张 8-24 GB 消费级 GPU 的 PC 上本地运行 744B 级大模型
- 为 coding agents 提供本地 Anthropic/OpenAI 兼容 API 后端
- 一台 PC 上多人或多个 agent 会话共用同一模型服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L28: Models this size usually need a datacenter. Maya runs seven of them on the hardware you already have:
> L30: keeps the experts your conversation uses most on the GPU, the next ones in RAM and the rest on your NVMe SSD, and m
> L38: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2581 --> 3871
    line [2688, 2766, 2800, 2832, 2873, 2895, 2931, 2966, 2995, 3028, 3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764, 3764]
```

2026-11-08 2,688 → 2026-12-08 3,764（+1,076）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `06fe0c73c728` · [字段定义](../../DATASET.md)*
