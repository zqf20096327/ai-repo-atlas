# tradertanmay/circuit-grafting

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/tradertanmay/circuit-grafting) · [官网](https://tradertanmay.github.io/circuit-grafting/) · 个人维护

**将精确算术电路零梯度编译进预训练 LLM 权重的研究复现套件**

论文《A CPU Inside an LLM》的官方代码库：提供 5 阶段声明式编译器与 SparseSidecar 运行时，将稀疏电路（≤0.057% 激活权重）附加到未修改的预训练权重上，使 IBM Granite 4.2 3B 或 Qwen 3.5 4B 在标准前向传播中对作用域内的算术表达式计算精确答案，并保持域外读出增量为 0。无需训练数据与梯度更新。提供 CPU 15 秒验证、真实权重 demo、Python API、Gradio playground、Colab notebook 与 pytest 测试套件。限制：乘法包络 deg(A)+deg(B)≤5，超范围表达式由 MUL_OVF 守卫回退到基础模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零梯度电路编译原语：Mellin-GLU、cross-token 路由、SparseSidecar
- SHA-256 校验的冻结 .safetensors 补丁（Granite 与 Qwen）
- CPU 可验证（无 GPU，约 15 秒），支持 cuda/mps 设备
- 仓库含布尔电路、多数投票器与 8 层除法等编译示例

## 适用场景

- 在预训练 LLM 权重中植入精确多位算术能力而不微调原权重
- 复现论文的 ALU 准确率与 VRAM 基准
- 研究前向传播中的确定规则与守卫机制

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: **Circuit-Grafting compiles exact algorithms directly into pretrained LLM weights without training data, gradient u
> L17: We append a sparse circuit (`≤ 0.057%` extra active weights) alongside unmodified pretrained weights (`W_NL ⊕ W_cir
> L99: |**Colab / Jupyter Notebook**|Notebook with `4.60 GiB` `INT4 + FP32 Sidecar` mode (fits on a free T4 GPU)|`notebook

## 星数曲线

```mermaid
xychart-beta
    title "tradertanmay/circuit-grafting 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-23 3 → 2026-12-30 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ee7475df8063` · [字段定义](../../DATASET.md)*
