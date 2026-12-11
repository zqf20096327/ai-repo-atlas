# leehack/llamadart

⭐ 95 · Dart · MIT · 推送 2026-12-10 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**给 Flutter/Dart 开发者的端侧 LLM 推理库**

llamadart 是一个 Dart/Flutter 包，将 GGUF 模型路由到 llama.cpp、.litertlm 包路由到 LiteRT-LM，统一为一个 API，覆盖 Android/iOS/macOS/Linux/Windows/Web。功能包括流式聊天、JSON 结构化输出、工具调用、多模态输入、嵌入与重排序、语音识别与合成、图像生成及 LoRA 适配器加载。提示词留在设备上，无推理服务器与 API key，原生目标下载模型后无需网络；Web 支持为实验性，各平台能力取决于运行时组合。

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

- 一个 API 路由两种运行时：GGUF→llama.cpp、.litertlm→LiteRT-LM
- 支持流式聊天、结构化 JSON、工具调用、多模态、嵌入/RAG、语音与图像生成
- 构建钩子自动下载预编译原生运行时，无需 C++ 工具链
- 能力查询 API：不支持的组合抛出 LlamaUnsupportedException

## 适用场景

- 在 Flutter 移动/桌面应用中离线运行本地大模型
- 为应用添加多轮对话、语音输入输出等端侧 AI 功能
- 构建端侧 RAG 检索与嵌入服务
- 通过 WebGPU 在浏览器中运行 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 
> L30: |LoRA adapters|Load and switch adapters at runtime on llama.cpp|LoRA adapters|

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 90 --> 96
    line [91, 92, 93, 94, 95, 95]
```

2026-11-12 91 → 2026-12-11 95（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a1d58dd7c098` · [字段定义](../../DATASET.md)*
