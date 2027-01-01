# huggingface/lerobot-dataset-visualizer

⭐ 143 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/huggingface/lerobot-dataset-visualizer) · [官网](https://huggingface.co/spaces/lerobot/visualize_dataset) · 组织维护

**给机器人研究者可视化浏览 LeRobot 格式数据集的 Web 应用**

面向机器人研究者与从业者的 Web 应用，用于交互式探索 LeRobot 格式的机器人数据集：可在组织、数据集、episode 间导航，视频播放与时间序列图表同步，提供数据集统计、动作质量分析（自相关、状态-动作对齐、跨 episode 方差热图）、问题 episode 过滤并导出 LeRobot CLI 命令、基于 USD 模型的机器人 3D 位姿回放，以及 v3.1 语言标注的手工编辑（可选 FastAPI 后端改写 parquet 并推送 Hub）。前端用 Next.js/React，默认从 Hugging Face Datasets 拉取数据，可用 Bun 源码运行或 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频播放与传感器/控制信号图表同步查看
- 问题 episode 过滤并导出可直接运行的 LeRobot CLI 命令
- 支持 SO-100/SO-101、Unitree G1 等多种机器人的 3D 位姿回放
- v3.1 语言标注编辑，可选 FastAPI 后端改写 parquet 并推送到 Hub

## 适用场景

- 训练前检查大规模机器人数据集的录制质量
- 标记低运动、抖动、异常长度的问题 episode 以便剔除
- 逐帧回放机器人关节位姿与手部骨架标注
- 手工编辑子任务/语音/VQA 等语言标注并回写数据集

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: LeRobot Dataset Tool and Visualizer is a web application for interactive exploration and visualization of robotics 
> L20: This tool is designed to help robotics researchers and practitioners quickly inspect and understand large, complex 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/lerobot-dataset-visualizer 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 138 --> 144
    line [139, 140, 141, 142, 143, 143]
```

2026-12-02 139 → 2027-01-01 143（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d459e38476fb` · [字段定义](../../DATASET.md)*
