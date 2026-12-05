# erogol/BlaGPT

⭐ 124 · Python · 推送 2026-11-30 · [GitHub](https://github.com/erogol/BlaGPT) · 个人维护

**小预算下基准测试 LM 架构、层与训练技巧的实验场**

以 PyTorch/torchrun 运行的语言模型训练实验框架：在小数据集（默认 FineWeb10B 预分片）上逐项测试注意力变体、位置编码、归一化、优化器与替代架构，仅当验证损失下降才保留该改动，并以表格记录每次实验的 val loss、显存峰值与步耗时。内置模型注册机制（model_registers.py）便于添加新架构，提供 train.py/train_flex.py 两个训练脚本、学习率查找器与 tiktoken/HuggingFace 分词器选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐项记录技术改动的 val loss/显存/耗时，✅保留 ❌弃用可追溯
- 提供 register_model 装饰器机制添加新模型
- 支持预分片数据与 HuggingFace 流式数据集两种训练路径
- 附优化器对比表（Adam/AdamW/Muon/Aurora 等）与字节级模型表

## 适用场景

- 在小预算下复现或验证新的注意力/位置编码技巧
- 对比不同优化器与替代架构的训练损失
- 以注册机制快速接入自研模型做基准测试

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: A playground to test language model architectures, layers and training tricks on a small budget.
> L125: ## Adding a New Model
> L137: BlaGPT provides two training scripts:

## 星数曲线

```mermaid
xychart-beta
    title "erogol/BlaGPT 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 116 --> 125
    line [118, 117, 118, 119, 120, 122, 123, 124, 124]
```

2026-11-02 118 → 2026-12-05 124（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a80680800a71` · [字段定义](../../DATASET.md)*
