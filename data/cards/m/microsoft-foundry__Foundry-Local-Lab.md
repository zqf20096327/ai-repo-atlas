# microsoft-foundry/Foundry-Local-Lab

⭐ 137 · C# · MIT · 推送 2026-12-13 · [GitHub](https://github.com/microsoft-foundry/Foundry-Local-Lab) · 组织维护

**本地运行 LLM 构建 AI 应用的 Foundry Local 实操教程**

由微软 Foundry 团队提供的分部分动手教程（Workshop），共 13 个部分，指导学习者在本地硬件上通过 Foundry Local 运行语言模型，并以 Python、JavaScript、C# 三种语言栈实现流式聊天、RAG 管线、单/多 Agent 工作流、评测框架、Whisper 语音转录、自定义 ONNX 模型编译与工具调用等实验。前提条件包括按所选语言轨道安装 Foundry Local CLI、Python/.NET/Node.js 运行时与 Git；模型下载需联网，推理在本地执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 部分实验，覆盖 RAG、Agent、多 Agent、评测、工具调用与语音转录
- 每个实验提供 Python、JavaScript、C# 三语言代码样本
- 包含生产风格结顶应用 Zava Creative Writer（FastAPI/Node.js/.NET 实现）及浏览器 UI
- 支持将 Hugging Face 模型编译为 ONNX 并按硬件（CPU/NVIDIA GPU/DirectML/WebGPU）量化

## 适用场景

- 按教程在本地设备上搭建无需云端的 LLM 应用
- 学习用 Foundry Local SDK 管理、加载与调用本地模型
- 为多 Agent 工作流建立 golden dataset 与 LLM-as-judge 评测套件
- 将 Hugging Face 模型编译为量化 ONNX 后在本地运行

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: # Foundry Local Workshop - Build AI Apps On-Device
> L5: A hands-on workshop for running language models on your own machine and building intelligent applications with Found

## 星数曲线

```mermaid
xychart-beta
    title "microsoft-foundry/Foundry-Local-Lab 星数(近 9 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-13", "2026-12-20"]
    y-axis "stars" 126 --> 138
    line [127, 128, 129, 130, 131, 133, 134, 137, 137]
```

2026-11-13 127 → 2026-12-20 137（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e51a6e34e21d` · [字段定义](../../DATASET.md)*
