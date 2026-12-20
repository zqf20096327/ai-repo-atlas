# mw00/project-maya

⭐ 4,262 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在自有 GPU/内存上本地运行多个超大 MoE 模型的推理引擎**

为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash 等多个大参数模型各提供专门引擎，按对话热度把专家权重在 GPU、RAM 与 NVMe SSD 之间调度，并按硬件自动调优；提供 OpenAI 与 Anthropic 兼容 API（含工具调用）、浏览器聊天与监控界面、模型下载管理页与并发请求（部分模型最多 8 路）。支持 NVIDIA（V100/RTX 20 起）、AMD、Intel Arc 与 Windows。通过 git clone 后运行 setup.sh（Windows 用 START-MAYA.bat）一键安装并启动模型。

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

- 每个模型配备专用引擎，专家权重在 GPU/RAM/SSD 间自动调度
- 提供 OpenAI- 与 Anthropic- 兼容 API，支持工具调用与最多 8 路并发
- 支持 NVIDIA、AMD、Intel Arc 与 Windows，从 8 GB VRAM 起
- 内置浏览器聊天界面、实时监控与模型下载/加载/删除管理页

## 适用场景

- 在没有数据中心的本地工作站上运行 744B/748B 级别模型
- 为本地编码 agent 提供 OpenAI/Anthropic 兼容的工具调用接口
- 一台 PC 上多人或多会话同时使用模型
- 混合 NVIDIA/AMD/Arc 显卡与有限内存的机器上选配合适量化

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L41: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L56: git clone https://github.com/mw00/project-maya.git && cd project-maya
> L102: All of them run on NVIDIA from the V100 / RTX 20 on, and on AMD and Windows (see

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3006 --> 4376
    line [3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764, 3799, 3840, 3862, 3880, 3896, 3954, 4033, 4075, 4166, 4216, 4262]
```

2026-11-21 3,120 → 2026-12-20 4,262（+1,142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `72691df874ea` · [字段定义](../../DATASET.md)*
