# virajmavani/semi-auto-image-annotation-tool

⭐ 596 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/virajmavani/semi-auto-image-annotation-tool) · [官网](https://virajmavani.com/annomage) · 个人维护

**半自动图像标注工具：用检测模型给图片建议标注框**

Anno-Mage 是一个半自动图像标注工具箱，基于 PyTorch 目标检测模型为图片生成标注建议（含通过 OWL-v2 的开放词汇零样本检测），标注者在此基础上确认或修改。提供 FastAPI + React 的 Web 应用形态，标注结果导出为 CSV、JSONL（Hugging Face 兼容）、Pascal VOC XML、YOLO 四种格式。通过 PyPI 分发（pip install anno-mage），也支持从源码启动前后端，标注默认保存到 ~/.anno-mage/annotations/。适合需要构建/整理图像标注数据集的用户。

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

- 基于 PyTorch 目标检测模型生成标注建议
- 支持 OWL-v2 开放词汇零样本检测
- 导出 CSV/JSONL/Pascal VOC/YOLO 四种标注格式
- 提供 PyPI 安装与 FastAPI+React Web 应用

## 适用场景

- 为目标检测模型训练准备标注数据集
- 用零样本检测快速给未标注图片打建议框
- 把标注结果转成 YOLO/VOC/Hugging Face 兼容格式

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: Semi-automatic image annotation toolbox powered by PyTorch object detection models, including open-vocabulary zero-
> L83: |YOLO|`annotations/annotations_yolo/`|One `.txt` file per image and `classes.txt`|

## 星数曲线

```mermaid
xychart-beta
    title "virajmavani/semi-auto-image-annotation-tool 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 595 --> 597
    line [596, 596]
```

2026-12-02 596 → 2027-01-01 596（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e7335fb07e96` · [字段定义](../../DATASET.md)*
