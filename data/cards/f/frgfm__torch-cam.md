# frgfm/torch-cam

⭐ 2,309 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/frgfm/torch-cam) · [官网](https://docs.fgfm.dev/torch-cam/) · 个人维护

**为 PyTorch 模型生成类激活图热力图的解释库**

面向 PyTorch 的可解释性库：为图像分类、检测、分割模型及视觉语言模型生成类激活图（CAM），并为文本分类器计算 token 贡献图。提供 13 种 CAM 方法与 EigenCAM、LeGrad、TAM 等，自动解析 CNN 目标层、支持 ViT，内置 faithfulness 指标与 explain() 证据包输出。仅 4 个运行时依赖（PyTorch、NumPy、Pillow、Matplotlib），CPU 可运行；0.5.0 稳定版不含标注 * 的新方法，需从源码安装。另附 Streamlit 演示应用。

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

- 13 种 CAM 方法，覆盖 CNN 与 Vision Transformer（自动目标层解析）
- 支持分类之外的检测、分割掩码与嵌入解释
- 文本分类的 TokenAblation 与 TokenIG 带符号贡献图
- 内置 faithfulness 指标（average drop、deletion/insertion 等）

## 适用场景

- 排查分类模型为何给出某个预测结果
- 为模型输出生成叠加在原图上的热力图供人检查
- 对文本分类器的各个 token 计算对决策的贡献
- 在 coding agent 中安装技能做预测与预期的对比调试

## 场景标签

 · 领域:深度学习可解释性工具

## 证据(README 行号)

> L39: Explain PyTorch decisions: activation maps for image classifiers, detectors, segmenters and VLMs, and token contrib
> L53: - **Lean**: fully typed, with only 4 runtime dependencies (PyTorch, NumPy, Pillow, Matplotlib).
> L49: - **13 CAM methods plus VLM token maps**: from CAM and Grad-CAM to class-independent EigenCAM\*, LeGrad, RefineCAM 

## 星数曲线

```mermaid
xychart-beta
    title "frgfm/torch-cam 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-23", "2027-01-01"]
    y-axis "stars" 2301 --> 2310
    line [2302, 2308, 2309, 2309]
```

2026-12-02 2,302 → 2027-01-01 2,309（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d1cc31fa5004` · [字段定义](../../DATASET.md)*
