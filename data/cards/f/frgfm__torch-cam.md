# frgfm/torch-cam

⭐ 2,309 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/frgfm/torch-cam) · [官网](https://docs.fgfm.dev/torch-cam/) · 个人维护

**为 PyTorch 模型生成类激活图的可解释性库**

基于 PyTorch hook 机制的可解释性工具库：对图像分类、检测、分割模型及视觉语言模型生成 13 种 CAM 类激活图，对文本分类器提供 TokenAblation 与 TokenIG 两种 token 贡献分析方法。CNN 自动解析目标层，ViT 提供 LeGrad 与 reshape 变换；内置平均下降、置信度增量的忠实性指标；explain() 可生成可核验的 evidence bundle。以 Python 包发布，运行时仅依赖 PyTorch、NumPy、Pillow、Matplotlib 四项，另提供 Streamlit 演示应用与可视化脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 种 CAM 方法覆盖 CNN、检测/分割与 VLM（EigenCAM、LeGrad、RefineCAM、TAM 等）
- 文本决策模型分析：TokenAblation 与 TokenIG 输出带符号的 token 贡献图
- 内置忠实性指标（average drop、increase in confidence、deletion/insertion）
- explain() 生成 manifest 支撑的 evidence bundle，可供编码 agent 核验

## 适用场景

- 调试分类模型为何给出某个预测结果
- 为图像分类/检测/分割模型的输出生成可视化热力图
- 分析文本分类器中各 token 对决策的影响
- 对比多种 CAM 方法在同一图像上的表现

## 场景标签

 · 领域:深度学习/可解释性工具

## 证据(README 行号)

> L39: Explain PyTorch decisions: activation maps for image classifiers, detectors, segmenters and VLMs, and token contrib
> L50: - **13 CAM methods plus VLM token maps**: from CAM and Grad-CAM to class-independent EigenCAM, LeGrad, RefineCAM an
> L92: TorchCAM leverages PyTorch hooking mechanisms to seamlessly retrieve all required information to produce the class 

## 星数曲线

```mermaid
xychart-beta
    title "frgfm/torch-cam 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-23", "2026-12-31"]
    y-axis "stars" 2301 --> 2310
    line [2302, 2308, 2309, 2309]
```

2026-12-01 2,302 → 2026-12-31 2,309（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f40bacceccfd` · [字段定义](../../DATASET.md)*
