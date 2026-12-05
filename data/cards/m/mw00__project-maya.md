# mw00/project-maya

⭐ 3,711 · Cuda · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在自有 GPU 上本地运行多个大参数 MoE 模型的推理引擎**

为消费级/工作站 GPU 构建的本地 LLM 推理引擎与仪表盘：内置针对 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash、Ling-3.2-air、Inkling 2 等模型的专用引擎，按使用频率把专家权重驻留在 GPU/RAM/NVMe 并随对话迁移，自动测量 GPU/CPU/RAM/SSD 后自调参。提供浏览器聊天界面、实时监控、模型下载/加载/删除页面，及 OpenAI 与 Anthropic 兼容 API（含工具调用），最多 8 路并发。通过 git clone 后运行 setup.sh 安装（Windows 用 START-MAYA.bat），首次运行会构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个模型配备专用引擎，专家权重在 GPU/RAM/NVMe 间分层驻留并动态迁移
- OpenAI 与 Anthropic 兼容 API，支持工具调用与最多 8 路并发请求
- 浏览器内置聊天、实时监控与模型下载/加载/删除管理页
- 自量化各模型并发布与原权重的一致率数据

## 适用场景

- 在自有 NVIDIA/AMD GPU 上本地运行超大 MoE 模型
- 为编码 agent 提供本地 OpenAI/Anthropic 兼容 API 后端
- 一台机器多人或多会话并发使用本地模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L29: **GLM-5.3**, **GLM-5.3-Flash**, **DeepSeek-V4.1-Flash-1017**, **MiniMax-M3.1-Flash**, **Hy4-Flash**, **Ling-3.2-air
> L31: them as you chat. It measures your GPUs, CPU, RAM and SSD and tunes itself to them. Nothing leaves your machine.
> L38: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1552 --> 3907
    line [2366, 1748, 2688, 2766, 2800, 2832, 2873, 2895, 2931, 2966, 2995, 3028, 3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711]
```

2026-11-02 2,366 → 2026-12-05 3,711（+1,345）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3c2032b2c7cb` · [字段定义](../../DATASET.md)*
