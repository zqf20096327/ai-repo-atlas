# mw00/project-maya

⭐ 3,677 · Cuda · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在自有 GPU 上本地运行超大 MoE 模型并提供 OpenAI/Anthropic 兼容 API**

为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash、Ling-3.2-air、Inkling 2 等大参数模型提供本地推理运行时：每个模型有专属引擎，将活跃专家置于 GPU、其余分层的放入 RAM 与 NVMe SSD 并随对话换页，自动测量 GPU/CPU/RAM/SSD 并自适应调参。提供多种位宽量化档位（XS/S/M/L），附带浏览器聊天界面、实时监控、模型下载管理页、Turbo 按钮与一键 setup.sh 安装。数据不出本机。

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

- 专家分层放置于 GPU/RAM/NVMe 并随对话动态调度
- OpenAI- 与 Anthropic- 兼容 API，支持工具调用与最多 8 路并发
- 提供 XS/S/M/L 多档量化及与原模型的一致率数据
- git clone 后 setup.sh 一键完成下载、构建与启动

## 适用场景

- 在自己的 NVIDIA/AMD GPU 上本地运行数百 B 级开源模型
- 为本地编码 Agent 提供 OpenAI/Anthropic 兼容接口
- 单机多人或多 Agent 会话共享一台推理主机

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L28: Models this size usually need a datacenter. Maya runs five of them on the hardware you already have:
> L38: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L47: git clone https://github.com/mw00/project-maya.git && cd project-maya

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1556 --> 3869
    line [2323, 2366, 1748, 2688, 2766, 2800, 2832, 2873, 2895, 2931, 2966, 2995, 3028, 3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677]
```

2026-11-01 2,323 → 2026-12-04 3,677（+1,354）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a151eb1df6e9` · [字段定义](../../DATASET.md)*
