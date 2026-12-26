# ifm-ai/xllm

⭐ 157 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ifm-ai/xllm) · [官网](https://ifm.ai/) · 组织维护

**面向超长上下文 LLM 预训练的分布式训练框架**

基于 PyTorch 的长上下文语言建模训练框架，将分布式训练、在线数据准备、评估与模型导出整合在单一仓库中。支持 dense、MoE、MoVA 架构，提供 FSDP1/FSDP2、数据/模型/上下文并行等分布式策略，内置并行分词、异步准备、buffered shuffle 与 bestfit packing 的在线数据管线，并支持检查点续训、困惑度与任务评估、Hugging Face 导出。是 MBZUAI IFM 的 K2 Horizon 六个开源模型背后的训练框架，需 PyTorch 2.11+ 与 CUDA 12.8+，原生扩展需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FSDP1/FSDP2 与数据/模型/上下文并行的分布式训练
- dense、MoE、MoVA 架构支持
- 在线数据管线：并行分词、异步准备、bestfit packing
- 自定义 CUDA 内核与 FlashAttention 后端，支持 vLLM 部署集成

## 适用场景

- 从文本数据预训练长上下文 Transformer 语言模型
- 使用 MoE/MoVA 架构进行多 GPU 分布式训练
- 训练后将检查点导出为 Hugging Face 格式并用 vLLM 部署

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L15: xLLM is a PyTorch-based framework for long-context language modeling, with
> L19: xLLM is the training framework behind K2 Horizon, the family of six open models from the Institute of Foundation Mo
> L30: |**Distributed training**|FSDP1/FSDP2, data parallelism, model parallelism, and context parallelism.|

## 星数曲线

```mermaid
xychart-beta
    title "ifm-ai/xllm 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 142 --> 158
    line [143, 144, 145, 146, 148, 151, 152, 153, 154, 156, 157, 157]
```

2026-11-27 143 → 2026-12-26 157（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c6ba2ea968c8` · [字段定义](../../DATASET.md)*
