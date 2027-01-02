# SergiioB/kroq

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/SergiioB/kroq) · 个人维护

**面向开发者的亚4-bit LLM 权重量化格式与参考实现**

KroQ 是一个独立的开放规范权重压缩格式与参考实现，将大语言模型权重以 1/8 bpw 粒度量化到 1.5–6.0 bpw。机制包括双侧 Kronecker-Fisher 校准、Hadamard 旋转、分数速率圆形 trellis 编码、KRZ1 Zipf-MCKP 词表压缩与 +0 B Forward-KL healing。提供 Python 编解码器与 CLI（kroq-quant/inspect/verify）、C11 参考编解码器、Intel Xe2 与 CUDA 内核，核心不变量由 334 条 Lean 4 定理与 SHA-256 黄金向量验证。CPU 无 GPU 即可运行量化流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1/8 bpw 分数比特率的 trellis 量化格式（1.5–6.0 bpw，57 个标准档位）
- 334 条机器校验的 Lean 4 定理 + C11 黄金向量验证核心不变量
- 提供 Intel Arc Xe2 OpenCL 内核与 NVIDIA CUDA SM75–SM120 内核
- Python 编解码器与 kroq-quant/kroq-inspect/kroq-verify CLI

## 适用场景

- 把大语言模型权重压缩到 2–4 bpw 以降低磁盘与显存占用
- 为 Intel Arc Xe2 或 NVIDIA GPU 生成可部署的量化内核格式
- 以 Lean 4 形式化证明复核量化算术与位打包不变量
- 按统一评估协议对比不同量化格式的 KL 与下游任务表现

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: KroQ is a standalone, open-specification weight quantization format and reference implementation for Large Language 
> L22: ## 5-Minute Quick Start (CPU-Only, Zero GPU Required)
> L42: |`python/kroq/`|Pip-installable pure-Python/NumPy codec, quantizer, MCKP allocator, Forward-KL healer, and CLIs (`k

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/kroq 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-31 5 → 2027-01-02 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `372f43968a32` · [字段定义](../../DATASET.md)*
