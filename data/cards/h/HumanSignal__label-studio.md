# HumanSignal/label-studio

⭐ 28,924 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/HumanSignal/label-studio) · [官网](https://labelstud.io) · 组织维护

**开源多类型数据标注工具：为 ML 训练标注音视频文本图像**

Label Studio 是一个开源数据标注工具，支持音频、文本、图像、视频、时间序列等数据类型的标注，输出标准化格式并可导出为多种模型格式。提供多用户标注、多项目管理、可配置标签界面，可从本地文件或 S3/GCS 云存储导入数据。通过 Machine Learning SDK 可连接模型后端实现预标注、在线学习与主动学习，并提供 REST API 嵌入数据管道。支持 Docker、pip、poetry、conda 等多种安装方式，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 5,150 位贡献者
- 涨星:近 1 天 **+7**(自 20261016 起算)
- 安装:pypi 包 `label-studio` 月下载 27,780
- 平台:LINUX · 协议:—

## 能力要点

- 支持图像、音频、文本、HTML、时间序列、视频等多类型数据标注
- 通过 ML SDK 连接模型后端，支持预标注、在线学习与主动学习
- 多用户多项目标注，标注与账户绑定
- REST API 可嵌入现有数据管道，可从 S3/GCS 云存储导入

## 适用场景

- 为计算机视觉模型标注图像与边界框
- 为 NLP 模型标注文本数据
- 搭建团队协作的多用户标注平台
- 结合模型后端做主动学习，只标注复杂样本

## 场景标签

 · 领域:机器学习/数据标注工具

## 证据(README 行号)

> L7: Label Studio is an open source data labeling tool. It lets you label data types like audio, text, images, videos, an
> L167: Connect your favorite machine learning model using the Label Studio Machine Learning SDK. Follow these steps:
> L175: - Do **online learning** and retrain your model while new annotations are being created.

## 星数曲线

```mermaid
xychart-beta
    title "HumanSignal/label-studio 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 28752 --> 28939
    line [28767, 28773, 28778, 28781, 28786, 28796, 28807, 28815, 28820, 28827, 28836, 28844, 28851, 28857, 28863, 28871, 28881, 28886, 28893, 28899, 28896, 28907, 28911, 28918, 28924]
```

2026-11-26 28,767 → 2026-12-25 28,924（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `45b423db8171` · [字段定义](../../DATASET.md)*
