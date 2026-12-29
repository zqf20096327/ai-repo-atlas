# botAGI/AGmind-ML

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/botAGI/AGmind-ML) · [官网](https://agmind.dev/models/) · 组织维护

**为自托管 RAG 提供俄语等本地微调小模型**

AGmind 自托管 RAG 技术栈的配套模型仓库，提供文档切分器、查询扩展模型与俄语检索嵌入器，支持俄语、亚美尼亚语、格鲁吉亚语、哈萨克语、乌兹别克语。训练方法为教师蒸馏（无人工标注，带验证门控与去重），在单张消费级 GPU 上以 LoRA 微调，量化为 GGUF 后经 llama.cpp 在 AMD Vulkan 上推理，不依赖 CUDA。许可证允许商用，完全本地运行。各子目录含复现所需脚本与测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 教师蒸馏生成训练数据，无需人工标注，含验证门控与去重
- 模型量化为 GGUF，经 llama.cpp 在 AMD Vulkan 部署，无 CUDA
- 文档切分器保留表格与代码完整并支持无损重建
- strizh-any-language 提供为任意语言训练检索模型的脚本

## 适用场景

- 为俄语 RAG 流水线准备文档切分与检索嵌入模型
- 在 AMD 硬件上本地部署小型检索模型
- 为新语言（如亚美尼亚语、哈萨克语）快速生成检索模型

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Small models for search and RAG in Russian, Armenian, Georgian, Kazakh and Uzbek, trained on our own hardware.**
> L5: Teacher distillation, quantization to GGUF, inference on **AMD (Vulkan, no CUDA)** via
> L8: Shipped so far: a document splitter, query expansion, a Russian retrieval embedder, and

## 星数曲线

```mermaid
xychart-beta
    title "botAGI/AGmind-ML 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-30 25 → 2026-12-29 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `89df2ff5bdf7` · [字段定义](../../DATASET.md)*
