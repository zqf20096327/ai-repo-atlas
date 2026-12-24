# erogol/BlaGPT

⭐ 125 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/erogol/BlaGPT) · 个人维护

**小预算下测试语言模型架构、层与训练技巧的实验场**

以增量基准方式组织语言模型训练实验：每个新技巧叠加在当前最优配置上，仅当验证损失下降才保留，README 记录了完整进展表（最优 val loss 3.1010）、备选架构、字节级模型与优化器对比。提供 train.py（预分词数据快速实验）与 train_flex.py（支持 HuggingFace 流式数据集与自定义 tokenizer）两个脚本、学习率查找器及模型注册接口。训练默认用 8 GPU torchrun，初始代码基于 NanoGPT 与 Modded NanoGPT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每项改动按 val loss 是否下降决定去留的基准流程
- 记录各技巧的 val loss、显存峰值与 ms/step 指标
- train_flex.py 支持 HF 流式数据集与 tiktoken/HF 双 tokenizer
- 通过 @register_model 装饰器注册新模型

## 适用场景

- 在有限算力下对比注意力机制、位置编码等组件效果
- 测试不同优化器对小规模 GPT 训练的影响
- 添加自定义模型架构并跑统一基准
- 用 HuggingFace 流式数据训练实验模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: A playground to test language model architectures, layers and training tricks on a small budget.
> L128: - Add a function `register_<name>` with the `@register_model` decorator in `bla_gpt/model_registers.py`.

## 星数曲线

```mermaid
xychart-beta
    title "erogol/BlaGPT 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-23", "2026-12-24"]
    y-axis "stars" 117 --> 126
    line [118, 119, 120, 122, 123, 124, 125, 125]
```

2026-11-25 118 → 2026-12-24 125（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `18ecae674a86` · [字段定义](../../DATASET.md)*
