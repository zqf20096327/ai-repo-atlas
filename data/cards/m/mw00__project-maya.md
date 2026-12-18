# mw00/project-maya

⭐ 4,166 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在自有 GPU 上本地运行多款开源大模型并提供 OpenAI/Anthropic 兼容 API 的推理引擎**

Project Maya 为多款大模型（GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash、Ling-3.2-air、Inkling 2、Qwen4 等）提供本地推理运行时：每个模型有专属引擎，按对话热度把专家权重在 GPU、RAM 与 NVMe SSD 间调度，并按机器硬件自动调优。提供浏览器内聊天界面、模型下载/加载/删除管理页、基准测试命令，以及带工具调用的 OpenAI 与 Anthropic 兼容 API。通过 git clone 后运行 setup.sh（Windows 为 START-MAYA.bat）安装启动。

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

- 每个模型有专属引擎，权重在 GPU/RAM/SSD 间按对话调度
- OpenAI 与 Anthropic 兼容 API，支持工具调用
- 最多 8 个请求并发（部分 Flash 模型）
- 内置聊天界面、模型管理页与 --bench 基准测试

## 适用场景

- 在自己的 NVIDIA/AMD/Intel Arc 显卡上本地运行超大参数量模型
- 给编码 agent 提供本地 OpenAI/Anthropic 兼容接口
- 多人或多个 agent 会话共用一台机器的推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L31: **GLM-5.3**, **GLM-5.3-Flash**, **DeepSeek-V4.1-Flash-1214** and **-1017**, **MiniMax-M3.1-Flash**, **Hy4-Flash**, 
> L40: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L44:  levels, a Models page that downloads, loads and deletes models, a Turbo button, a one-command setup.

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2915 --> 4279
    line [3028, 3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764, 3799, 3840, 3862, 3880, 3896, 3954, 4033, 4075, 4166]
```

2026-11-19 3,028 → 2026-12-18 4,166（+1,138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5cc86baa38df` · [字段定义](../../DATASET.md)*
