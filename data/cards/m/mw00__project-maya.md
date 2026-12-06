# mw00/project-maya

⭐ 3,734 · C++ · MIT · 推送 2026-12-05 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在本地 GPU 上运行多个超大 MoE 模型的推理引擎，带兼容 API**

为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash 等多款大参数模型提供本地推理引擎：按对话热度把专家权重在 GPU、RAM 与 NVMe SSD 之间调度，并依据机器的 GPU/CPU/RAM/SSD 自动调优。每个模型有专属引擎与多档量化（XS/S/M/L），提供 OpenAI 与 Anthropic 兼容 API、浏览器聊天界面、模型管理页与并发请求（至多 8 个）。从 8 GB 显存起步，支持 NVIDIA 与 AMD、Linux 与 Windows，通过 setup.sh 一键安装。README 给出各档量化的下一 token 一致率与用户实测基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家权重在 GPU/RAM/NVMe SSD 间自动分层调度与自调优
- OpenAI- 与 Anthropic-兼容 API，支持工具调用与并发请求
- 每个模型提供 XS/S/M/L 多档量化，标注下一 token 一致率
- 内置浏览器聊天界面、实时监控与模型下载/加载/删除管理页

## 适用场景

- 在消费级或多卡工作站上本地运行 744B/748B 级别模型
- 为本地编码 agent 提供 OpenAI/Anthropic 兼容接口
- 单机多人共享一块或多块 GPU 同时发起请求

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L28: Models this size usually need a datacenter. Maya runs five of them on the hardware you already have:
> L38: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L51: git clone https://github.com/mw00/project-maya.git && cd project-maya

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1550 --> 3932
    line [1748, 2688, 2766, 2800, 2832, 2873, 2895, 2931, 2966, 2995, 3028, 3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734]
```

2026-11-06 1,748 → 2026-12-06 3,734（+1,986）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `806ebc1bc01d` · [字段定义](../../DATASET.md)*
