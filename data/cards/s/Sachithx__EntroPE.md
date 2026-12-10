# Sachithx/EntroPE

⭐ 55 · Python · 推送 2026-11-19 · [GitHub](https://github.com/Sachithx/EntroPE) · [官网](https://arxiv.org/pdf/2509.26157) · 个人维护

**时间序列预测模型的官方论文复现实现（NeurIPS 2026）**

NeurIPS 2026 论文 EntroPE 的参考实现：用冻结的预训练因果 GPT 熵模型在高熵位置放置 patch 边界，再经 patch 编码器/全局 transformer/融合解码器骨干进行长期预测。仓库复现 ETTh1/ETTh2/ETTm1/ETTm2/Weather/ECL/Traffic/Solar 八个基准（输入长度 96，预测窗口 96-720），提供已训练 checkpoint 评估与从零训练两条路径；基准 CSV 与 checkpoint 托管在 HuggingFace Hub，熵模型 checkpoint 随仓库附带。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 熵引导的动态 patch 分割（冻结 GPT 熵模型）
- 八个长期预测基准的复现脚本与逐 horizon 配置
- 提供 checkpoint 的分钟级评估与从零训练两种路径
- 支持 CUDA 与 Apple Silicon（MPS）自动切换

## 适用场景

- 复现论文中八个基准的长期预测结果
- 在时间序列 Transformer 研究中替换 patch 分割策略做实验
- 在自己的数据集上训练熵引导 patch 分割模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: Reference implementation for the NeurIPS 2026 paper. EntroPE places patch
> L11: entropy model, then forecasts with a patch encoder / global transformer /

## 星数曲线

```mermaid
xychart-beta
    title "Sachithx/EntroPE 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-20", "2026-12-09", "2026-12-10"]
    y-axis "stars" 49 --> 56
    line [50, 51, 52, 53, 54, 55]
```

2026-11-11 50 → 2026-12-10 55（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `63c300c2031f` · [字段定义](../../DATASET.md)*
