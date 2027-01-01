# Nevern1y/Basalt-Ampere-Next

⭐ 40 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Nevern1y/Basalt-Ampere-Next) · 个人维护

**消费级 GPU 上运行大模型的 Basalt 独立分支推理引擎**

Basalt 的独立分支，面向显存不足以容纳完整权重的消费级 NVIDIA GPU 提供本地推理运行时。内置 10 个原生 CUDA 适配器，并通过可选运行时支持 GGUF（llama.cpp）与 Safetensors（Transformers）格式。核心机制包括：MoE 专家在 VRAM 与系统内存间的分层放置、GPU 显存统一预算管理、DFlash2/MTP 多 token 投机解码、会话前缀复用。提供 Windows/Linux x64 预编译 ZIP 包，以 OpenAI 兼容 API（127.0.0.1:19940/v1）暴露接口。README 明确多数适配器尚未经完整权重端到端验证，征召社区测试报告。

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

- MoE 专家 VRAM/RAM 分层放置，权重超出显存也可运行
- 10 个原生 CUDA 适配器，共享统一 GPU 显存预算
- DFlash2 / MTP 投机解码与对话前缀复用
- OpenAI 兼容本地 API，支持 .basalt/GGUF/Safetensors 格式

## 适用场景

- 在 RTX 3080 等消费级显卡上本地运行 30B 级 MoE 模型
- 为本地聊天和 coding agent 提供离线推理后端
- 在低显存（≤12GB）环境测试量化模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: Basalt Ampere Next is an independent fork of Basalt. We work inside the inference engine, from the CUDA kernels tha
> L108: Point your OpenAI-compatible client at `http://127.0.0.1:19940/v1` and select `local`. The first request loads the
> L117: |`.gguf`|llama.cpp · CPU or CUDA|`python launch.py --install llama`|

## 星数曲线

```mermaid
xychart-beta
    title "Nevern1y/Basalt-Ampere-Next 星数(近 8 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 43
    line [8, 15, 20, 22, 26, 34, 36, 40]
```

2026-12-24 8 → 2027-01-01 40（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `30069494ebf0` · [字段定义](../../DATASET.md)*
