# NVIDIA/TensorRT-Edge-LLM

⭐ 676 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/TensorRT-Edge-LLM) · 组织维护

**面向 NVIDIA 边缘平台的 C++ LLM/VLM 推理运行时**

NVIDIA 出品的 C++ 推理运行时，覆盖文本、视觉、音频、语音与动作模型，目标平台为 Jetson、DRIVE 与 DGX Spark。工作流包括将 Hugging Face 检查点导出为 ONNX 并构建 C++ 引擎，另有不经 ONNX 的实验性直接构建路径；提供 trtedge CLI、Python API 与实验性 OpenAI 兼容服务器，支持量化、投机解码与 in-flight batching。默认通过 PyPI wheel 安装无需编译，Windows 提供 C++ 源码构建指引，仓库内置供 Codex/Cursor/Claude Code 使用的 agent skills。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 Jetson/DRIVE/DGX Spark 平台的多模态（文本/视觉/音频/语音/动作）推理运行时
- trtedge CLI 统一聊天、服务、引擎构建与 ONNX 导出
- 实验性 OpenAI 兼容服务器（vLLM 风格 API）与 in-flight batching
- 内置 agent skills 支持 Claude Code/Codex/Cursor 驱动安装与服务等任务

## 适用场景

- 在 Jetson 或 DRIVE 平台上部署车机助手、语音交互与场景理解
- 机器人上的自然语言交互、任务规划与视觉问答
- 工业物联网设备的 NLP 监测与预测性维护
- 边缘设备上的离线聊天与低延迟推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L28: TensorRT Edge-LLM is NVIDIA's C++ inference runtime for text, vision, audio, speech, and action models on NVIDIA Je
> L32: For a supported target, install a published Python wheel
> L100: - **Python API and OpenAI-Compatible Server** - vLLM-style API and OpenAI-compatible server

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-Edge-LLM 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 638 --> 679
    line [641, 642, 644, 647, 650, 653, 657, 659, 663, 666, 669, 670, 671, 672, 674, 676, 676]
```

2026-11-26 641 → 2026-12-25 676（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9ddc9415d001` · [字段定义](../../DATASET.md)*
