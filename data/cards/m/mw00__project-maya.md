# mw00/project-maya

⭐ 4,216 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://huggingface.co/peasantsmith) · 个人维护

**在自有 GPU 上本地运行多个超大 MoE 模型的推理引擎**

Project Maya 为 GLM、DeepSeek、MiniMax、Qwen 等多个大参数 MoE 模型各构建专用引擎，采用专家分层放置策略（常用专家驻留 GPU、其余放入 RAM 与 NVMe 并随对话移动），并按 GPU/CPU/RAM/SSD 实测自动调优。提供 OpenAI 与 Anthropic 兼容 API（含工具调用）、浏览器内聊天与监控、模型下载管理页与并发请求。数据不出本机。通过 git clone 后运行 setup.sh（Windows 为 START-MAYA.bat）完成下载、编译与启动。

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

- 每个模型配备专属引擎，专家在 GPU/RAM/SSD 间动态移动
- OpenAI 与 Anthropic 兼容 API，支持工具调用与并发请求（最多 8 个）
- 浏览器内聊天、实时监控与模型下载/加载/删除管理页
- 各模型提供按显存+内存分级的多档量化（XS/S/M/L）

## 适用场景

- 在单张 8GB 起的消费级 GPU 上本地运行百亿到千亿参数模型
- 为编码 agent 提供本地 OpenAI/Anthropic 兼容 API 端点
- 离线/隐私场景下跑大模型对话与图片理解
- 一台 PC 上多人或多个 agent 会话共用本地模型

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L31: Models this size usually need a datacenter. Maya runs eight of them on the hardware you already have:
> L41: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L56: git clone https://github.com/mw00/project-maya.git && cd project-maya

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2953 --> 4330
    line [3067, 3120, 3153, 3218, 3283, 3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764, 3799, 3840, 3862, 3880, 3896, 3954, 4033, 4075, 4166, 4216]
```

2026-11-20 3,067 → 2026-12-19 4,216（+1,149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7570cf9af038` · [字段定义](../../DATASET.md)*
