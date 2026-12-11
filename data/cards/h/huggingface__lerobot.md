# huggingface/lerobot

⭐ 29,364 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/huggingface/lerobot) · [官网](https://huggingface.co/docs/lerobot) · 组织维护 · 中文 README

**给机器人开发者提供模型、数据集与工具的 PyTorch 库**

Hugging Face 机器人团队维护的 PyTorch 库，为真实世界机器人提供模型、数据集与工具：统一的 Robot 接口解耦控制逻辑与硬件细节，LeRobotDataset 格式（Parquet+MP4）托管于 HF Hub 支持存储、流式与可视化，内置模仿学习、强化学习、VLA、世界模型与奖励模型等策略的训练与部署工具，并提供 lerobot-eval/rollout 在 LIBERO、MetaWorld 等基准上评测。通过插件机制扩展第三方机器人、遥操作设备与相机。基础安装轻量，按需添加 extras。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 9,274 位贡献者
- 涨星:近 1 天 **+32**(自 20261016 起算)
- 安装:pypi 包 `lerobot` 月下载 237,322

## 能力要点

- 统一 Robot 类接口，原生支持 SO101、Unitree G1、LeKiwi 等多种硬件
- LeRobotDataset 标准数据格式（Parquet + MP4）托管于 Hugging Face Hub
- 实现 ACT、Diffusion、Pi0、GR00T 等多类别策略并可扩展自定义策略
- lerobot-eval 支持 LIBERO、MetaWorld 基准，插件按包名自动发现

## 适用场景

- 为低成本机械臂或人形机器人采集、训练与部署策略
- 在 LIBERO 等仿真基准上评测训练好的策略
- 在 Hugging Face Hub 上共享机器人数据集与模型
- 通过插件接入社区维护的第三方机器人与传感器

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L12: **LeRobot** aims to provide models, datasets, and tools for real-world robotics in PyTorch. The goal is to lower th
> L74: LeRobot implements state-of-the-art policies in pure PyTorch, covering Imitation Learning, Reinforcement Learning, 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/lerobot 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 28792 --> 29416
    line [28844, 28864, 28878, 28894, 28913, 28939, 28967, 28988, 29000, 29016, 29030, 29053, 29085, 29109, 29126, 29137, 29157, 29177, 29206, 29227, 29240, 29250, 29262, 29291, 29364, 29364]
```

2026-11-12 28,844 → 2026-12-11 29,364（+520）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `df2dcd159a45` · [字段定义](../../DATASET.md)*
