# mw00/project-maya

⭐ 4,033 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在自己 GPU 上本地运行超大 MoE 模型的推理引擎**

Project Maya 为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash、Ling-3.2-air、Inkling 2 等 MoE 模型提供每模型一个的推理引擎，采用专家分级存放（GPU/RAM/NVMe）并随对话调度，自动测量本机 GPU/CPU/RAM/SSD 并自调参。内置浏览器聊天界面、模型下载/加载/删除页面、实时监控与一键 setup，提供 OpenAI 与 Anthropic 兼容 API、并发请求、图片读取、思考等级与工具调用。从 8 GB 显存起步，支持 NVIDIA/AMD/Intel Arc，数据不离开本机。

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

- 专家分级存放与调度：GPU/RAM/NVMe 三级，随对话迁移
- OpenAI- 与 Anthropic 兼容 API，支持工具调用与最多 8 路并发
- 每模型专用引擎，提供自量化 Maya quant 及第三方 GGUF/EXL3 量化
- 一键 setup.sh 自动测量硬件、推荐并启动模型，含浏览器聊天与监控

## 适用场景

- 在单张或多张消费级/数据中心 GPU 上本地部署超大模型
- 为 coding agents 提供本地 OpenAI/Anthropic 兼容推理端点
- 一台 PC 上多人或多 agent 会话共享同一模型服务
- 多卡间自动切分模型层运行本地聊天服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L29: Models this size usually need a datacenter. Maya runs seven of them on the hardware you already have:
> L31: keeps the experts your conversation uses most on the GPU, the next ones in RAM and the rest on your NVMe SSD, and m
> L39: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `5d92a9b0f650` · [字段定义](../../DATASET.md)*
