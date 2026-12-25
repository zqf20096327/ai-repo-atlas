# TheCacophonyProject/classifier-pipeline

⭐ 24 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/TheCacophonyProject/classifier-pipeline) · 组织维护

**热成像视频中动物识别分类的 CNN 训练与推理流水线**

TheCacophonyProject 的分类流水线，覆盖热成像（CPTV）动物识别数据的预处理、数据集构建（build.py）、模型训练（train.py）、性能评估（modelevaluate.py）与推理分类（classify.py）。输出 TensorFlow/TFLite 模型，区分假阳性轨迹与动物轨迹，生成 JSON 标签与缩略图；支持部署到 Raspberry Pi（pip 安装 pi_classify）与服务器端预测（Docker 镜像发布）。Ubuntu/Python 3.6 环境安装，GPU 支持与 FFMPEG 为可选配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CNN 分类模型识别热成像视频中的动物并过滤假阳性轨迹
- TFLite 转换脚本导出模型，支持 Pi 端与服务器端部署
- build.py 按相机与地点划分训练/验证/测试数据集以降低偏差
- 提供 Lila 公开数据集的训练流程与跟踪测试生成工具

## 适用场景

- 对热成像相机采集的 CPTV 视频做动物物种自动分类
- 在 Raspberry Pi 上实时跟踪并分类动物轨迹
- 基于公开数据集训练自己的热成像分类模型

## 场景标签

`模型训练` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: These scripts handle the data pre-processing, training, and execution of a Convolutional Neural Network based classi
> L6: The output is a TensorFlow model that can identify thermal video clips of animals
> L51: Uses a pre-trained model to identifying and classifying any animals in supplied CPTV file, CPTV file must have asso

## 星数曲线

```mermaid
xychart-beta
    title "TheCacophonyProject/classifier-pipeline 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-15", "2026-12-25"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-26 23 → 2026-12-25 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `011c37d66bfb` · [字段定义](../../DATASET.md)*
