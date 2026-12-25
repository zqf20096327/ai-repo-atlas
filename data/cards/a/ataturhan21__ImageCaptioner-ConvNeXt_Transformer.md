# ataturhan21/ImageCaptioner-ConvNeXt_Transformer

⭐ 24 · Jupyter Notebook · 推送 2026-12-23 · [GitHub](https://github.com/ataturhan21/ImageCaptioner-ConvNeXt_Transformer) · [官网](https://ataturhan21.github.io/ImageCaptioner-ConvNeXt_Transformer/) · 个人维护

**研究笔记本：ConvNeXt 编码器+Transformer 解码器生成图像描述**

一个 PyTorch 研究笔记本，使用预训练 ConvNeXt Small 编码器与自定义 Transformer 解码器在 Flickr8k 上生成图像描述。内容覆盖数据准备、训练、超参数实验、checkpoint 保存与贪心解码；提供一条命令的本地 CPU 快速运行（绘制形状图片做小型训练）、Kaggle GPU 运行流程，以及不依赖模型下载的单元测试回归检查。仓库声明保留所有权利、不含开源许可证，且不附带数据集与已训练 checkpoint，需另行获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ConvNeXt Small 编码器 + 自定义 Transformer 解码器的 image captioning 实现
- 一条命令本地运行：仅需 uv 与网络，CPU 可跑（示例在 Mac 上 341 秒）
- 内置超参数实验（解码器层数 5-7 层、dropout 0.3-0.5）与保存的实验结果
- 轻量回归测试无需下载模型或数据集，配套 GitHub Actions 工作流

## 适用场景

- 学习 image captioning 的完整训练流程与架构实现
- 在 Kaggle GPU 上复现 Flickr8k 训练与超参数实验
- 在本地 CPU 上以小数据快速试跑模型训练与描述生成

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: A PyTorch research notebook that generates image captions with a pretrained ConvNeXt Small image encoder and a custo
> L21: It needs only uv and an internet connection for the libraries and the pretrained image encoder. It draws 80 picture

## 星数曲线

```mermaid
xychart-beta
    title "ataturhan21/ImageCaptioner-ConvNeXt_Transformer 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `a31db5a262ba` · [字段定义](../../DATASET.md)*
