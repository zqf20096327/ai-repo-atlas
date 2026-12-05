# sbryngelson/ANEForge

⭐ 85 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/sbryngelson/ANEForge) · [官网](https://aneforge.com) · 个人维护

**让开发者在 Apple Neural Engine 上直接训练和运行神经网络的 Python 运行时**

绕过 CoreML，将张量图编译为单个 ANE 程序，经由私有 aned 调度栈直接在 Apple Neural Engine 上执行，支持前向、反向与 Adam 更新全程在引擎上训练。提供 58 个融合算子与 19 个原生桥接算子、int8/int4 权重流式压缩、KV-cache 常驻、ONNX 导入，可从 Hugging Face Hub 按仓库 ID 加载模型。限于 Apple Silicon Mac（macOS 14+），依赖私有框架符号，声明为研究项目且与 Apple 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 训练与推理均可直接在 Neural Engine 上运行，无需 CoreML 转换
- 支持从 Hugging Face Hub 按 repo id 加载并编译模型到 ANE
- 覆盖 LLM（含 GGUF、MoE、投机解码）与 Whisper 语音识别
- 提供 ONNX 导入与 LangChain Embeddings 接入示例

## 适用场景

- 在 Mac 上把 Llama/Qwen 类模型部署到 Neural Engine 解码
- 为 RAG 流水线在引擎上生成 embedding 与 rerank
- 在 ANE 上做 Whisper 语音转写
- 从零在引擎上训练 CNN/transformer 做实验

## 场景标签

`推理引擎` `模型量化` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L17: **Train and run neural networks directly on the Apple Neural Engine, from
> L29: a tensor graph into one ANE program and dispatches that program through the same
> L55: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "sbryngelson/ANEForge 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 63 --> 87
    line [68, 65, 69, 70, 71, 72, 73, 76, 77, 78, 79, 81, 83, 85, 85]
```

2026-11-02 68 → 2026-12-05 85（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d6889f4fd1f8` · [字段定义](../../DATASET.md)*
