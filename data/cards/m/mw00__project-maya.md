# mw00/project-maya

⭐ 4,602 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://mayaengine.dev) · 个人维护 · 中文 README

**本地运行 26B-748B 开源 MoE 模型，跨 VRAM/RAM/NVMe 分层**

一个本地大模型推理引擎：将开源 MoE 模型的权重分层放置于 GPU 显存、系统内存与 NVMe SSD 上运行，声称从 8 GB 显卡的配置即可起步。提供浏览器聊天界面、模型页与监控页，暴露 OpenAI 与 Anthropic 兼容 API（含工具调用）。内置各模型的量化档位与内存建议表，安装时按硬件推荐档位，支持 1-16 块 NVIDIA GPU、AMD 与 Intel Arc（预览），Linux/Windows，Apple Silicon 为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型权重跨 VRAM、RAM 与 NVMe 分层放置，部分档位专家权重驻留 NVMe
- 提供 OpenAI 与 Anthropic 兼容 API，支持工具调用
- 浏览器内置聊天 UI、监控页与模型页，setup.sh 一条命令安装
- 每个模型给出量化档位、磁盘占用与 RAM+VRAM 建议对照表

## 适用场景

- 在没有大显存工作站的家用电脑上运行 DeepSeek/GLM 等大模型
- 给编码 Agent 提供本地 OpenAI 兼容 API 后端
- 对比不同量化档位在自己硬件上的可行配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  Run large language models on your own hardware.
> L32: Maya runs inference locally. Depending on the model, it can use GPU memory, system RAM, and a fast NVMe SSD, with N
> L36: - **APIs and tools:** OpenAI- and Anthropic-compatible APIs with tool calls, ready for coding agents.

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3436 --> 4708
    line [3542, 3577, 3608, 3677, 3711, 3734, 3764, 3799, 3840, 3862, 3880, 3896, 3954, 4033, 4075, 4166, 4216, 4262, 4310, 4355, 4406, 4440, 4473, 4493, 4521, 4549, 4602]
```

2026-12-01 3,542 → 2026-12-31 4,602（+1,060）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f5c54c7421fa` · [字段定义](../../DATASET.md)*
