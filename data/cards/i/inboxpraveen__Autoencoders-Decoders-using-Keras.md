# inboxpraveen/Autoencoders-Decoders-using-Keras

⭐ 20 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/inboxpraveen/Autoencoders-Decoders-using-Keras) · [官网](https://inboxpraveen.github.io/projects/project-11.html) · 个人维护

**学习者的图像自编码器工具包：压缩、去噪、检索与变形**

在 TensorFlow/Keras 3 上实现三个共享编码器/解码器接口的图像自编码器（线性 PCA 式、卷积、去噪），并提供基于编码向量的相似图检索与图像变形。一个 CLI 覆盖训练与全部功能，支持 LFW 数据集或用户自有图片文件夹，训练好的模型以权重加 model_config.json 保存以便复用。附 pytest 测试套件、架构说明与在笔记本 CPU 上实测的 MSE 与耗时数据。面向想理解自编码器原理或需要图像嵌入基线的开发者与学习者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 线性、卷积、去噪三种自编码器共享统一接口
- CLI 五种模式：训练、检索、变形一键运行
- 支持 LFW 或自有图片文件夹（--data-dir）
- 附测试套件与实测 MSE/耗时结果表

## 适用场景

- 学习自编码器原理并跑通可复现示例
- 为图像压缩或去噪实验建立基线
- 对自己图片集做相似图检索与嵌入实验
- 演示两张人脸图片之间的潜空间渐变变形

## 场景标签

`图像视频处理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: Three image autoencoders in TensorFlow and Keras (a linear PCA-style model, a deep convolutional model and a denois
> L24: - **Image retrieval**: encodes a set of images once and finds the nearest neighbours of any query in code space wit

## 星数曲线

```mermaid
xychart-beta
    title "inboxpraveen/Autoencoders-Decoders-using-Keras 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2a09253be028` · [字段定义](../../DATASET.md)*
