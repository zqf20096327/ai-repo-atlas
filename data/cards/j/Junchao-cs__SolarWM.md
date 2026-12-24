# Junchao-cs/SolarWM

⭐ 922 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Junchao-cs/SolarWM) · [官网](https://junchao-cs.github.io/SolarWM-Web/) · 组织维护

**面向研究者的交互式视频世界模型开源训练与部署框架**

Solar 是一个交互式世界模型开源框架，包含 SolarWM-Lite、SolarWM 和 SolarRenderer 三个组件，覆盖开放数据、可扩展训练、长时程视频生成与实时部署。SolarWM 提供 1.43M 视频片段（25 TB）数据集、数据处理管线与训练/推理代码，支持 Wan2.2、LTX-2.5、MiniMax-H3 四种 5B–33B 骨干模型；SolarWM-H3 支持流式少步交互与实时相机控制；SolarRenderer 提供四步结构条件视频渲染。数据集需通过访问表单申请，模型权重与数据托管在 Hugging Face 与 ModelScope。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1.43M 视频片段（25 TB）开放数据集与数据处理管线
- 支持 Wan2.2、LTX-2.5、MiniMax-H3 四种 5B–33B 视频骨干模型
- H3 流式 VAE 解码器支持低延迟流式视频解码
- SolarRenderer 提供四步结构条件视频渲染与 208 例泛化基准

## 适用场景

- 训练长时程相机可控的视频世界模型
- 从单张图像和提示词进行低延迟交互式视频生成
- 基于结构视频做少步生成式参考渲染
- 下载预编码 latents 与训练配方复现世界模型训练

## 场景标签

`视频生成` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L5: **Solar** is an open framework for interactive world models, spanning open data,
> L83: - **SolarWM-Lite** generates camera-controlled video with stereo audio on MiniMax-H3 33B. It supports bidirectional
> L84: - **SolarWM**: Open data and scalable training for **long-horizon, camera-controlled video world models**, backed b

## 星数曲线

```mermaid
xychart-beta
    title "Junchao-cs/SolarWM 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 869 --> 926
    line [873, 881, 882, 884, 885, 886, 891, 895, 897, 900, 901, 903, 911, 912, 913, 916, 912, 913, 916, 920, 918, 920, 921, 922]
```

2026-11-25 873 → 2026-12-24 922（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `654c97d4943e` · [字段定义](../../DATASET.md)*
