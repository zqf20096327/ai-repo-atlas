# john-rocky/CoreML-LLM

⭐ 213 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/john-rocky/CoreML-LLM) · [官网](https://john-rocky.github.io/) · 个人维护

**Swift 包：在 iPhone/Mac 上经 CoreML 于 ANE 运行 LLM**

以 Swift Package 形式提供的端侧推理库，调用 CoreML 将 Gemma 4、Qwen3.5、Qwen3-VL、LFM2.5 及 FunctionGemma/EmbeddingGemma 等模型运行在 Apple Neural Engine 上，支持流式生成、多轮对话、图像/视频/音频输入、函数调用与句向量。首次调用时从 HuggingFace 下载模型并缓存于设备，内置支持后台暂停/续传的 ModelDownloader；附带 App Store 示例应用、Xcode 示例工程与自建模型转换脚本。推理需 iOS 18+/macOS 15+。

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

- ANE-first 推理路径，默认 compute units 为 .cpuAndNeuralEngine
- repo id 或 HuggingFace 路径一行加载，首调下载、后续复用设备端 bundle
- 持续解码基准：ANE 相对 GPU 运行时热节流保留率更高、功耗更低
- ModelDownloader 支持后台下载与暂停/续传

## 适用场景

- 在 iOS 应用内离线运行文本/多模态 LLM，不依赖服务器
- 用 GPU 空闲出来做图形渲染，同时让 LLM 跑在 ANE 上
- 用 FunctionGemma + EmbeddingGemma 给应用加函数调用与 RAG
- 把自有模型转换为 CoreML 并部署到 iPhone

## 场景标签

 · 领域:移动端 AI 推理运行时

## 证据(README 行号)

> L5: Where MLX Swift is the right call when you want maximum GPU throughput, CoreML-LLM is what you use when the LLM shou
> L29: let llm = try await CoreMLLLM.load(repo: "lfm2.5-350m")
> L163: - **Inference**: iOS 18+ / macOS 15+

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/CoreML-LLM 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-28", "2026-12-31"]
    y-axis "stars" 208 --> 215
    line [209, 210, 211, 212, 213, 214, 213, 213]
```

2026-12-02 209 → 2026-12-31 213（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `062deaef627c` · [字段定义](../../DATASET.md)*
