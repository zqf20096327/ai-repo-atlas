# timeseriesAI/tsai

⭐ 6,165 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/timeseriesAI/tsai) · [官网](https://timeseriesai.github.io/tsai/) · 组织维护

**基于 PyTorch/fastai 的时间序列深度学习库**

构建在 PyTorch 与 fastai 之上的开源深度学习包，面向时间序列任务的分类、回归、预测、插补等场景。内置 LSTM、InceptionTime、Rocket、PatchTST、TSiT 等数十种模型，附带 240 余个可下载数据集与教程笔记本；训练后可通过 load_learner 加载模型文件执行推理。要求 Python 3.10+，通过 PyPI 分发，可选依赖（sktime、tsfresh 等）按需安装。由 timeseriesAI 团队维护，并提供企业支持联系方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 InceptionTime、Rocket、MiniRocket、PatchTST、TSiT 等数十种时间序列模型
- 提供 128 个单变量分类、62 个预测等共 200+ 数据集的下载接口
- sklearn 式 pipeline 变换与 walk-forward 交叉验证
- 训练/推理代码示例覆盖分类、回归与单步/多步预测

## 适用场景

- 对时间序列数据做分类或回归建模
- 做单步或多步时间序列预测
- 复现论文中的时间序列基线模型实验

## 场景标签

 · 领域:机器学习/时间序列

## 证据(README 行号)

> L13: `tsai` is an open-source deep learning package built on top of Pytorch &
> L14: fastai focused on state-of-the-art techniques for time series tasks like
> L15: classification, regression, forecasting, imputation…

## 星数曲线

```mermaid
xychart-beta
    title "timeseriesAI/tsai 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 6149 --> 6166
    line [6150, 6151, 6152, 6153, 6154, 6155, 6159, 6160, 6161, 6162, 6163, 6165, 6165]
```

2026-11-21 6,150 → 2026-12-20 6,165（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a189f5d9c9b7` · [字段定义](../../DATASET.md)*
