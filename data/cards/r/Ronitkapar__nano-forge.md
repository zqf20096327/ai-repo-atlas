# Ronitkapar/nano-forge

⭐ 5 · Python · 推送 2026-12-16 · [GitHub](https://github.com/Ronitkapar/nano-forge) · 个人维护

**从零实现的 88M PyTorch LLM 项目：训练、消融与代码生成**

一个从零复现的 PyTorch 项目：实现 88.1M 参数的 decoder-only Transformer（RoPE、GQA、SwiGLU、RMSNorm、显式 KV-cache）与 16,384 词表的 Byte-Level BPE 分词器，在 1.80B tokens 的 Python 代码与教育文本上预训练，经两轮 300M-token 对照消融，再对 AST 校验的 Python 指令数据做 SFT，用于 Python 代码生成。训练与评测记录于 Colab A100（36.22 CU），提供 CPU 冒烟测试、Web Playground 推理服务（uvicorn 或 Docker），并附训练/消融/KV-cache 的量化基准与文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现 88.1M 参数 Transformer 与 16,384 词表 BPE 分词器
- 1.80B tokens 预训练 + AST 校验数据 SFT，含 pass@1/pass@5 基准
- 两轮 300M-token 对照消融（RoPE vs 学习位置编码、GQA vs MHA）
- Web Playground 提供 SSE 流式推理与 token 吞吐/TTFT 遥测

## 适用场景

- 本地 CPU 跑冒烟测试复现训练流程
- 部署一个可在浏览器里流式生成 Python 代码的推理服务
- 研究消融设置下 RoPE/GQA 等组件的训练表现

## 场景标签

`代码生成` `模型训练` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: A from-scratch, reproducible PyTorch implementation of an **88.1M-parameter decoder-only Transformer** (`RoPE`, `GQA
> L7: Live SSE streaming inference on CPU (`bfloat16`, lean `169 MB` checkpoint) showing preset execution, real-time token

## 星数曲线

```mermaid
xychart-beta
    title "Ronitkapar/nano-forge 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-23 5 → 2026-12-24 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f1364182266e` · [字段定义](../../DATASET.md)*
