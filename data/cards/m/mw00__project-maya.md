# mw00/project-maya

⭐ 3,677 · Cuda · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在自有 GPU 上本地运行 GLM/DeepSeek/MiniMax 等大模型并提供兼容 API**

Project Maya 提供一组本地 LLM 推理引擎，每个收录模型各配一个专用引擎，将专家权重分层放置于 GPU、RAM 与 NVMe SSD 并按对话动态调度，自测硬件后自动调参。支持 NVIDIA（V100/RTX 20 起）与 AMD（Linux）、Windows，开放 OpenAI- 与 Anthropic 兼容 API，含工具调用与最多 8 路并发请求。通过 git clone 后运行 setup.sh/START-MAYA.bat 一键安装并启动模型，浏览器内含聊天、监控与模型管理页。各量化档按 VRAM+RAM 总量分 XS/S/M/L 层级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个模型专用引擎，专家权重在 GPU/RAM/SSD 间动态调度
- OpenAI- 与 Anthropic 兼容 API，支持工具调用，面向 coding agents
- 自量化并公布与原模型 next-token 一致率与零样本准确率数据
- 浏览器内置聊天、实时监控、模型下载/加载/删除页与 --bench 基准工具

## 适用场景

- 在自己的工作站 GPU 上本地运行超大规模 MoE 模型
- 为 coding agents 提供本地 OpenAI/Anthropic 兼容端点
- 多卡环境部署支持多人或多会话并发的推理服务
- 在 8 GB 显存起步的机器上运行多模态小模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L28: **GLM-5.3**, **GLM-5.3-Flash**, **DeepSeek-V4.1-Flash-1017**, **MiniMax-M3.1-Flash**, **Hy4-Flash**, **Ling-3.2-air
> L37: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L46: git clone https://github.com/mw00/project-maya.git && cd project-maya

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `07dea483f81b` · [字段定义](../../DATASET.md)*
