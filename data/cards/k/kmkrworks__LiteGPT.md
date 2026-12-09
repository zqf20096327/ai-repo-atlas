# kmkrworks/LiteGPT

⭐ 34 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/kmkrworks/LiteGPT) · 个人维护

**从零训练的开源小型语言模型及完整训练管线**

201M 参数小型语言模型项目：包含自研架构（RoPE、QK-norm、SwiGLU、GQA）、自训 BPE tokenizer、数据准备、训练循环、评测与发布工具的完整管线。模型在单张租用 A100 上预训练 37 小时，设计测试在 RTX 4090 笔记本 GPU 上完成。提供 Base 与 Instruct 两个版本及 GGUF 格式，可经 Transformers、自带引擎（Python 3.12 + uv）、llama.cpp 与 LM Studio 运行，浏览器内聊天可在本地完全离线。所有实验记录与结果公开于 runs/ 与 docs/。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整自建训练管线：架构、tokenizer、数据、训练、评测、发布工具
- Q8_0 GGUF 文件 215 MB，可在 4 线程笔记本 CPU 上解码
- 自带推理引擎离线 Python API 与 CLI
- 全部运行记录（runs/）与 34 张图表随仓库公开

## 适用场景

- 在本地 CPU 或笔记本 GPU 上离线运行小型语言模型
- 研究小型模型从零到发布的完整训练流程
- 微调后做结构化输出任务（意图分类、JSON 生成）

## 场景标签

`模型训练` `模型评测` `推理引擎` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L5: LiteGPT V2 is a 201M-parameter model with its own architecture implementation, its own trained tokenizer and its own
> L9: |LiteGPT-V2-Base|The pretrained model, 4,096-token context|
> L39: - **Easy to use:** loads in Hugging Face Transformers with no remote code, and ships with an offline Python API and

## 星数曲线

```mermaid
xychart-beta
    title "kmkrworks/LiteGPT 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-10 34 → 2026-12-09 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7bb5a03d1c80` · [字段定义](../../DATASET.md)*
