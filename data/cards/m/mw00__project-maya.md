# mw00/project-maya

⭐ 4,473 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://mayaengine.dev) · 个人维护

**在自己 GPU 上本地运行多个开源大模型的推理引擎与量化方案**

为 GLM-5.3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash、Hy4-Flash 等 10 余个大参数 MoE 模型提供专用推理引擎与量化版本，通过将活跃专家放在 GPU、其余放入内存与 NVMe 并按对话动态调度，使消费级硬件可运行数据中心规模的模型；自动测量 GPU/CPU/RAM/SSD 并自调优，提供 OpenAI 与 Anthropic 兼容 API（含工具调用）、并发请求、浏览器聊天界面、模型管理与一键安装脚本。面向拥有本地 GPU 的个人用户与开发者。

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

- 按使用频率在 GPU/RAM/SSD 间调度 MoE 专家并自动适配硬件
- OpenAI 与 Anthropic 兼容 API，支持工具调用与最多 8 个并发请求
- 自带浏览器聊天界面、实时监控与模型下载/加载/删除管理页
- 每款模型提供按显存+内存分级的多档量化（XS/S/M/L）

## 适用场景

- 在本地 GPU 上运行 744B 等超大模型而无需数据中心
- 为编程 Agent 提供本地化的兼容 API 后端
- 离线环境下进行模型推理，数据不出本机
- 多会话 Agent 场景下并行处理多个请求

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L31: Models this size usually need a datacenter. Maya runs eight of them on the hardware you already have:
> L41: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L53: ## Quick start

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3168 --> 4555
    line [3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764, 3799, 3840, 3862, 3880, 3896, 3954, 4033, 4075, 4166, 4216, 4262, 4310, 4355, 4406, 4440]
```

2026-11-25 3,283 → 2026-12-24 4,440（+1,157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `14edb1317cbe` · [字段定义](../../DATASET.md)*
