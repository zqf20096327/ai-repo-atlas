# mw00/project-maya

⭐ 4,473 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mw00/project-maya) · [官网](https://mayaengine.dev) · 个人维护

**在消费级硬件本地运行 26B-748B 开源 MoE 模型的推理引擎**

本地 LLM 推理引擎：将 MoE 模型的专家权重分层放在 VRAM、系统 RAM 与 NVMe SSD 上，使 8 GB 显存的 PC 可运行 26B-748B 参数模型。提供浏览器聊天 UI、监控页与 OpenAI/Anthropic 兼容 API（含工具调用），支持最多 8 个并发请求。覆盖 NVIDIA（1-16 GPU）、AMD、Intel Arc（预览）、Windows/Linux，Apple Silicon 实验性支持。安装方式为 git clone 后运行 setup.sh（Linux）或 START-MAYA.bat（Windows），setup 按硬件推荐模型量化档位。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VRAM+RAM+NVMe 分层放置专家权重，8 GB 显存起步
- OpenAI 与 Anthropic 兼容 API，含工具调用
- 内置浏览器聊天 UI、live Monitor、Models 页与 Turbo 按钮
- 公开各量化档相对原版权重的 next-token 一致率数据

## 适用场景

- 在自己的 PC 上本地运行 DeepSeek/GLM 等 300B 级 MoE 模型
- 为编码 agent 提供本地 OpenAI 兼容 API 端点
- 按机器的 RAM/VRAM 配置挑选合适的量化档位

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L31: Maya runs inference locally. Depending on the model, it can use GPU memory, system RAM, and a fast NVMe SSD, with N
> L35: - **APIs and tools:** OpenAI- and Anthropic-compatible APIs with tool calls, ready for coding agents.
> L47: On Linux, run the commands below. On Windows, clone the repository and run `START-MAYA.bat` from the project folder

## 星数曲线

```mermaid
xychart-beta
    title "mw00/project-maya 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3244 --> 4584
    line [3355, 3399, 3457, 3500, 3542, 3577, 3608, 3677, 3711, 3734, 3764, 3799, 3840, 3862, 3880, 3896, 3954, 4033, 4075, 4166, 4216, 4262, 4310, 4355, 4406, 4440, 4473]
```

2026-11-26 3,355 → 2026-12-25 4,473（+1,118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2755721d82e4` · [字段定义](../../DATASET.md)*
