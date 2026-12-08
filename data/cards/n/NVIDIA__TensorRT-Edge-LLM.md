# NVIDIA/TensorRT-Edge-LLM

⭐ 659 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/NVIDIA/TensorRT-Edge-LLM) · 组织维护

**NVIDIA 边缘平台的 C++ LLM/VLM 推理运行时**

NVIDIA 发布的 C++ 推理运行时，面向 Jetson、DRIVE、DGX Spark 平台运行文本、视觉、音频、语音与动作模型。提供两条引擎构建路径：将 Hugging Face 检查点导出为 ONNX 后构建 C++ 引擎，以及实验性的免 ONNX 直接构建；两种路径共用同一 C++ 部署运行时。安装采用 PyPI wheel，附 trtedge CLI（聊天、服务、引擎构建、ONNX 导出）与 OpenAI 兼容服务器，并内置 agent skills 目录供 Codex、Cursor、Claude Code 等宿主调用。C++ 源码构建支持 Windows x64 与 ARM。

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

- C++ 推理运行时，覆盖文本/视觉/音频/语音/动作模型
- ONNX 导出与实验性免 ONNX 两条引擎构建路径
- trtedge CLI 与 OpenAI 兼容服务器
- 内置 agent skills（安装/服务/模型转换/插件开发等）

## 适用场景

- 在 Jetson 上部署车载语音助手与场景理解
- 机器人上的自然语言交互与任务规划
- 边缘设备上的离线聊天与低延迟推理
- 让编码 agent 自动完成安装、服务与模型转换流程

## 场景标签

`多模态` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L27: TensorRT Edge-LLM is NVIDIA's C++ inference runtime for text, vision, audio, speech, and action models on NVIDIA Je
> L99: - **Python API and OpenAI-Compatible Server** - vLLM-style API and OpenAI-compatible server

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-Edge-LLM 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 595 --> 664
    line [600, 623, 627, 629, 631, 632, 631, 633, 635, 637, 641, 642, 644, 647, 650, 653, 657, 659, 659]
```

2026-11-07 600 → 2026-12-08 659（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `834dbc7f5483` · [字段定义](../../DATASET.md)*
