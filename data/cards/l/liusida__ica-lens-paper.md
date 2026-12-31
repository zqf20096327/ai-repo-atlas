# liusida/ica-lens-paper

⭐ 62 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/liusida/ica-lens-paper) · [官网](https://liusida.github.io/ica-lens-paper/) · 个人维护 · 中文 README

**面向研究者的 ICA 语言模型激活可解释性分析工具**

用独立成分分析（ICA）在语言模型残差流中寻找可解释方向：可查看哪些 token 激活某方向、沿该方向引导生成，也可在自己的数据上拟合 lens，而无需训练稀疏自编码器。以 PyPI 包发布，提供 Python API 与 fit/profile/publish CLI，支持拟合结果发布至 Hugging Face，并在 Neuronpedia 提供浏览器端浏览与在线推理。适配文本与对话模型，输出 HTML 交互视图。论文被 ICLR 2027 接收，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FastICA（PyTorch 实现）拟合残差流激活，无需 SciPy/scikit-learn
- 支持 steer/clamp 引导干预与对话模板分析
- fit/profile/publish CLI，lens 可发布至 Hugging Face
- Neuronpedia 提供 6 个模型的浏览器端浏览与部分在线推理

## 适用场景

- 分析指定 token（如 bank）在不同语境下激活的可解释方向
- 对比基线与引导后的模型生成结果
- 在自己选的模型与数据集上拟合并共享 lens

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L21: **ICA Lens** uses independent component analysis (ICA) to find interpretable
> L75: pip install icalens
> L143: ICA Lens runs FastICA in PyTorch. It can capture one layer at a time and fit

## 星数曲线

```mermaid
xychart-beta
    title "liusida/ica-lens-paper 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-31"]
    y-axis "stars" 60 --> 63
    line [61, 62, 62]
```

2026-12-02 61 → 2026-12-31 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f5aa4e3ba4ce` · [字段定义](../../DATASET.md)*
