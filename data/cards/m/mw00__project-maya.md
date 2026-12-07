# mw00/project-maya

⭐ 3,764 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在本地 GPU 上运行多个超大 MoE 模型的推理运行时**

Project Maya 为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash、Ling-3.2-air、Inkling 2、Qwen4-35B 等多个大型 MoE 模型各构建专属推理引擎，将专家权重按使用频率分层放置于 GPU、RAM 与 NVMe SSD 之间并随对话迁移；启动时自动检测 GPU/CPU/RAM/SSD 并自行调优。提供 OpenAI- 与 Anthropic 兼容 API、浏览器聊天界面、模型下载/加载/删除页面与并发请求（部分模型最多 8 路）。通过 git clone 后运行 setup.sh 安装，支持 NVIDIA、AMD、Intel Arc 与 Windows。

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

- 每个模型配专属引擎，专家权重在 GPU/RAM/NVMe SSD 间分层调度
- OpenAI- 与 Anthropic 兼容 API，支持工具调用
- 部分模型支持最多 8 个并发请求
- 内置浏览器聊天界面、监控面板与一键 setup.sh 安装

## 适用场景

- 消费级/工作站硬件上本地运行数百 B 级 MoE 模型
- 为本地编程 agent 提供 OpenAI/Anthropic 兼容 API 端点
- 一台机器多人共享本地模型服务
- 离线环境下运行模型，数据不出本机

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L28: Models this size usually need a datacenter. Maya runs seven of them on the hardware you already have:
> L38: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L51: git clone https://github.com/mw00/project-maya.git && cd project-maya

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1547 --> 3965
    line [1748, 2688, 2766, 2800, 2832, 2873, 2895, 2931, 2966, 2995, 3028, 3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764]
```

2026-11-07 1,748 → 2026-12-07 3,764（+2,016）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a918508b20bc` · [字段定义](../../DATASET.md)*
