# john-rocky/CoreML-LLM

⭐ 213 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/john-rocky/CoreML-LLM) · [官网](https://john-rocky.github.io/) · 个人维护

**在 Apple 设备 ANE 上运行 LLM 的 Swift 包**

面向 iOS/macOS 开发者的 Swift Package，通过 Core ML 将 Gemma、Qwen3.5、Qwen3-VL、LFM2.5 等模型运行在 Apple Neural Engine 上，提供文本生成、流式输出、多轮对话、图像/视频/音频输入、函数调用（FunctionGemma）与句向量（EmbeddingGemma）API。模型按注册 id 或 HuggingFace 路径在首次调用时下载。推理需 iOS 18+/macOS 15+；自定义模型转换需 Python 3.10–3.12 与 coremltools 8+。代码 MIT 许可，模型权重沿用原许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Swift Package 一行代码加载并生成，支持注册模型 id 或 HuggingFace 路径
- ANE 优先的计算单元配置，GPU 留给应用其余部分
- 附 12 个模型的 iPhone 17 Pro 解码速度与模型体积对照表
- 提供自有模型转换流程与后台断点续传下载器 ModelDownloader

## 适用场景

- 在 iPhone 应用里离线运行文本/多模态对话模型
- 为输入法或听写类应用加载设备端语音识别与嵌入模型
- 构建需要函数调用与 RAG 检索的设备端 Agent

## 场景标签

`推理引擎` `多模态` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **On-device LLMs on the Apple Neural Engine.** Run Gemma 4, Qwen3.5, Qwen3-VL, FunctionGemma, EmbeddingGemma, and Li
> L23: .package(url: "https://github.com/john-rocky/CoreML-LLM", from: "1.9.0")

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/CoreML-LLM 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-28", "2026-12-30"]
    y-axis "stars" 208 --> 215
    line [210, 209, 210, 211, 212, 213, 214, 213, 213]
```

2026-12-01 210 → 2026-12-30 213（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a0bfef61653d` · [字段定义](../../DATASET.md)*
