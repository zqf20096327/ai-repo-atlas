# calico/baskerville

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/calico/baskerville) · 组织维护

**从 DNA 序列预测调控活性的 PyTorch 模型库**

Calico 维护的深度学习模型库，提供 Cerberus 及前代 Borzoi、Borzoi Prime 的预训练权重与 PyTorch 工具，从 DNA 序列预测调控活性（染色质可及性、基因表达等）。Cerberus 用双向状态空间（Hydra）块替换 transformer，读取 786 kb 序列，以 32 bp 分辨率预测 8,361 条人类与 3,102 条小鼠功能基因组轨道。支持训练、归因分析、SNP 评分，脚本可本地运行或提交到 GCP Batch/Slurm。旧的 TensorFlow 版本已迁移至独立仓库 baskerville-tf。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cerberus 模型读取 786 kb 序列，预测 8,361/3,102 条人/鼠轨道
- 提供三个模型家族的预训练权重（GCS 公共桶分发）
- 支持训练、梯度归因、ISM、SNP 分析全套流程
- 训练与评分脚本支持本地、GCP Batch、Slurm 后端

## 适用场景

- 从 DNA 序列预测染色质可及性与基因表达轨道
- 对基因组变异做 SNP 评分与功能影响分析
- 进行序列归因与体外突变扫描（ISM）实验
- 基于预训练权重做迁移学习与集成蒸馏

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L4: Borzoi and Borzoi Prime. These deep neural networks predict regulatory activity
> L5: (e.g. chromatin accessibility and gene expression) from DNA sequence.
> L8: blocks. It reads 786 kb of sequence and predicts 8,361 human and 3,102 mouse

## 星数曲线

```mermaid
xychart-beta
    title "calico/baskerville 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-28"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-29 17 → 2026-12-28 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7e53683fdfe4` · [字段定义](../../DATASET.md)*
