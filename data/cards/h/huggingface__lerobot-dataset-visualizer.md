# huggingface/lerobot-dataset-visualizer

⭐ 139 · TypeScript · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/huggingface/lerobot-dataset-visualizer) · [官网](https://huggingface.co/spaces/lerobot/visualize_dataset) · 组织维护

**机器人研究者可视化 LeRobot 格式数据集的 Web 工具**

面向机器人研究者与实践者的 Web 应用，用于交互式浏览和分析大规模机器人数据集。核心机制包括：视频回放与时序数据图表同步、数据集级统计（集数/时长/FPS/长度直方图）、自相关与状态-动作对齐等训练配置参考分析、问题集筛选并导出 LeRobot CLI 命令、基于 USD 模型的机器人姿态 3D 回放，以及 v3.1 语言标注编辑（可选 FastAPI 后端改写 parquet 并推送 Hub）。技术栈为 Next.js/React/Three.js，用 Bun 管理，提供 Docker 部署。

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

## 能力要点

- 视频与交互式数据图同步回放，支持大规模数据集分页加载
- 3D 姿态回放支持 SO-100/SO-101/OpenArm/Unitree G1 等机器人 USD 模型
- 问题集筛选面板导出可执行的 LeRobot CLI 清理命令
- v3.1 语言标注编辑，可选 FastAPI 后端重写 parquet 并推送 Hub

## 适用场景

- 训练前检查机器人数据集质量并筛除问题集
- 逐帧对照视频与传感器/控制信号排查异常
- 为 episodes 手工编辑语言标注并回写数据集

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: LeRobot Dataset Tool and Visualizer is a web application for interactive exploration and visualization of robotics 
> L20: This tool is designed to help robotics researchers and practitioners quickly inspect and understand large, complex 
> L35: - **Action Insights Panel:** Data-driven analysis tools to guide training configuration — includes autocorrelation,

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/lerobot-dataset-visualizer 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-20", "2026-12-01"]
    y-axis "stars" 135 --> 140
    line [136, 137, 136, 138, 139, 139]
```

2026-10-29 136 → 2026-12-01 139（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `1de07560bc23` · [字段定义](../../DATASET.md)*
