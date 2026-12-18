# uncbiag/uniGradICON

⭐ 248 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/uncbiag/uniGradICON) · 组织维护

**医学影像配准基础模型：跨数据集/模态对齐医学图像**

基于 GradICON 在多个数据集（肺部/膝关节/脑部/腹部 CT 与 MRI）上训练的深度学习配准模型，输出图像间的变换与配准后图像。提供三种使用途径：pip 安装的 CLI（unigradicon-register / unigradicon-warp / unigradicon-finetune）、Colab notebook、3D Slicer 扩展（需 Slicer >=5.7.0 及 PyTorch 扩展）。支持实例优化及其迭代次数/相似度度量（LNCC、MIND 等）调节、掩码、Dice loss、CT 强度守恒损失，可在自有数据上微调，模型权重自动下载。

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

- CLI 一条命令完成配准，权重自动下载
- 支持实例优化、掩码、Dice loss、CT 强度守恒损失
- 提供 3D Slicer 官方扩展与 Colab notebook 两种图形化途径
- 支持在自有数据上微调并加载自定义权重

## 适用场景

- 把不同患者或同一患者不同时间的 CT/MRI 影像对齐
- 通过 3D Slicer 界面可视化配准结果与变换
- 在自有医学影像数据上微调配准模型

## 场景标签

`微调` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: `uniGradICON` is based on GradICON but trained on several different datasets (see details below).
> L14: The result is a deep-learning-based registration model that works well across datasets. More results can be found h

## 星数曲线

```mermaid
xychart-beta
    title "uncbiag/uniGradICON 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18"]
    y-axis "stars" 241 --> 249
    line [242, 243, 244, 245, 246, 247, 248, 248]
```

2026-11-19 242 → 2026-12-18 248（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `849975a4313d` · [字段定义](../../DATASET.md)*
