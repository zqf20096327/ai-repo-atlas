# mw00/project-maya

⭐ 3,542 · Cuda · MIT · 推送 2026-11-29 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**消费级 GPU 上本地运行多个超大 MoE 模型的推理引擎**

本地 LLM 推理运行时：为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash、Inkling 2、Ling-3.2-air 等大参数 MoE 模型各配专用引擎，采用专家分层放置策略（常用专家驻留 GPU、其余在 RAM 与 NVMe 间调度），并按机器的 GPU/CPU/RAM/SSD 自动调优。提供 OpenAI 与 Anthropic 兼容 API（含工具调用）、浏览器聊天界面、模型下载/加载/删除管理页、并发请求与基准测试命令。从 git clone 后由 setup.sh 一键安装并启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家分层调度：GPU/RAM/NVMe 三级放置，低显存可跑超大模型
- OpenAI 与 Anthropic 兼容 API，支持工具调用与最多 8 路并发
- 每种模型有专属引擎与自研量化（Maya-S/M/L 等分档）
- 内置浏览器聊天、实时监控与 --bench 基准测试

## 适用场景

- 在自己的 NVIDIA/AMD GPU 工作站上本地运行超大开源模型
- 为编码 agent 提供本地 OpenAI/Anthropic 兼容 API 端点
- 一台 PC 上多人或多个 agent 会话共享同一模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L27: Models this size usually need a datacenter. Maya runs five of them on the hardware you already have:
> L37: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L46: git clone https://github.com/mw00/project-maya.git && cd project-maya

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1569 --> 3721
    line [2069, 2141, 2196, 2269, 2323, 2366, 1748, 2688, 2766, 2800, 2832, 2873, 2895, 2931, 2966, 2995, 3028, 3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542]
```

2026-10-28 2,069 → 2026-11-30 3,542（+1,473）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `16a51ca1965a` · [字段定义](../../DATASET.md)*
