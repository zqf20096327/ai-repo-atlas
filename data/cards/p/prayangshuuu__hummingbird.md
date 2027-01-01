# prayangshuuu/hummingbird

⭐ 72 · C · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/prayangshuuu/hummingbird) · 个人维护

**零依赖 C17 推理运行时：消费级硬件上跑大 MoE 模型**

用 C17 编写的零第三方依赖推理运行时，针对稠密与 MoE 大模型在消费级硬件上的运行。核心机制是把 SSD、RAM、VRAM 统一为单一内存层级：每 token 必需的权重常驻内存，专家权重按需从磁盘流式读取并缓存。通过适配器接口支持不同模型架构，提供 hb CLI 用于推理与服务，并暴露稳定 C ABI 供嵌入其他应用。构建需 C17 编译器与 CMake 3.20+；CUDA/Metal 后端处于计划阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- SSD/RAM/VRAM 统一内存层级，专家权重按需流式读取
- 零第三方运行时依赖（无 BLAS、无 Python），纯 C17 + CMake
- 稳定 C ABI 库，可直接嵌入其他应用
- 含 GPT-OSS 适配器与 Safetensors 解析器

## 适用场景

- 在普通笔记本/台式机上运行超出内存容量的开源 MoE 模型
- 将 LLM 推理引擎嵌入自己的 C/C++ 应用
- 在无 GPU 的机器上做 CPU 文本生成与服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8:  A zero-dependency C17 runtime for running massive open-source LLMs,
> L19: Hummingbird shifts the problem from fitting the model to **placing the model across the storage you already have**.
> L49: Once the frontends are built, you can use the `hb` CLI for inference and serving (CPU inference is now fully functi

## 星数曲线

```mermaid
xychart-beta
    title "prayangshuuu/hummingbird 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 72, 71, 72, 73, 72, 72]
```

2026-12-03 69 → 2027-01-01 72（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b8f5710aeab2` · [字段定义](../../DATASET.md)*
