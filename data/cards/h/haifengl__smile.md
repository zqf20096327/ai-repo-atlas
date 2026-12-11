# haifengl/smile

⭐ 6,444 · Java · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/haifengl/smile) · [官网](https://haifengl.github.io) · 组织维护

**JVM 机器学习与 AI 平台：本地训练、推理与 LLM 服务**

面向 JVM 的机器学习与 AI 平台，基于 Java 25，提供 Java/Kotlin/Scala API。覆盖分类、回归、聚类、流形学习、时间序列、NLP、深度学习等数百种算法，并内置 Qwen、DeepSeek、LLaMA 等模型的本地推理引擎。三大组成：嵌入应用的 Core Engine、基于 Quarkus 的统一推理服务器 SMILE Serve（Classic ML/ONNX/LLM Chat 三类接口，OpenAI 兼容）、含 9 个 AI agent 与多语言笔记本的 Agent Studio。默认自托管，可选 OpenBLAS/LAPACK、ONNX Runtime、LibTorch/CUDA 原生加速；商业许可由 HALO.AI 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数百种经典 ML 算法与深度学习、NLP、时间序列覆盖
- Qwen/DeepSeek/GLM/LLaMA 等模型的本地 LLM 推理（KV cache、投机解码、量化）
- SMILE Serve 提供 OpenAI 兼容聊天接口与 ONNX 运行时
- TreeSHAP 与 KernelSHAP 的进程内可解释性计算

## 适用场景

- 在 JVM 微服务或边缘设备上直接嵌入模型训练与推理
- 自托管 LLM 聊天服务与模型热更新
- 对高风险决策做 SHAP 特征归因解释

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: high-performance machine learning and AI platform for the JVM. Built on **Java 25**
> L11: application, and serving classical ML, ONNX graphs, and LLMs on your own machines.
> L48: |**LLM Chat**|`/v1/chat`|OpenAI-compatible chat completions, tool calling, and SSE streaming|

## 星数曲线

```mermaid
xychart-beta
    title "haifengl/smile 星数(近 14 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 6429 --> 6445
    line [6430, 6434, 6436, 6438, 6439, 6438, 6437, 6439, 6440, 6439, 6441, 6442, 6444, 6444]
```

2026-11-12 6,430 → 2026-12-11 6,444（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9ac198ba844a` · [字段定义](../../DATASET.md)*
