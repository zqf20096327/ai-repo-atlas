# avikeid2007/KaiROS-AI

⭐ 31 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/avikeid2007/KaiROS-AI) · [官网](https://avikeid2007.github.io/KaiROS-AI/) · 个人维护

**Windows/Android 本地运行 LLM 的离线聊天助手**

面向 Windows 与 Android 的本地 LLM 助手：内置 40+ 预配置模型目录（Qwen/Gemma/LLaVA 等），支持从仓库内下载 GGUF 模型后离线推理、图片多模态对话、本地文档 RAG（PDF/DOCX/TXT/CSV），并可将文档组合为独立端口的 RAG 服务端点。桌面端提供 OpenAI 兼容本地 REST API、CUDA 12 GPU 层卸载与按内存动态调整上下文；移动端针对 ARM64 优化并支持断点续传下载。分发为 MSIX/APK 安装包，也可用 .NET 9/10 SDK 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 模型目录与自定义 GGUF 模型导入
- 本地 RAG 与 RAG-as-a-Service（每服务独立端口与系统提示词）
- OpenAI 兼容本地 REST API，附多语言调用示例
- CUDA 12 GPU 层卸载与加载前内存预检

## 适用场景

- 无网络环境下在手机或电脑上离线运行 LLM 对话
- 与本地 PDF/DOCX 文档进行检索增强问答
- 为本地应用暴露 OpenAI 兼容的 /chat 接口
- 把文档组合成专用 RAG 端点供任意语言调用

## 场景标签

`RAG` `推理引擎` `聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5:  A powerful local AI assistant for Windows & Android
> L45: |**Local LLM Inference**|✅|✅|
> L129: - 🤖 **Run LLMs Locally** — No internet required after model download

## 星数曲线

```mermaid
xychart-beta
    title "avikeid2007/KaiROS-AI 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-24"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 31]
```

2026-11-25 27 → 2026-12-24 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9f93d1ae9573` · [字段定义](../../DATASET.md)*
