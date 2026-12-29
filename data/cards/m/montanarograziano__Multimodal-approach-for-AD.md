# montanarograziano/Multimodal-approach-for-AD

⭐ 19 · Jupyter Notebook · MIT · 推送 2026-12-26 · [GitHub](https://github.com/montanarograziano/Multimodal-approach-for-AD) · [官网](https://montanarograziano.github.io/Multimodal-approach-for-AD/) · 个人维护

**论文配套代码：3D MRI 与 Amyloid PET 检测阿尔茨海默病**

复现 Scientific Reports (2024) 论文的 Python 包（multimodal_ad）：在 OASIS-3 的结构 MRI 与 Amyloid PET 体数据上训练 3D CNN，按模态分别及晚期融合分类痴呆/非痴呆，并用 Grad-CAM 与 AAL2 图谱排名把模型注意力对应到已知 AD 受累脑区。仓库正从 Colab 笔记本迁移为 src/ 布局包；README 明确声明未在真实 OASIS-3 数据上验证、未复现论文指标，所有测试跑在即时生成的合成数据上。需 Python 3.13 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D CNN 单模态与晚期融合双输入模型（build_3d_cnn / build_fusion_model）
- 基于 tf.GradientTape 的原生 3D Grad-CAM 与 AAL2 区域重要性排名
- 合成数据 CLI 快速启动：无需 OASIS-3 访问即可跑通流水线
- 遗留笔记本按字节保留于 notebooks/legacy/

## 适用场景

- 在 OASIS-3 数据上训练 3D CNN 做痴呆分类
- 用 Grad-CAM 与 AAL2 图谱解释模型关注的脑区
- 在合成数据上理解 MRI/PET 多模态流水线的代码结构

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L15: The paper trains 3D convolutional networks on structural MRI and amyloid
> L34: > (`multimodal_ad.models`: 3D CNN builders, training, evaluation,

## 星数曲线

```mermaid
xychart-beta
    title "montanarograziano/Multimodal-approach-for-AD 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-30 19 → 2026-12-29 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f4a22db2571a` · [字段定义](../../DATASET.md)*
