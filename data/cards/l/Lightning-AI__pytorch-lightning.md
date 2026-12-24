# Lightning-AI/pytorch-lightning

⭐ 31,564 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Lightning-AI/pytorch-lightning) · [官网](https://lightning.ai/pytorch-lightning/?utm_source=ptl_readme&utm_medium=referral&utm_campaign=ptl_readme) · 组织维护

**面向深度学习开发者的 PyTorch 训练工程化框架**

PyTorch Lightning 将 PyTorch 训练中重复的工程代码（反向传播、混合精度、多 GPU、分布式训练）组织并自动化，用户保留模型逻辑控制。包含两个核心包：PyTorch Lightning（Trainer 抽象）与 Lightning Fabric（对训练循环和扩展策略的专家级控制）。支持 CPU/GPU/TPU、多机多卡切换、DDP/FSDP/DeepSpeed 策略、检查点、早停，并可导出 TorchScript/ONNX。以 pip/conda 安装的 Python 库形式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 5.9 天,年发版 6,431 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:pypi 包 `lightning` 月下载 3,753,872

## 能力要点

- 从 CPU 切换到 1000+ GPU/TPU/多节点训练无需修改核心代码
- 支持 DDP、FSDP、DeepSpeed 分布式策略与 16-bit 混合精度
- 提供检查点、早停、实验管理等 40+ 高级特性
- 支持导出 TorchScript (JIT) 与 ONNX 用于生产部署

## 适用场景

- 将已有的纯 PyTorch 代码迁移为结构化组织形式
- 在多 GPU/多节点上扩展训练大规模模型或 LLM 微调
- 对训练循环需要更细粒度控制时使用 Fabric 编写自定义 Trainer
- 学术与工业项目中复现和共享训练流程

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: **The deep learning framework to pretrain and finetune AI models.**
> L33: Training models in plain PyTorch requires writing and maintaining a lot of repetitive engineering code. Handling ba

## 星数曲线

```mermaid
xychart-beta
    title "Lightning-AI/pytorch-lightning 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31453 --> 31574
    line [31463, 31465, 31467, 31469, 31473, 31480, 31483, 31488, 31492, 31496, 31498, 31505, 31502, 31506, 31511, 31515, 31516, 31522, 31525, 31528, 31533, 31538, 31561, 31564]
```

2026-11-25 31,463 → 2026-12-24 31,564（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `76731351c6ea` · [字段定义](../../DATASET.md)*
