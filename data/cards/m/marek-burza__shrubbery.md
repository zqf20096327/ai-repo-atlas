# marek-burza/shrubbery

⭐ 15 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/marek-burza/shrubbery) · 个人维护

**面向 Numerai 对冲基金锦标赛的 ML 与 AI agent 实验仓库**

作者个人的实验性仓库，将机器学习与 AI agent 应用于 Numerai 锦标赛（基于匿名金融数据众包预测的 hedge fund）。提供 numerai-run 流水线：从加密笔记存储读取模型脚本、训练 scikit-learn 兼容回归器（LightGBM/XGBoost/ResNet/FNN 等）、生成预测并上传至 Numerai，支持 hosted/local/none 三种诊断模式；含 numerai-scores 成绩查询工具、加密 SQLite 的 agent 记忆存储 shrubbery-notes，模型通过 Docker 容器每周二至周六由 cron 自动运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- numerai-run 流水线：模型训练、推理、锦标赛提交与验证诊断
- shrubbey-notes：PyNaCl 加密 SQLite 的 agent 记忆存储
- numerai-scores 查询锦标赛成绩（CORR20v2/MMC/BMC 等指标）
- era-aware 特征处理与 GPU-first（cuML/XGBoost GPU/PyTorch）

## 适用场景

- 参与 Numerai 锦标赛的模型训练与自动提交
- 用 AI 编码代理在容器内管理 Numerai 模型生命周期
- 查询自己和公开模型的锦标赛成绩与分位数

## 场景标签

`金融量化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Shrubbery is a repo where I experiment with application of machine learning and AI agents to Numerai. Numerai is a h
> L56: **Entry point**: `main.py` - `numerai-run --model <timestamp>` takes the 14 digits (`YYYYmmddHHMMSS`) of a model's 

## 星数曲线

```mermaid
xychart-beta
    title "marek-burza/shrubbery 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8800a781cfa5` · [字段定义](../../DATASET.md)*
