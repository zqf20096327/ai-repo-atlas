# ariannamethod/notorch

⭐ 30 · C · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/ariannamethod/notorch) · [官网](https://ariannamethod.com) · 个人维护

**纯 C 实现的神经网络框架：训练与 GGUF 推理**

以纯 C 编写的神经网络框架，核心为 notorch.h/notorch.c 两个文件，不依赖 Python 运行时与 pip/conda。支持加载 GGUF 模型做文本生成、嵌入编码（EmbeddingGemma 2、Qwen3-Embedding）与多模态推理（LFM3-Omni 的图像/音频/语音输出），并内置训练路径与 'Democracy of Experts' 动态 LoRA 专家机制。构建经 make 使用 Accelerate/OpenBLAS，可选无 BLAS 编译；CPU、Metal 与 CUDA 路径并存。面向希望在 C/C++ 应用中嵌入推理、或以秒级编译理解底层的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C 实现，两个文件承载张量、autograd 与优化器
- 读取 GGUF，支持 llama/mistral3/qwen2/qwen3/gemma3/mamba 等家族自有解码器
- CPU、Metal、CUDA 三条计算路径，BLAS 可选
- LFM3-Omni 多模态：图像/视频帧/16kHz 音频输入与 24kHz 语音输出

## 适用场景

- 在 C/C++ 应用中嵌入神经网络推理而不引入 Python
- 在非云机器上训练模型
- 秒级编译直接研究框架源码
- 对 GGUF 模型做本地文本/语音/图像推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L28: **NOTORCH** is a complete neural network framework written in pure C — it **runs** models and it **trains** them.
> L33: just floats. just `cc -O2 -std=gnu11 -pthread notorch.c your_model.c -lm -o train`. done. you now have a neural net
> L88: `make harness` uses Accelerate on macOS or OpenBLAS on Linux. For a build

## 星数曲线

```mermaid
xychart-beta
    title "ariannamethod/notorch 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-22 29 → 2026-12-21 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `d78dd27fb2aa` · [字段定义](../../DATASET.md)*
