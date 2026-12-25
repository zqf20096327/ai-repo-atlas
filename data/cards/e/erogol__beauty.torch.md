# erogol/beauty.torch

⭐ 103 · Jupyter Notebook · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/erogol/beauty.torch) · 个人维护

**给自拍照片打 1-10 分的面部颜值深度学习模型**

基于 Torch 框架的深度学习项目：输入图像依次经人脸检测、关键点定位、旋转对齐、常量像素填充后送入评分模型，输出 1 到 10 的分数。训练流程需配合作者的 resnet.torch 仓库；模型文件与数据集需邮件联系作者获取。Python 侧通过 lutorpy 调用 Torch 模型，依赖 dlib、skimage、OpenCV。提供示例 notebook 与可复用的人脸对齐代码。许可为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对自拍图像输出 1-10 评分，流程含人脸检测、关键点与对齐
- 提供 Torch 模型移植到 Python 的模板代码 Classifier.py
- 附带可复用的人脸对齐处理代码
- 提供 ExampleUse.ipynb 示例 notebook

## 适用场景

- 对自拍或人脸图片进行颜值打分
- 按注意力可视化研究模型关注区域
- 对搜索到的人脸图片进行排序

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: This project serves a deep learning model scoring selfie images between 1 to 10 based on image
> L12: 5. Send into scoring model.

## 星数曲线

```mermaid
xychart-beta
    title "erogol/beauty.torch 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 102 --> 104
    line [103, 103]
```

2026-12-21 103 → 2026-12-25 103（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `74bbed3e0bdc` · [字段定义](../../DATASET.md)*
