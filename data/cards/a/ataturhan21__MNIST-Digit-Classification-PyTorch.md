# ataturhan21/MNIST-Digit-Classification-PyTorch

⭐ 23 · Jupyter Notebook · 推送 2026-12-22 · [GitHub](https://github.com/ataturhan21/MNIST-Digit-Classification-PyTorch) · [官网](https://ataturhan21.github.io/MNIST-Digit-Classification-PyTorch/) · 个人维护

**Kaggle 手写数字识别教程 notebook：训练全连接 PyTorch 分类器**

面向 Kaggle Digit Recognizer 比赛的 Jupyter notebook：读取带标签与无标签的像素 CSV，训练 784→128→64→10 的全连接 PyTorch 网络（ReLU、交叉熵、Adam），导出 submission.csv 提交文件。提供 start.sh 一键运行（仅需 uv，使用 scikit-learn 自带 1,797 张小图，无需 Kaggle 账号），也可在 Kaggle 或本地 venv 中运行。当前代码仅在 CPU 上运行；仓库未附带开源许可，代码不可复制修改再分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键脚本 start.sh，仅需 uv 即可运行 notebook 全部单元格
- 训练流程固定种子（NumPy 与 PyTorch）并使用固定验证集划分
- 带 NumPy 单元测试验证指标计算，GitHub Actions 在 Ubuntu/Windows 上运行
- 当前代码仅在 CPU 上运行，不使用 GPU

## 适用场景

- 作为 PyTorch 图像分类入门教程学习
- 为 Kaggle Digit Recognizer 生成提交文件
- 在本地或 Kaggle 上复现完整的训练流程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: A notebook for Kaggle's Digit Recognizer competition. It reads labeled and unlabeled pixel CSV files, trains a fully
> L25: - Train a 784 → 128 → 64 → 10 network with ReLU activations, cross-entropy loss, and Adam at a learning rate of 0.0

## 星数曲线

```mermaid
xychart-beta
    title "ataturhan21/MNIST-Digit-Classification-PyTorch 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-29 23 → 2026-12-28 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e844fb6e2bc2` · [字段定义](../../DATASET.md)*
