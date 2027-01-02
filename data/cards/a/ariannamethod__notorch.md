# ariannamethod/notorch

⭐ 32 · C · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ariannamethod/notorch) · [官网](https://ariannamethod.com) · 组织维护

**纯 C 语言实现的神经网络框架：训练并运行 GGUF 模型**

以纯 C 编写的神经网络框架，覆盖张量、autograd、优化器与训练流程，核心由 notorch.h/notorch.c 两个文件构成。提供 harness 一体化二进制：读取 GGUF 模型进行文本生成、多模态输入（图像/音频/视频帧）与输出（文本/语音）、嵌入向量编码；内置 llama/mistral/qwen/gemma/mamba 等十余个架构族的解码器，架构不匹配时按名称拒绝。另含 DoE 动态 LoRA 专家机制（选举、Oja 更新、孢子存档）。构建走 make，BLAS 可选；无 Python、无 pip、无 CUDA toolkit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C 双文件实现张量/autograd/优化器，几秒完成编译
- 自研解码器直接读取 GGUF，覆盖 llama/qwen/gemma/mamba 等架构族
- 多模态 harness：图像描述、ASR 转录、TTS 语音输出
- DoE 动态专家：每 token 选举 LoRA 专家并以孢子文件保存状态

## 适用场景

- 在无 Python 环境的机器上运行 GGUF 大语言模型
- 在 C/C++ 应用中嵌入神经网络推理
- 阅读完整源码理解神经网络底层机制
- 在本地非云机器上训练小型模型

## 场景标签

`推理引擎` `语音合成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L28: **NOTORCH** is a complete neural network framework written in pure C — it **runs** models and it **trains** them.
> L84: ./notorch model.gguf "The capital of France is" 64 0.8
> L118: The harness also ships as `libnotorch_harness`, with CPU and CUDA family APIs.

## 星数曲线

```mermaid
xychart-beta
    title "ariannamethod/notorch 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-04 30 → 2027-01-02 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b3617c595a6c` · [字段定义](../../DATASET.md)*
