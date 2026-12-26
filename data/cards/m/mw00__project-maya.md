# mw00/project-maya

⭐ 4,493 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://mayaengine.dev) · 个人维护 · 中文 README

**本地运行 26B-748B 开源 MoE 模型的推理引擎**

Maya 在自有硬件上本地运行大语言模型推理，按模型将权重分布在 GPU 显存、系统内存与 NVMe SSD 之间，最低 8 GB 显存即可运行部分模型。提供浏览器聊天界面、Monitor 页面与 OpenAI/Anthropic 兼容 API（含工具调用），支持最多 8 个并发请求，覆盖 DeepSeek、GLM、MiniMax、Qwen、Ling、Mistral 等模型的 Maya 自制量化档位，附各档位与原模型 next-token 一致率数据。Linux 一键脚本安装，Windows 克隆仓库后运行 START-MAYA.bat。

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

- 将 MoE 模型分布到 VRAM/RAM/NVMe，最低 8 GB 显存可运行部分模型
- OpenAI 与 Anthropic 兼容 API，支持工具调用与最多 8 个并发请求
- 内置浏览器聊天界面、Monitor 与 Models 页面，setup.sh 自动推荐适配档位
- 各量化档位附与原始 FP8 模型的 next-token 一致率与准确率测量

## 适用场景

- 在没有大显存工作站的 PC 上本地运行超大 MoE 模型
- 为编码 agent 提供本地 OpenAI/Anthropic 兼容 API
- 通过浏览器界面本地聊天并监控推理状态

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7:  Run large language models on your own hardware.
> L31: Maya runs inference locally. Depending on the model, it can use GPU memory, system RAM, and a fast NVMe SSD, with N
> L35: - **APIs and tools:** OpenAI- and Anthropic-compatible APIs with tool calls, ready for coding agents.

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3290 --> 4602
    line [3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764, 3799, 3840, 3862, 3880, 3896, 3954, 4033, 4075, 4166, 4216, 4262, 4310, 4355, 4406, 4440, 4473, 4493]
```

2026-11-27 3,399 → 2026-12-26 4,493（+1,094）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4dc4c83232df` · [字段定义](../../DATASET.md)*
