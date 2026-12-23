# Lornatang/ESPCN-PyTorch

⭐ 113 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Lornatang/ESPCN-PyTorch) · 个人维护 · 中文 README

**ESPCN 超分辨率论文的 PyTorch 复现与训练/推理工具**

对 CVPR 2016 论文 Real-Time Single Image and Video Super-Resolution（ESPCN）的逐算子 PyTorch 复现。提供多个放大倍率（x2/x3/x4）的预训练权重下载（Google Drive/Baidu 网盘）、DIV2K/Set5 等数据集下载链接与制集说明；训练与测试通过修改 config.py 后运行 train.py/test.py 完成，支持断点续训；inference.py 读取权重对单图生成超分结果并附 PSNR 对比表。面向需要复现或使用该模型的研究者与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- x2/x3/x4 多倍率预训练权重与 PSNR 对比表
- config.py 单文件配置训练/测试/续训流程
- inference.py 单图推理并输出 SR 图像
- 提供 DIV2K、Set5、Set14 等数据集下载与制作说明

## 适用场景

- 对低分辨率图像做 2/3/4 倍超分辨率重建
- 复现 ESPCN 论文结果或在其基础上继续训练
- 下载预训练权重直接对新图像做推理

## 场景标签

`图像视频处理` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L5: This repository contains an op-for-op PyTorch reimplementation of Real-Time Single Image and Video Super-Resolution 
> L17: paper, we present the first convolutional neural network (CNN) capable of real-time SR of 1080p videos on a single 
> L105: python3 ./inference.py

## 星数曲线

```mermaid
xychart-beta
    title "Lornatang/ESPCN-PyTorch 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 111 --> 114
    line [112, 113, 113]
```

2026-12-18 112 → 2026-12-23 113（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e3ecec8c508d` · [字段定义](../../DATASET.md)*
