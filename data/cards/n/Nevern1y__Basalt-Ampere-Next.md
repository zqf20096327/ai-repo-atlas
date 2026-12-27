# Nevern1y/Basalt-Ampere-Next

⭐ 22 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Nevern1y/Basalt-Ampere-Next) · 个人维护

**RTX 30 系显卡本地运行超显存 MoE 模型的推理引擎**

Basalt 的独立分支，面向 Windows/Linux 的本地推理引擎，支持 .basalt/GGUF/Safetensors 三种模型格式，目标是让权重超出显存的大模型在消费级 PC 上运行。核心机制：按 token 使用频率将 MoE 专家在显存与系统内存之间分配、针对量化权重的 CUDA kernel、DFlash2 多 token 提议验证、提示前缀与模型状态复用以加速 coding agent 分支回溯。提供 OpenAI 兼容 API（端口 19940），发布 ZIP 包需 Python 3.12。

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

- MoE 专家显存/内存混合卸载，RTX 3080 10GB 可运行 Qwen4-35B-A3B NVFP4 等模型
- OpenAI 兼容 API（http://127.0.0.1:19940/v1）供 coding agent 接入
- 对话前缀复用与已保存模型状态，支持 agent 分支回溯
- 单一界面统一管理 .basalt/GGUF/Safetensors 三种格式与对应运行时

## 适用场景

- 在 10GB 级显存的 RTX 30 系显卡上本地运行 MoE 大模型
- 为本地 coding agent 提供 OpenAI 兼容推理后端
- 加载已有的 GGUF 或 Safetensors 模型进行本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Basalt Ampere Next is an independent fork of Basalt. We work inside the inference engine, from the CUDA kernels tha
> L49: Point your OpenAI-compatible client at `http://127.0.0.1:19940/v1` and select `local`. The first request loads the 

## 星数曲线

```mermaid
xychart-beta
    title "Nevern1y/Basalt-Ampere-Next 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7 --> 23
    line [8, 15, 20, 22]
```

2026-12-24 8 → 2026-12-27 22（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fef00b49682a` · [字段定义](../../DATASET.md)*
