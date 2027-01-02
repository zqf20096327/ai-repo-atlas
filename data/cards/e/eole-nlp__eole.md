# eole-nlp/eole

⭐ 201 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的语言建模工具包：训练、微调、评估与部署**

从 OpenNMT-py 衍生的开源语言建模工具包，支持在统一代码库中训练、微调、评估与部署 encoder、decoder 和 encoder-decoder 架构，覆盖文本生成、机器翻译、翻译质量评估、视觉与 OCR、语音识别等任务。提供 CLI 推理、FastAPI 服务（OpenAI 与 Anthropic 风格 API）、本地浏览器工作区（Chat/Translate/OCR/RAG）以及 Docker 镜像与 RunPod 部署路径。默认 pip 安装即可在 CPU 上完成训练、预测与转换，可选 extras 提供 CTranslate2 后端等特性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练/微调/评估/服务一体化，支持 LoRA、量化微调、张量并行与 BF16 训练
- FastAPI 服务提供 OpenAI 风格 Chat/Responses 与 Anthropic 风格 Messages API
- 本地浏览器工作区：聊天、翻译、OCR 文档抽取、RAG 问答与基准监控
- 原生 COMET/KIWI/XCOMET/MetricX 评估与 DPO/REINFORCE/GRPO 训练能力

## 适用场景

- 训练或微调自己的翻译、对话与 OCR 模型并转为可复用 checkpoint
- 用 CLI 或 API 服务部署 Hugging Face 上的 Qwen、Gemma、Llama 等模型
- 批量翻译文档并用 COMET 等指标评估翻译质量
- 在租用 GPU 上启动带聊天与 RAG 的工作区处理本地文档

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L6: from OpenNMT-py. Train, fine-tune, evaluate, and serve encoder, decoder, and
> L193: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-22", "2026-12-25", "2027-01-02"]
    y-axis "stars" 200 --> 203
    line [202, 201, 202, 201, 201]
```

2026-12-04 202 → 2027-01-02 201（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `df77f6937dd6` · [字段定义](../../DATASET.md)*
