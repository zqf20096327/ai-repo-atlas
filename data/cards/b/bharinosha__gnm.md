# bharinosha/gnm

⭐ 570 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/bharinosha/gnm) · [官网](https://bharinosha.github.io/gnm/) · 个人维护

**从普通视频恢复人体体型与姿态的人体参数模型与感知工具**

提供带生物力学属性的 3D 人体与头部参数模型，以及姿态和关键点感知栈；核心功能是从普通视频中恢复人体体型与姿态，通过 `python -m gnm infer` 命令行对视频文件执行推理。README 标明自托管运行（本地机器运行），许可证标注为 Apache 2.0（正文）与 MIT（文末），两处不一致。文档极简，仅含简介、快速开始与 FAQ。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D 人体与头部参数模型，含生物力学属性
- 从普通视频恢复人体体型与姿态
- 姿态与关键点感知栈
- 命令行推理入口 python -m gnm infer

## 适用场景

- 从普通视频提取人体姿态与体型
- 本地自托管运行人体感知推理

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L21: - Recovers body shape and pose from ordinary video
> L30: python -m gnm infer ./video.mp4

## 星数曲线

```mermaid
xychart-beta
    title "bharinosha/gnm 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 570 --> 574
    line [573, 571]
```

2026-12-26 573 → 2026-12-27 571（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `19e8506d0df5` · [字段定义](../../DATASET.md)*
