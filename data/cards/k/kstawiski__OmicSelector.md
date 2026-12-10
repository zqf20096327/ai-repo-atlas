# kstawiski/OmicSelector

⭐ 36 · R · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/kstawiski/OmicSelector) · [官网](https://kstawiski.github.io/OmicSelector/) · 组织维护

**面向生物标志物研究者的特征选择与单样本分类 R 包**

面向生物标志物研究者的 R 包：在训练数据上拟合分类器、固定截断值，并支持一次对一个样本进行评分与拒绝判定。基于 mlr3 生态，特征选择严格在交叉验证折内进行，提供嵌套 CV、Nogueira 特征稳定性指数与多目标选择；2.6.0 起提供样本内、无参考的组分打分方法、qPCR 非检出处理与外部验证划分辅助。核心安装经 GitHub remotes，另有提供 RStudio 与 Web 界面的 Docker 镜像，Python 后端方法经 reticulate 虚拟环境安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 特征选择严格限定在交叉验证折内，嵌套 CV 分离评估与选择循环
- 单样本评分层含 5 种组分打分方法与冻结参考去噪附加项
- 多方法注册机制：lasso-std、ws-rclr-trimmed、ai-tabpfn 等，附 CPU 耗时测量表
- 提供 CPU 数值可复现的环境变量设置方案与 Docker 镜像

## 适用场景

- 从 miRNA-seq/RNA-seq 等高通量组学数据筛选生物标志物
- 将训练好的分类器冻结后对新样本逐个打分诊断
- 多组学数据整合下的嵌套交叉验证基准测试

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: OmicSelector 2 is an R package for biomarker researchers. It fits a classifier
> L135: OmicSelector is an R package for biomarker discovery that enforces methodologically sound machine learning practic

## 星数曲线

```mermaid
xychart-beta
    title "kstawiski/OmicSelector 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-11 36 → 2026-12-10 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `91b7f8a7f4b6` · [字段定义](../../DATASET.md)*
