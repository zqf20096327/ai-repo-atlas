# GrayboxTech/weightslab

⭐ 185 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/GrayboxTech/weightslab) · [官网](https://www.graybx.com) · 组织维护

**给 ML 团队的训练监控平台：实时发现坏数据并在线修复**

WeightsLab 挂接到现有 PyTorch 训练循环，提供实时 UI 查看逐样本损失信号，可在训练不重启的情况下重标注或删除样本、调整学习率并从同一 checkpoint 继续训练；支持分类、分割、检测、聚类等任务的示例。通过 pip/uv 安装，以 SDK 包装训练脚本或 CLI 启动，浏览器访问本地 UI；另带 OpenCode 支持的 Agent 可编辑代码、重启训练与周期监控。许可为非商业免费、商业需付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 挂接现有 PyTorch 训练循环，实时暴露逐样本损失信号
- 训练中重标注/删除样本并从同一 checkpoint 恢复，无需重启
- 内置 OpenCode 支持的 Agent：bash/文件工具、/loop 周期监控、可指向本地模型
- 提供 Images、VLA、LiDAR 三个在线 Demo 与沙箱示例

## 适用场景

- 训练中发现错标与离群样本并在线修正
- 通过逐样本损失轨迹定位模型退化的阶段
- 图像、视频、文本与 LiDAR 数据的整理与质量排查

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L26: WeightsLab hooks into your existing PyTorch training loop and exposes a live UI where you can inspect per-sample si
> L3:  Built for ML Teams working with messy real-world data

## 星数曲线

```mermaid
xychart-beta
    title "GrayboxTech/weightslab 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 168 --> 186
    line [169, 177, 178, 179, 180, 181, 182, 183, 184, 185, 185]
```

2026-11-07 169 → 2026-12-07 185（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cfa19a5295cd` · [字段定义](../../DATASET.md)*
