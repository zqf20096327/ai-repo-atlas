# leehack/llamadart

⭐ 94 · Dart · MIT · 推送 2026-12-05 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**面向 Dart/Flutter 开发者的端侧 LLM 推理库**

llamadart 是一个 Dart 包，通过统一的 Dart API 在 Android、iOS、macOS、Linux、Windows 与 Web 上运行 GGUF 模型（llama.cpp 运行时）与 .litertlm 包（LiteRT-LM 运行时），支持流式生成、结构化 JSON 输出、工具调用、嵌入、重排序、多模态输入、语音转文本/文本转语音与文本生成图像（Preview）。消费者无需本地 C++ 工具链，构建钩子会在首次构建时解析原生运行时归档；Web 支持为实验性。通过 pub.dev 以包形式分发，附带 Genkit 集成包与 agent skills 安装命令。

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

- 统一 Dart API 背后路由 llama.cpp 与 LiteRT-LM 两种运行时，按模型文件类型自动选择
- 支持流式生成、JSON Schema 输出、工具调用、嵌入、重排序与多模态输入
- 原生平台支持语音转文本（含 PCM 实时流）、文本转语音与文本生成图像（Preview）
- Web 端经 WebGPU 桥运行，支持单线程回退与 COOP/COEP 共享内存配置

## 适用场景

- 在 Flutter 移动/桌面应用中离线运行本地 GGUF 模型
- 在浏览器中通过 WebGPU 桥加载并推理 GGUF 模型
- 在端侧构建带工具调用与结构化输出的聊天助手
- 在 Android NPU/DSP 上部署 LiteRT-LM 或 Hexagon 加速推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: `llamadart` is a Dart package for on-device inference. It runs GGUF models
> L9: macOS, Linux, Windows and the web, behind one Dart API. Web support is
> L54: Choose direct llamadart, Genkit, or Flutter Edge AI

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-27", "2026-12-05", "2026-12-06"]
    y-axis "stars" 77 --> 95
    line [78, 88, 91, 92, 93, 94, 94]
```

2026-11-06 78 → 2026-12-06 94（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dd62d0bf81e0` · [字段定义](../../DATASET.md)*
